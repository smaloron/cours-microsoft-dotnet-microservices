# Module 5 : Événements et Messaging Asynchrone

Félicitations, vous avez rendu vos appels synchrones incroyablement robustes grâce à Polly. Cependant, même la
communication synchrone la plus résiliente a une faiblesse fondamentale : le **couplage temporel**. L'appelant (
`OrderService`) doit attendre une réponse de l'appelé (`CatalogService`). Les deux services doivent être disponibles *en
même temps* pour que l'interaction réussisse.

Et si nous pouvions briser cette contrainte ? Si un service pouvait simplement crier dans le vide "Hey, une commande
vient d'être créée !", et que tous les services intéressés pouvaient l'entendre et réagir, chacun à son propre rythme ?
C'est le monde de la communication asynchrone et des architectures événementielles.

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Comprendre** les limites de la communication synchrone et la complexité des transactions distribuées.
* **Concevoir** une communication asynchrone en utilisant le pattern fondamental Publisher/Subscriber.
* **Intégrer** un bus de messages (Message Broker) comme RabbitMQ pour découpler totalement vos services.
* **Appliquer** des patterns comme l'Outbox Pattern pour garantir la fiabilité de la publication d'événements.

### Pourquoi ce module est-il important pour vous ?

Imaginez le processus de commande dans notre aire de restauration. Avec l'approche synchrone que nous avons vue, le
serveur du comptoir de commande (`OrderService`) doit :

1. Appeler le stand à pizzas (`CatalogService`) pour vérifier le stock.
2. Appeler le système de paiement (`PaymentService`) pour valider la carte de crédit.
3. Appeler le service de fidélité (`LoyaltyService`) pour ajouter des points au compte du client.
4. Appeler le service de notification (`NotificationService`) pour envoyer un email de confirmation.

Si le `NotificationService` est un peu lent, le client attend au comptoir. Si le `LoyaltyService` est en panne, la
commande entière échoue. C'est inefficace et fragile.

**L'analogie du tableau d'affichage des commandes**

Et si, au lieu de courir entre les stands, le serveur adoptait une nouvelle méthode ?

1. Il prend la commande du client.
2. Il écrit les détails sur un ticket : "Commande #123 : 1 Pizza Reine, 1 Soda".
3. Il punaise ce ticket sur un **grand tableau d'affichage central**.
4. Son travail est **terminé**. Il peut immédiatement prendre la commande du client suivant.

De leur côté, les autres "services" regardent ce tableau :

* Le chef pizzaiolo voit le ticket, le prend et commence à préparer la pizza.
* L'employé du stand de boissons voit le ticket, le prend et prépare le soda.
* Le responsable de la comptabilité voit le ticket, le prend et traite le paiement.

Chacun travaille de manière **autonome et en parallèle**. Le serveur n'a pas besoin de savoir si le chef pizzaiolo est
occupé ou si la machine à soda est en panne. Le système est décentralisé et beaucoup plus efficace.

* Ce tableau d'affichage, c'est votre **bus de messages** (Message Broker) comme RabbitMQ.
* Chaque ticket punaisé est un **événement** (ou un **message**), comme `OrderCreatedEvent`.
* Le serveur est le **Publisher** (celui qui publie l'événement).
* Les chefs et les comptables sont les **Subscribers** (ceux qui s'abonnent et réagissent à l'événement).

Ce modèle est au cœur des systèmes distribués modernes, scalables et résilients.

<tabs>
<tab title="Communication Synchrone (Couplage Fort)">
L'appelant est bloqué en attendant la réponse de chaque service. Les services sont dépendants les uns des autres en temps réel.

```plantuml
@startuml
skinparam monochrome true
participant "OrderService" as OS
participant "PaymentService" as PS
participant "NotificationService" as NS

OS -> PS : 1. ProcessPayment()
activate OS
activate PS
PS --> OS : 2. OK
deactivate PS

OS -> NS : 3. SendEmail()
activate NS
NS --> OS : 4. OK
deactivate NS
deactivate OS

note right of NS
  Si NotificationService
  est lent ou en panne,
  la commande est bloquée.
end note
@enduml
```

</tab>
<tab title="Communication Asynchrone (Découplage)">
Le service publie un événement et continue son travail. Les autres services réagissent de manière indépendante.

```plantuml
@startuml
skinparam monochrome true

participant "OrderService" as OS
participant "Bus de Messages" as MB
participant "PaymentService" as PS
participant "NotificationService" as NS

OS -> MB : 1. Publie "OrderCreatedEvent"
activate OS
deactivate OS

' Utilisation de --> (tirets) au lieu de .. (points)
MB --> PS : 2a. Notifie
MB --> NS : 2b. Notifie

note right of NS
  OrderService est libéré
  immédiatement. Les autres
  services réagissent à
  l'événement de manière
  autonome.
end note
@enduml
```

![async-communication.svg](async-communication.svg)


</tab>
</tabs>

Préparez-vous à découpler vos services et à les rendre plus scalables que jamais 