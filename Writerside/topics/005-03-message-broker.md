# Bus de Messages : RabbitMQ / Azure Service Bus

Nous avons établi que pour une communication asynchrone fiable, nous avons besoin d'un intermédiaire : le **bus de
messages** (ou **Message Broker**). Ce composant d'infrastructure est le cœur de notre architecture événementielle. Il
agit comme un facteur postal : il reçoit les lettres (messages) des expéditeurs (publishers), les trie, et les distribue
dans les bonnes boîtes aux lettres (files d'attente) pour que les destinataires (subscribers) puissent les récupérer
quand ils le souhaitent.

Il existe de nombreuses technologies pour cela (Kafka, Azure Service Bus, AWS SQS, etc.), mais nous allons nous
concentrer sur l'une des plus populaires et polyvalentes : **RabbitMQ**.

### Qu'est-ce que RabbitMQ ?

RabbitMQ est un "message broker" open-source, mature et très populaire. Il implémente un protocole nommé **AMQP (
Advanced Message Queuing Protocol)**. Pensez à AMQP comme le "HTTP" du messaging : un standard qui définit comment les
messages doivent être structurés et échangés.

**L'analogie du tri postal**

Imaginez un grand centre de tri postal.

* **Publisher :** Vous déposez une lettre dans une boîte aux lettres. Vous ne savez pas comment elle va arriver à
  destination, vous faites juste confiance au système postal.
* **Exchange (l'Échangeur) :** C'est le premier point d'entrée au centre de tri. Son rôle est de regarder l'adresse sur
  l'enveloppe (une "routing key") et de décider vers quel service de distribution l'envoyer. Il existe plusieurs types
  d'échangeurs :
    * **Direct :** "Si l'adresse est exactement 'Paris', envoie la lettre au service de distribution parisien."
    * **Topic :** "Si l'adresse correspond au motif 'france.paris.*', envoie la lettre au service parisien." (Très
      puissant pour le filtrage).
    * **Fanout :** "Peu importe l'adresse, fais une copie de cette lettre et envoie-la à TOUS les services de
      distribution partenaires." (Idéal pour diffuser un événement à plusieurs subscribers).
* **Queue (la File d'attente) :** C'est le casier du facteur. Chaque service de distribution dépose les lettres dans des
  files d'attente spécifiques. Une file d'attente stocke les messages de manière durable jusqu'à ce qu'un consommateur
  vienne les chercher.
* **Binding (la Liaison) :** C'est la règle qui dit à un échangeur comment acheminer les messages vers une file d'
  attente. "Lie l'échangeur 'courrier_national' à la file d'attente 'lettres_pour_paris' avec la clé de routage '
  Paris'."
* **Consumer (Subscriber) :** C'est le facteur qui vient vider son casier (la file d'attente) pour distribuer le
  courrier.

```plantuml
@startuml
skinparam monochrome true

cloud "Publisher" as P
queue "Queue A" as QA
queue "Queue B" as QB
database "Exchange" as E
cloud "Consumer A" as CA
cloud "Consumer B1" as CB1
cloud "Consumer B2" as CB2

P -> E : Message (avec Routing Key)
E --> QA : Binding
E --> QB : Binding
QA --> CA
QB --> CB1
QB --> CB2


note "L'Exchange route le message\nvers la ou les bonnes Queues\nen fonction de la Routing Key\net des Bindings." as N1
E .. N1

note "Les messages attendent dans la Queue\njusqu'à ce qu'un Consumer soit prêt." as N2
QA .. N2

note "Plusieurs instances d'un Consumer\npeuvent se répartir la charge\nd'une même Queue (scalabilité)." as N3
QB .. N3
@enduml
```

### Installation et utilisation locale avec Docker

La manière la plus simple de démarrer avec RabbitMQ en développement est d'utiliser Docker.

<procedure title="Lancer RabbitMQ avec Docker">
1.  **Assurez-vous que Docker Desktop est installé et en cours d'exécution.**
2.  **Exécutez la commande suivante dans votre terminal :**
    ```bash
    docker run -d --hostname my-rabbit --name some-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:3-management
    ```
    *   `-d` : lance le conteneur en arrière-plan (detached).
    *   `-p 5672:5672` : mappe le port AMQP du conteneur à votre machine locale. C'est sur ce port que nos applications vont se connecter.
    *   `-p 15672:15672` : mappe le port de l'interface de gestion web.
    *   `rabbitmq:3-management` : utilise l'image officielle de RabbitMQ qui inclut une interface de gestion très pratique.

3. **Accédez à l'interface de gestion**
   Ouvrez votre navigateur et allez sur `http://localhost:15672`.
    * Identifiant par défaut : `guest`
    * Mot de passe par défaut : `guest`

   Vous pouvez maintenant voir les échangeurs, les files d'attente, et les messages qui transitent en temps réel !

</procedure>

### Utilisation en .NET avec une bibliothèque cliente

Pour interagir avec RabbitMQ depuis notre code C#, nous avons deux approches principales :

1. **`RabbitMQ.Client` :** C'est la bibliothèque cliente officielle, de bas niveau. Elle vous donne un contrôle total
   sur le protocole AMQP, mais peut être verbeuse à utiliser.
2. **Bibliothèques d'abstraction (MassTransit, NServiceBus) :** Ce sont des frameworks de plus haut niveau qui se
   construisent au-dessus de `RabbitMQ.Client` (ou d'autres transports). Ils simplifient énormément la publication, la
   souscription, la gestion des erreurs, le pattern saga, etc. Pour une application de production, leur utilisation est
   fortement recommandée.

Pour notre formation, nous allons commencer avec `RabbitMQ.Client` pour bien comprendre les mécanismes de base.

**Exemple : Publier un événement `OrderCreatedEvent`**

```c#
// Dans le OrderService, après avoir installé le NuGet "RabbitMQ.Client"

// 1. Créer une connexion
var factory = new ConnectionFactory() { HostName = "localhost" };
using var connection = factory.CreateConnection();
using var channel = connection.CreateModel();

// 2. Déclarer un échangeur de type "fanout" (qui diffuse à tous)
channel.ExchangeDeclare(exchange: "order_events", type: ExchangeType.Fanout);

// 3. Préparer le message
var message = new { OrderId = 123, Amount = 99.99 };
var body = Encoding.UTF8.GetBytes(JsonSerializer.Serialize(message));

// 4. Publier le message sur l'échangeur
channel.BasicPublish(exchange: "order_events",
                     routingKey: "", // Pas besoin de clé pour un fanout
                     basicProperties: null,
                     body: body);

Console.WriteLine(" [x] Sent {0}", message);
```

**Exemple : Consommer l'événement dans le `PaymentService`**

```c#
// Dans le PaymentService, après avoir installé "RabbitMQ.Client"

// 1. Créer une connexion
var factory = new ConnectionFactory() { HostName = "localhost" };
using var connection = factory.CreateConnection();
using var channel = connection.CreateModel();

// 2. Déclarer le même échangeur
channel.ExchangeDeclare(exchange: "order_events", type: ExchangeType.Fanout);

// 3. Déclarer une file d'attente (RabbitMQ lui donnera un nom unique)
var queueName = channel.QueueDeclare().QueueName;

// 4. Lier la file d'attente à l'échangeur (Binding)
channel.QueueBind(queue: queueName,
                  exchange: "order_events",
                  routingKey: "");

// 5. Mettre en place le consommateur
var consumer = new EventingBasicConsumer(channel);
consumer.Received += (model, ea) =>
{
    var body = ea.Body.ToArray();
    var message = Encoding.UTF8.GetString(body);
    Console.WriteLine(" [x] Received {0}", message);
};
channel.BasicConsume(queue: queueName,
                     autoAck: true, // Message considéré comme traité dès réception
                     consumer: consumer);
```

<warning>
`autoAck: true` est pratique pour les exemples, mais dangereux en production. Si le service plante après avoir reçu le message mais avant de l'avoir traité, le message est perdu. On utilise généralement `autoAck: false` et on envoie un acquittement manuel (`channel.BasicAck(...)`) seulement après que le traitement soit terminé avec succès.
</warning>

### Exercice 16 : Choix de la topologie RabbitMQ

Vous devez concevoir la topologie RabbitMQ pour le flux de tweet de l'exercice précédent. Vous avez un événement
`TweetPostedEvent`.
Les besoins sont :

* Le `TimelineService` doit recevoir tous les `TweetPostedEvent`.
* Le `NotificationService` doit recevoir tous les `TweetPostedEvent`.
* Plus tard, un `AnalyticsService` devra aussi recevoir tous les `TweetPostedEvent`.

**Votre tâche :**
Quel **type d'échangeur** (`Direct`, `Topic`, `Fanout`) choisiriez-vous pour l'événement `TweetPostedEvent` ? Comment
configureriez-vous les files d'attente et les liaisons pour chaque service subscriber ?

#### Correction exercice 16 {collapsible="true"}

**Le meilleur choix est un échangeur de type `Fanout`.**

* **Justification :** Le pattern `Fanout` (diffusion) est spécifiquement conçu pour le cas où un même message doit être
  distribué à plusieurs consommateurs indépendants. Il diffuse une copie de chaque message à toutes les files d'attente
  qui lui sont liées.

**Configuration :**

1. **Publisher (`TweetService`) :**
    * Il publiera tous les `TweetPostedEvent` sur un échangeur nommé `tweet_events` de type `Fanout`. Il n'a pas besoin
      de spécifier de clé de routage.

2. **Subscribers :**
    * **`TimelineService` :** Il créera une file d'attente durable nommée `timeline_service_queue` et la liera (`bind`)
      à l'échangeur `tweet_events`.
    * **`NotificationService` :** Il créera sa propre file d'attente, `notification_service_queue`, et la liera
      également à l'échangeur `tweet_events`.
    * **`AnalyticsService` :** Quand ce service sera développé, il créera sa file d'attente `analytics_service_queue` et
      la liera au même échangeur `tweet_events`.

De cette manière, chaque message publié sur `tweet_events` sera copié et envoyé dans les trois files d'attente,
permettant à chaque service de le traiter de manière indépendante.

### Conclusion de ce chapitre

Le bus de messages n'est plus un concept abstrait pour vous. Vous comprenez les mécanismes fondamentaux de RabbitMQ (
Exchange, Queue, Binding) et vous savez comment le mettre en place localement avec Docker pour commencer à expérimenter.

Nous avons vu que la publication d'un événement est simple, mais nous avons aussi soulevé un problème critique : comment
garantir que la sauvegarde en base de données ET la publication de l'événement se fassent de manière atomique ? C'est le
sujet de notre dernier chapitre de ce module, où nous découvrirons le pattern qui résout ce problème.