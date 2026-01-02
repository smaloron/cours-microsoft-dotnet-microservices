# Patterns pour la Cohérence Éventuelle

Nous avons adopté une architecture événementielle. Le `OrderService` doit maintenant faire deux choses lorsqu'il reçoit
une requête de création de commande :

1. Sauvegarder la nouvelle commande dans sa propre base de données.
2. Publier un événement `OrderCreatedEvent` sur le bus de messages.

Que se passe-t-il si le service plante **entre** ces deux opérations ?

* **Cas 1 : La base de données est mise à jour, mais l'événement n'est pas publié.**
    * **Résultat :** Une "commande fantôme". La commande existe dans le système, mais comme aucun événement n'a été
      envoyé, le `PaymentService` ne la traitera jamais, le `NotificationService` n'enverra jamais d'email. La commande
      est perdue dans les limbes. C'est très grave.
* **Cas 2 : L'événement est publié, mais la transaction en base de données n'est pas validée (commit).**
    * **Résultat :** Les autres services vont réagir à un événement qui concerne une commande qui n'existe pas. C'est
      également un état incohérent.

Nous ne pouvons pas utiliser une transaction distribuée (2PC) pour coordonner la base de données et le bus de messages,
car nous savons que c'est un anti-pattern. Nous avons besoin d'une autre solution.

### 1. L'Outbox Pattern : Le sas de sécurité atomique

L'**Outbox Pattern** est une solution élégante et fiable à ce problème. Il garantit que la publication d'un événement
est atomique avec la mise à jour de la base de données.

**L'analogie de la boîte d'envoi (Outbox)**

Imaginez que vous deviez envoyer une lettre très importante et garder une copie pour vos archives.

* **Approche naïve :** Vous mettez la lettre dans la boîte aux lettres, puis vous rentrez pour la photocopier. Si vous
  avez un accident en chemin, la lettre est partie mais vous n'avez pas de copie.
* **Approche Outbox :** Vous faites une seule action atomique : vous placez **la lettre originale ET la copie** dans un
  **tiroir spécial "À traiter"** sur votre bureau et vous fermez le tiroir à clé. Cette action est indivisible. Ensuite,
  un processus séparé (votre assistant) vient régulièrement, ouvre le tiroir, prend la lettre, la poste, et archive la
  copie. Si l'assistant est interrompu, il recommencera plus tard et verra que la lettre est toujours dans le tiroir.

L'Outbox Pattern fonctionne exactement de la même manière :

1. On crée une table `Outbox` dans la même base de données que nos données métier (ex: la base de données du
   `OrderService`).
2. Lorsqu'on crée une commande, on démarre une **transaction de base de données locale unique**.
3. À l'intérieur de cette transaction, on fait **deux choses** :
    * On `INSERT` la nouvelle commande dans la table `Orders`.
    * On `INSERT` l'événement (`OrderCreatedEvent`) dans la table `Outbox`.
4. On **valide (commit) la transaction**.

Comme ces deux opérations se produisent dans la même transaction ACID, c'est **atomique**. Soit les deux réussissent,
soit les deux échouent. Il est maintenant impossible d'avoir une commande sans son événement correspondant.

5. Un **processus de relais** (worker) séparé scanne la table `Outbox` à intervalles réguliers, lit les événements non
   publiés, les envoie au bus de messages, puis les marque comme "publiés".

```plantuml
@startuml
skinparam monochrome true

participant "Controller" as Ctrl
database "DB Transaction" as Txn
box "OrderService DB"
    participant "Table 'Orders'" as OT
    participant "Table 'Outbox'" as OBT
end box
participant "Relay Process" as RP
participant "Message Broker" as MB

activate Ctrl
Ctrl -> Txn : 1. BEGIN TRANSACTION

    Txn -> OT : 2. INSERT INTO Orders
    Txn -> OBT : 3. INSERT INTO Outbox

Ctrl -> Txn : 4. COMMIT
deactivate Ctrl

... Plus tard (déclenchement périodique) ...

' Correction : On déclenche l'activation par un message (ex: un timer ou auto-réveil)
RP -> RP : 5. Réveil du processus
activate RP
RP -> OBT : 6. Lit les événements non publiés
OBT --> RP : Liste des événements
RP -> MB : 7. Publie l'événement
RP -> OBT : 8. Marque l'événement comme publié
deactivate RP

@enduml
```

![worker.svg](worker.svg)


### 2. Sagas (Choreography) : Gérer les workflows longs

L'Outbox Pattern résout le problème de la publication fiable. Mais comment gérer un processus métier complexe qui
implique une séquence d'étapes à travers plusieurs services ? Par exemple : "Réserver le stock", PUIS "Traiter le
paiement", PUIS "Expédier la commande". C'est le rôle du **Saga Pattern**.

Une Saga gère une "transaction distribuée" via une séquence d'événements et de transactions locales. Si une étape
échoue, la Saga est responsable d'exécuter des **actions de compensation** pour annuler les étapes précédentes.

Il y a deux types de Sagas :

* **Chorégraphie (Choreography) :** Les services s'écoutent mutuellement et réagissent aux événements des autres, sans
  coordinateur central. C'est une danse où chaque danseur sait quoi faire quand il entend une certaine musique.
* **Orchestration :** Un service central (l'Orchestrateur) dicte à chaque service ce qu'il doit faire. C'est un chef d'
  orchestre qui dit au violon de jouer, puis à la flûte.

Nous allons nous concentrer sur la **Chorégraphie**, qui est plus découplée et plus alignée avec la philosophie
événementielle.

**Exemple de Saga en Chorégraphie pour une commande :**

1. `OrderService` publie `OrderCreatedEvent`.
2. `PaymentService` écoute `OrderCreatedEvent`, traite le paiement.
    * **Succès :** Il publie `PaymentSucceededEvent`.
    * **Échec :** Il publie `PaymentFailedEvent`.
3. `StockService` écoute `PaymentSucceededEvent`, réserve le stock.
    * **Succès :** Il publie `StockReservedEvent`.
    * **Échec (stock insuffisant) :** Il publie `StockReservationFailedEvent`.
4. `OrderService` écoute `StockReservedEvent` et passe la commande au statut `AwaitingShipment`.

**Gestion de l'échec (Compensation) :**

* `OrderService` écoute `PaymentFailedEvent` et passe la commande au statut `Cancelled`. Fin de la Saga.
* `PaymentService` écoute `StockReservationFailedEvent`. Il doit **compenser** son action précédente : il **rembourse**
  le paiement et publie `PaymentRefundedEvent`.
* `OrderService` écoute `StockReservationFailedEvent` et `PaymentRefundedEvent` et passe la commande au statut
  `Cancelled`.

C'est une chaîne d'événements et de contre-événements qui garantit que le système finit toujours dans un état cohérent.

### Exercice 17 : Fiabiliser la publication

Vous travaillez sur le `OrderService`. Vous venez d'implémenter la logique pour sauvegarder une commande en base de
données et publier un événement sur RabbitMQ. Votre code ressemble à ceci (pseudo-code) :

```c#
public void CreateOrder(OrderData data)
{
    // Étape 1 : Sauvegarder en base
    _dbContext.Orders.Add(new Order(data));
    _dbContext.SaveChanges(); // Commit en base de données

    // --- LE SERVICE PEUT PLANTER ICI ! ---

    // Étape 2 : Publier l'événement
    _rabbitMqClient.Publish("OrderCreatedEvent", data);
}
```

**Votre tâche :**

1. Identifiez le problème fondamental de ce code.
2. Décrivez, en utilisant l'Outbox Pattern, comment vous réécririez cette méthode pour la rendre fiable. Vous n'avez pas
   besoin d'écrire le code C# complet, mais décrivez les étapes logiques et les interactions avec les tables.

#### Correction exercice 17 {collapsible="true"}

1. **Le Problème :**
   Le problème est que les deux opérations (sauvegarde en base de données et publication sur RabbitMQ) ne sont **pas
   atomiques**. Si le service ou la machine s'arrête brutalement après le `_dbContext.SaveChanges()` mais avant que
   `_rabbitMqClient.Publish()` n'ait pu confirmer la publication, la commande sera dans la base de données, mais
   l'événement sera perdu à jamais.

2. **Solution avec l'Outbox Pattern :**

   **Prérequis :** Ajouter une table `OutboxEvent` dans la base de données du `OrderService`. Cette table aura des
   colonnes comme `Id`, `EventType`, `EventPayload` (le JSON du message), `IsPublished` (un booléen).

   **Nouvelle logique de la méthode `CreateOrder` :**

    1. **Démarrer une transaction de base de données locale :**
       `using var transaction = _dbContext.Database.BeginTransaction();`

    2. **Effectuer les opérations métier ET la préparation de l'événement À L'INTÉRIEUR de la transaction :**
        * Créer la nouvelle entité `Order`.
        * Ajouter l'ordre au `DbContext` : `_dbContext.Orders.Add(newOrder);`
        * Créer l'objet événement `OrderCreatedEvent`.
        * Sérialiser cet événement en JSON.
        * Créer une nouvelle entité `OutboxEvent` avec le type et le payload de l'événement, et `IsPublished = false`.
        * Ajouter cet événement outbox au `DbContext` : `_dbContext.OutboxEvents.Add(newEvent);`

    3. **Valider la transaction :**
       `_dbContext.SaveChanges();`
       `transaction.Commit();`

   À ce stade, la commande ET son événement sont sauvegardés de manière atomique.

   **Processus de relais (en arrière-plan) :**

    1. Un service en arrière-plan (worker) se réveille toutes les X secondes.
    2. Il interroge la table `OutboxEvent` : `SELECT * FROM OutboxEvents WHERE IsPublished = false`.
    3. Pour chaque événement trouvé :
        * Il tente de le publier sur RabbitMQ.
        * Si la publication réussit, il met à jour la ligne dans la table `OutboxEvent` pour `IsPublished = true`.
    4. Ce processus doit être idempotent (s'il publie un événement deux fois par erreur, cela ne doit pas causer de
       problème, ou les consommateurs doivent pouvoir gérer les doublons).

### Conclusion de ce chapitre et du module

Vous avez maintenant les outils conceptuels pour gérer la cohérence dans une architecture événementielle. L'**Outbox
Pattern** est votre garantie contre la perte de messages, assurant que ce qui se passe dans votre service est fidèlement
communiqué au reste du monde. La **Saga** est votre plan pour orchestrer des processus métier complexes et
multi-services de manière découplée et résiliente.

Au cours de ce module, vous avez fait un bond énorme :

* Vous êtes passé de la communication **synchrone** à la communication **asynchrone**.
* Vous avez découvert la puissance du pattern **Pub/Sub** et des **bus de messages** comme RabbitMQ.
* Vous avez appris à rendre cette communication **fiable** avec l'Outbox Pattern.

Vous êtes maintenant prêt à construire des systèmes distribués qui sont non seulement décomposés, mais aussi
véritablement découplés et scalables. Le TP suivant vous permettra de mettre tout cela en pratique en faisant
communiquer `OrderService` et `PaymentService` via RabbitMQ.