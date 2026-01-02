# Cohérence Éventuelle des Données

Nous avons établi le principe "une base de données par service", ce qui nous donne une autonomie formidable. Mais nous
avons aussi vu que cela rend les transactions atomiques à travers plusieurs services très difficiles. Comment gérer un
processus métier qui implique plusieurs de nos services ?

### L'analogie de la commande par courrier

Imaginez que vous viviez avant l'ère d'Internet et que vous souhaitiez commander un article dans un catalogue de vente
par correspondance. Le processus est le suivant :

1. Vous envoyez un **bon de commande** par la poste à l'entreprise.
2. L'entreprise reçoit votre commande et **réserve l'article** dans son entrepôt. L'article est maintenant "en attente
   d'expédition".
3. L'entreprise envoie une **facture** à votre banque.
4. Votre banque reçoit la facture, **débite votre compte**, et envoie une confirmation de paiement à l'entreprise.
5. L'entreprise reçoit la confirmation, **expédie l'article**, et vous envoie une notification d'expédition.

Remarquez-vous quelque chose ? À aucun moment, le système n'est dans un état de "cohérence parfaite".

* Quand l'article est réservé, votre compte n'a pas encore été débité.
* Quand votre compte est débité, vous n'avez pas encore reçu l'article.

Le système est **temporairement incohérent**. Mais chaque étape est une petite transaction fiable et indépendante. Si
une étape échoue (par exemple, le paiement est refusé), des processus compensatoires sont prévus (l'entreprise annule la
réservation de l'article). Finalement, après un certain temps, le système atteint un **état cohérent** : soit vous avez
reçu l'article et votre compte a été débité, soit la commande a été annulée et rien n'a changé.

C'est la **cohérence éventuelle (Eventual Consistency)**. On accepte que le système global soit temporairement dans un
état de transition, à condition qu'il finisse par converger vers un état final correct.

### Cohérence Forte vs. Cohérence Éventuelle

<tabs>
<tab title="Cohérence Forte (ACID)">

* **Définition :** C'est le modèle des bases de données relationnelles traditionnelles. Une fois qu'une transaction est
  validée (commit), toute lecture ultérieure de la donnée verra immédiatement la nouvelle valeur. C'est le comportement
  `BEGIN TRANSACTION` / `COMMIT`.
* **Avantages :** Très simple à raisonner. Le système est toujours dans un état parfaitement cohérent.
* **Inconvénients :** Difficile, voire impossible, à maintenir à grande échelle dans un système distribué sans sacrifier
  massivement la disponibilité et la performance.

</tab>
<tab title="Cohérence Éventuelle (BASE)">

* **Définition :** Si aucune nouvelle mise à jour n'est faite sur une donnée, toutes les lectures de cette donnée
  finiront par retourner la dernière valeur mise à jour. "Finiront par" est le mot clé.
* **Principe BASE :** Basically Available, Soft state, Eventually consistent. On privilégie la **disponibilité** du
  système à la cohérence immédiate.
* **Avantages :** Permet de construire des systèmes hautement disponibles et scalables. Chaque service peut fonctionner
  de manière autonome.
* **Inconvénients :** Plus complexe à concevoir et à raisonner. Il faut gérer les états de transition et les processus
  de compensation.

</tab>
</tabs>

Dans une architecture microservices, pour la plupart des processus métier qui traversent les frontières des services,
nous devons **privilégier la cohérence éventuelle**.

### Patterns pour atteindre la cohérence éventuelle

Comment met-on cela en pratique ? Principalement via une communication asynchrone basée sur des événements.

Imaginons le flux de création d'une commande :

1. Le client fait un appel `POST /orders` au `OrderService`.
2. **`OrderService` :**
    * Crée une commande dans sa propre base de données avec le statut `"Pending"`.
    * Publie un événement `OrderCreated` sur un bus de messages (comme RabbitMQ, que nous verrons plus tard).
    * Il retourne immédiatement une réponse `202 Accepted` au client, lui disant "J'ai bien reçu votre demande et je
      vais la traiter".

3. **`PaymentService` :**
    * Il est abonné à l'événement `OrderCreated`. Quand il reçoit le message, il tente de traiter le paiement.
    * S'il réussit, il publie un événement `PaymentSucceeded`.
    * S'il échoue, il publie un événement `PaymentFailed`.

4. **`OrderService` (à nouveau) :**
    * Il est abonné aux événements `PaymentSucceeded` et `PaymentFailed`.
    * S'il reçoit `PaymentSucceeded`, il met à jour le statut de la commande à `"Confirmed"`.
    * S'il reçoit `PaymentFailed`, il met à jour le statut de la commande à `"Cancelled"`.

Le système converge vers un état final cohérent.

```plantuml
@startuml
skinparam monochrome true

actor Client
participant "OrderService" as OS
participant "Bus de Messages" as MB
participant "PaymentService" as PS

Client -> OS : POST /orders
activate OS

OS -> OS : 1. Crée la commande\n(Status="Pending")
OS -> MB : 2. Publie "OrderCreatedEvent"
OS --> Client: 202 Accepted

deactivate OS

MB -> PS : 3. Notifie le PaymentService
activate PS

PS -> PS : 4. Tente le paiement
alt Paiement Réussi
    PS -> MB : 5a. Publie "PaymentSucceededEvent"
else Paiement Échoué
    PS -> MB : 5b. Publie "PaymentFailedEvent"
end

deactivate PS

MB -> OS : 6. Notifie l'OrderService
activate OS

alt Événement "PaymentSucceeded"
    OS -> OS : 7a. Met à jour la commande\n(Status="Confirmed")
else Événement "PaymentFailed"
    OS -> OS : 7b. Met à jour la commande\n(Status="Cancelled")
end
deactivate OS

@enduml
```

<warning>
Ce modèle est beaucoup plus résilient. Si le `PaymentService` est temporairement en panne, les messages `OrderCreated` s'accumuleront dans le bus de messages. Quand le service redémarre, il traitera les messages en attente. La création de commandes n'est pas bloquée !
</warning>

### Exercice 12 : Conception d'un flux de réservation

Imaginez le système de réservation de vols de l'exercice 9. Le processus métier est le suivant : un utilisateur réserve
un siège sur un vol, ce qui déclenche un paiement.

Vous avez :

* `BookingService` : gère la réservation des sièges.
* `PaymentService` : gère les paiements.

**Votre tâche :**
Décrivez, étape par étape, comment ce processus pourrait fonctionner en utilisant un modèle de cohérence éventuelle basé
sur des événements. Précisez le statut de la réservation à chaque étape.

#### Correction exercice 12 {collapsible="true"}

Voici un flux possible basé sur la cohérence éventuelle :

1. **Initiation (Client -> `BookingService`)**
    * Un client fait une requête `POST /bookings` au `BookingService` pour réserver un siège sur un vol.
    * Le `BookingService` vérifie s'il y a un siège disponible.
    * Si oui, il crée une réservation dans sa base de données avec le statut **`Reserved`** ou **`PendingPayment`**.
      Cette réservation a une durée de vie limitée (par exemple, 15 minutes).
    * Le `BookingService` publie un événement **`BookingReservedEvent`** sur le bus de messages. Cet événement contient
      l'ID de la réservation et le montant à payer.
    * Il retourne une réponse immédiate au client pour l'informer que sa réservation est en attente de paiement.

2. **Traitement du Paiement (`PaymentService`)**
    * Le `PaymentService` est abonné à l'événement `BookingReservedEvent`.
    * À la réception du message, il tente de prélever le montant sur le moyen de paiement du client.
    * Si le paiement réussit, il publie un événement **`PaymentCompletedEvent`**.
    * Si le paiement échoue, il publie un événement **`PaymentFailedEvent`**.

3. **Confirmation de la Réservation (`BookingService`)**
    * Le `BookingService` est également abonné aux événements `PaymentCompletedEvent` et `PaymentFailedEvent`.
    * S'il reçoit `PaymentCompletedEvent` pour une réservation, il met à jour le statut de cette réservation à *
      *`Confirmed`**. La place est définitivement acquise par le client.
    * S'il reçoit `PaymentFailedEvent`, il met à jour le statut de la réservation à **`Cancelled`** et libère le siège
      qui avait été temporairement réservé.

4. **Gestion de l'expiration (Compensation)**
    * Le `BookingService` a un processus (par exemple, une tâche planifiée) qui vérifie périodiquement les réservations
      en statut `PendingPayment`. Si une réservation est dans cet état depuis plus de 15 minutes, il la passe
      automatiquement au statut **`Expired`** et publie un événement **`BookingExpiredEvent`** pour libérer le siège.

Ce flux garantit que les services restent découplés et que le système atteint un état final cohérent, même si des pannes
temporaires surviennent.

### Conclusion de ce chapitre et du module

Vous venez d'aborder l'un des concepts les plus profonds et les plus importants de l'architecture des systèmes
distribués. Comprendre la différence entre cohérence forte et cohérence éventuelle est ce qui sépare un développeur qui
construit des applications simples d'un architecte qui conçoit des systèmes résilients et scalables.

Au cours de ce module, vous avez appris à :

* **Structurer la persistance** de vos microservices autour du principe fondamental "Database per Service".
* **Choisir les bons outils** de persistance comme EF Core et Dapper en fonction de vos besoins.
* **Gérer l'évolution** de vos bases de données de manière professionnelle avec les migrations EF Core.
* **Raisonner sur la cohérence des données** dans un monde distribué en utilisant le modèle de cohérence éventuelle.

Vous avez maintenant toutes les clés en main pour construire la couche de persistance de vos services. Le TP qui suit
vous permettra de mettre tout cela en pratique en connectant enfin notre `CatalogService` à une véritable base de
données.