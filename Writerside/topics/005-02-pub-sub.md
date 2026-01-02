# Architecture Événementielle : Pub/Sub

Nous devons trouver un moyen pour que nos services collaborent sans se bloquer mutuellement. La solution réside dans un
changement de paradigme : au lieu que les services s'appellent directement les uns les autres de manière impérative ("
Fais ceci !"), nous allons adopter un modèle où les services réagissent à des faits qui se sont produits dans le
système. C'est le cœur de l'architecture événementielle.

### L'analogie du fil d'actualités

Pensez à votre réseau social préféré.

* Quand vous postez une photo, vous ne notifiez pas personnellement chacun de vos amis un par un. Vous **publiez**
  simplement la photo sur votre mur. C'est un **événement** : "Une nouvelle photo a été postée par Alice".
* Vos amis, qui se sont **abonnés** à votre fil d'actualités, voient alors apparaître la photo. Certains vont l'ignorer,
  d'autres vont laisser un "like", d'autres encore vont la commenter.
* **Découplage :** Vous, en tant que publicateur, ne savez pas qui sont vos abonnés, ni ce qu'ils feront de votre photo.
  Vous n'avez pas besoin de les attendre pour continuer à vivre votre vie.
* **Asynchronisme :** Vos amis ne voient pas la photo instantanément. Il peut y avoir un petit délai. Ils la verront et
  réagiront quand ils se connecteront, à leur propre rythme.

C'est exactement le fonctionnement du pattern **Publisher/Subscriber (Pub/Sub)**.

### Les Composants Clés du Pattern Pub/Sub

1. **L'Événement (Event) :** C'est un message qui représente un **fait métier significatif qui s'est produit dans le
   passé**. Il est immuable. On ne dit pas "Crée cette commande", mais "Une commande a été créée" (`OrderCreatedEvent`).
   Il contient les informations pertinentes sur ce qui s'est passé (ex: l'ID de la commande, l'ID du client, le montant
   total).
2. **Le Publisher (Éditeur) :** C'est le service qui est à l'origine de l'événement. Le `OrderService` est le publisher
   de l'événement `OrderCreatedEvent`. Le publisher ne connaît pas ses subscribers.
3. **Le Subscriber (Abonné) :** C'est un service qui est intéressé par un certain type d'événement et qui s'abonne pour
   être notifié. Le `PaymentService` et le `NotificationService` sont des subscribers à l'événement `OrderCreatedEvent`.
4. **Le Bus de Messages (Message Broker) :** C'est l'infrastructure qui se charge de recevoir les événements des
   publishers et de les distribuer de manière fiable aux bons subscribers. C'est notre "fil d'actualités" central.

```plantuml
@startuml
skinparam monochrome true
title "Le Pattern Publisher/Subscriber"

package "Publisher (OrderService)" {
    [Logique de création de commande] -> [Bus de Messages] : Publie "OrderCreatedEvent"
}

package "Bus de Messages" {
    queue "Événements de Commande" as Events
}

[Bus de Messages] --> "Subscriber (PaymentService)" : Notifie
[Bus de Messages] --> "Subscriber (NotificationService)" : Notifie
[Bus de Messages] --> "Subscriber (AnalyticsService)" : Notifie

note as N1
  OrderService ne sait pas
  qui va recevoir l'événement.
  Il est totalement découplé
  des autres services.
end note

"Publisher (OrderService)" .. N1
@enduml
```

### Avantages de l'Architecture Événementielle

* **Découplage Extrême :** Les services n'ont aucune connaissance directe les uns des autres. Le `OrderService` peut
  fonctionner même si le `NotificationService` est complètement en panne. On peut ajouter un nouveau subscriber (par
  exemple, un `AnalyticsService` qui compte le nombre de commandes) sans modifier **une seule ligne de code** dans le
  `OrderService`. C'est extrêmement puissant pour l'évolutivité.

* **Scalabilité Améliorée :** Si le `PaymentService` est lent à traiter les paiements, cela ne ralentit pas la création
  de commandes. Les événements `OrderCreatedEvent` s'accumuleront dans le bus de messages, formant une file d'attente (
  un "buffer"). Le `PaymentService` pourra les traiter à son propre rythme. On peut même ajouter plusieurs instances du
  `PaymentService` qui consommeront la même file d'attente pour augmenter le débit.

* **Résilience Accrue :** Si un subscriber tombe en panne, le bus de messages conserve les événements. Une fois que le
  subscriber redémarre, il peut rattraper son retard et traiter les événements qu'il a manqués. Aucune donnée n'est
  perdue.

* **Flexibilité et Évolution :** L'ajout de nouvelles fonctionnalités se fait souvent en ajoutant de nouveaux
  subscribers qui réagissent à des événements existants. L'architecture est beaucoup plus souple et facile à faire
  évoluer.

### Inconvénients et Défis

Ce modèle n'est pas magique et apporte son lot de complexité.

* **Difficulté de raisonnement :** Le flux de contrôle n'est plus linéaire et explicite. Il peut être difficile de
  suivre une "transaction" métier de bout en bout, car elle est maintenant composée d'une série d'événements et de
  réactions en chaîne.
* **Gestion des erreurs :** Que se passe-t-il si un subscriber échoue à traiter un événement de manière répétée ? Il
  faut mettre en place des stratégies de re-tentatives et des "Dead Letter Queues" (DLQ) pour isoler les messages
  problématiques.
* **Complexité opérationnelle :** Il faut déployer, maintenir et superviser un nouveau composant d'infrastructure : le
  bus de messages.
* **Garantir l'atomicité :** Comment s'assurer que l'écriture dans la base de données ET la publication de l'événement
  sont atomiques ? Si le service tombe en panne entre les deux, on peut se retrouver avec une commande créée mais sans
  événement publié. C'est un problème que nous résoudrons avec l'**Outbox Pattern**.

### Exercice 15 : Concevoir un flux événementiel

Imaginez une fonctionnalité de type Twitter. Quand un utilisateur poste un nouveau tweet, plusieurs choses doivent se
passer :

1. Le tweet doit être ajouté à la "timeline" de l'utilisateur.
2. Le tweet doit être envoyé aux timelines de tous ses followers.
3. Si le tweet mentionne un autre utilisateur (ex: `@bob`), cet utilisateur doit recevoir une notification.

**Votre tâche :**
Décrivez comment vous pourriez implémenter ce flux en utilisant une architecture événementielle. Identifiez :

1. Le(s) service(s) **Publisher**.
2. Le nom de l'**événement** principal qui serait publié.
3. Les différents services **Subscribers** et le rôle de chacun.

#### Correction exercice 15 {collapsible="true"}

1. **Le Publisher : `TweetService`**
    * Ce service serait responsable de recevoir la requête de création de tweet de l'utilisateur. Sa seule
      responsabilité synchrone serait de valider le tweet (ex: moins de 280 caractères) et de le sauvegarder dans sa
      propre base de données.

2. **L'Événement : `TweetPostedEvent`**
    * Après avoir sauvegardé le tweet, le `TweetService` publierait un événement `TweetPostedEvent` sur le bus de
      messages.
    * **Contenu de l'événement :** `TweetId`, `AuthorId`, `Content`, `Timestamp`, `Mentions` (une liste des IDs des
      utilisateurs mentionnés).

3. **Les Subscribers :**
    * **`TimelineService` :**
        * Ce service serait abonné à `TweetPostedEvent`.
        * Quand il reçoit l'événement, il effectue deux actions :
            1. Il ajoute le `TweetId` à la timeline personnelle de l'`AuthorId`.
            2. Il récupère la liste des followers de l'`AuthorId` (probablement en appelant un `FollowerService`) et
               ajoute le `TweetId` à la timeline de chacun de ces followers. C'est une opération qui peut être longue,
               mais qui se fait en arrière-plan sans impacter l'auteur du tweet.
    * **`NotificationService` :**
        * Ce service serait également abonné à `TweetPostedEvent`.
        * Il regarderait le champ `Mentions` de l'événement. Si la liste n'est pas vide, il enverrait une notification (
          push, email, etc.) à chacun des utilisateurs mentionnés.

**Diagramme du flux :**

```plantuml
@startuml
skinparam monochrome true
participant "TweetService" as TS
participant "Bus de Messages" as MB
participant "TimelineService" as TL_S
participant "NotificationService" as NS

TS -> MB : 1. Publie "TweetPostedEvent"

' Correction : utiliser --> (tirets) et non .. (points)
MB --> TL_S : 2a. Notifie
activate TL_S
TL_S -> TL_S : Ajoute le tweet aux\ntimelines des followers
deactivate TL_S

MB --> NS : 2b. Notifie
activate NS
NS -> NS : Envoie des notifications\naux utilisateurs mentionnés
deactivate NS
@enduml
```
![pub-sub.svg](pub-sub.svg)



Cette conception est extrêmement scalable. Si le `TimelineService` est lent parce qu'un utilisateur a des millions de
followers, cela n'affecte ni l'auteur du tweet, ni le `NotificationService`.

### Conclusion de ce chapitre

Vous comprenez maintenant la puissance du pattern Publisher/Subscriber et de l'architecture événementielle. C'est un
changement de perspective qui permet de construire des systèmes découplés, résilients et hautement scalables.

Nous avons beaucoup parlé de ce "bus de messages" magique. Dans le prochain chapitre, nous allons le démystifier en
présentant un des outils les plus populaires pour l'implémenter : RabbitMQ.