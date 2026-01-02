# Module 5 : Conclusion

Quel parcours ! Vous venez de franchir une étape conceptuelle majeure. En passant de la communication synchrone à la
communication asynchrone, vous avez débloqué un tout nouveau niveau de scalabilité, de résilience et de flexibilité pour
votre architecture. C'est l'une des compétences les plus importantes dans la conception de systèmes distribués modernes.

### Ce que vous avez accompli

Repensons à notre aire de restauration. Vous avez transformé radicalement la manière dont les commandes sont traitées.

* Vous avez compris pourquoi le serveur ne doit pas courir de stand en stand en attendant chaque préparation (*
  *transactions distribuées 2PC**), car c'est lent, fragile et source de blocages.
* Vous avez mis en place un **grand tableau d'affichage central** (`Bus de Messages RabbitMQ`) où les commandes sont
  simplement postées.
* Vos services n'attendent plus d'instructions directes. Le `OrderService` **publie** un fait ("Commande #123 créée !"),
  et les autres services (Payment, Notification) s'y **abonnent** et réagissent de manière autonome, chacun à son
  rythme.
* Plus important encore, vous avez mis en place un système de **boîte d'envoi** (`Outbox Pattern`) pour le serveur,
  garantissant qu'aucune commande n'est perdue entre sa prise en note et son affichage sur le tableau.

Vos services ne sont plus simplement découplés dans leur code ou leurs données ; ils sont maintenant découplés dans le *
*temps**. C'est ce découplage temporel qui permet à votre système de supporter des pics de charge, de tolérer des pannes
de services non critiques et d'évoluer en ajoutant de nouvelles fonctionnalités sans perturber l'existant.

### Auto-évaluation

Prenez un instant pour valider votre compréhension de ces concepts. Ils sont la clé pour construire des systèmes
véritablement à grande échelle.

**Questions à choix multiples**

1. Quel est le principal inconvénient de la communication synchrone que la communication asynchrone cherche à résoudre ?
    * a) Elle est moins sécurisée.
    * b) Elle est plus difficile à documenter avec Swagger.
    * c) Elle introduit un couplage temporel : l'appelant et l'appelé doivent être disponibles en même temps.
    * d) Elle ne fonctionne qu'avec le protocole HTTP.

2. Dans le pattern Publisher/Subscriber, que représente un "événement" ?
    * a) Une commande impérative demandant à un autre service de faire quelque chose.
    * b) Une notification indiquant qu'un fait métier significatif s'est produit dans le passé.
    * c) Une requête de données, similaire à un appel `GET`.
    * d) Un message d'erreur.

3. Dans l'écosystème RabbitMQ, quel composant est responsable de recevoir un message d'un publisher et de le router vers
   la ou les bonnes files d'attente ?
    * a) La File d'attente (Queue).
    * b) La Liaison (Binding).
    * c) Le Consommateur (Consumer).
    * d) L'Échangeur (Exchange).

4. Quel est l'objectif principal de l'Outbox Pattern ?
    * a) Rendre les appels HTTP plus rapides.
    * b) Garantir que la sauvegarde d'un état en base de données et la publication de l'événement correspondant sont
      atomiques.
    * c) Chiffrer les messages avant de les envoyer au bus de messages.
    * d) Valider le contenu des événements avant leur publication.

5. Vous souhaitez qu'un événement soit distribué à trois services subscribers différents et indépendants. Quel type
   d'échangeur RabbitMQ est le plus adapté ?
    * a) Direct
    * b) Topic
    * c) Fanout
    * d) Headers

**Questions ouvertes**

6. Expliquez pourquoi le protocole 2PC (Two-Phase Commit) est généralement considéré comme un anti-pattern dans les
   architectures microservices.
7. Votre `UserService`, après la création d'un utilisateur, publie un `UserCreatedEvent`. Plus tard, vous développez un
   nouveau `WelcomeEmailService` qui doit envoyer un email de bienvenue. Décrivez les changements que vous devez faire
   dans le `UserService` pour que cela fonctionne.
8. Un de vos services subscribers échoue constamment à traiter un message à cause d'un bug. Que se passe-t-il si vous
   n'avez pas de stratégie de "Dead Letter Queue" (DLQ) et que votre logique de re-tentative est infinie ?

### Pour aller plus loin

L'architecture événementielle est un monde en soi. Voici des pistes pour approfondir :

* **Bibliothèques d'abstraction :** Explorez des bibliothèques comme **MassTransit** ou **NServiceBus**. Elles
  simplifient énormément l'utilisation de RabbitMQ en .NET, en gérant automatiquement la sérialisation, le routage, les
  re-tentatives, les DLQ et le pattern Saga.
* **Apache Kafka :** Découvrez un autre type de bus de messages, Kafka. Contrairement à RabbitMQ qui est un "broker" de
  messages, Kafka est un "log d'événements distribué". Il est extrêmement performant et est souvent utilisé pour des cas
  d'usage de streaming de données en temps réel et d'analyse.
* **Idempotence :** Dans un système événementiel, un même événement peut être livré plusieurs fois (at-least-once
  delivery). Il est crucial que vos subscribers soient **idempotents**, c'est-à-dire que le traitement du même message
  plusieurs fois produise le même résultat que s'il n'avait été traité qu'une seule fois.

### Suggestions de projets pour pratiquer

* **Niveau Débutant :**
    * **Projet :** Rendre les files d'attente du `PaymentService` durables.
    * **Piste technique :** Dans le code du `OrderEventListener`, lors de la déclaration de la file d'attente (
      `channel.QueueDeclare`), passez l'argument `durable: true`. Faites le test de résilience de l'étape 4 du TP :
      arrêtez le `PaymentService`, publiez un événement, vérifiez dans l'interface RabbitMQ que le message est bien en
      attente dans la file, puis redémarrez le service pour voir le message se faire consommer.

* **Niveau Intermédiaire :**
    * **Projet :** Implémenter un `NotificationService`.
    * **Piste technique :** Créez un nouveau projet de service `NotificationService`. Faites en sorte qu'il s'abonne,
      lui aussi, à l'échangeur `order_events`. À la réception d'un `OrderCreatedEvent`, il doit simplement logger un
      message "Email de confirmation envoyé pour la commande XXX". Lancez les 3 services (`Order`, `Payment`,
      `Notification`) et vérifiez que les deux derniers réagissent bien au même événement.

* **Niveau Avancé :**
    * **Projet :** Implémenter le retour d'information (feedback loop).
    * **Piste technique :** Faites en sorte que le `PaymentService`, après avoir traité un paiement, publie son propre
      événement (`PaymentSucceededEvent` ou `PaymentFailedEvent`) sur un nouvel échangeur `payment_events`. Modifiez le
      `OrderService` pour qu'il soit également un subscriber, qu'il écoute ces événements de paiement et mette à jour le
      statut de la commande en conséquence (simulation en mémoire ou en base de données). C'est le début d'une Saga en
      chorégraphie.

Nos services communiquent désormais de manière asynchrone et découplée. Mais dans ce monde distribué, comment garder un
œil sur ce qui se passe ? Comment savoir si un service est en bonne santé ? Comment suivre une requête qui traverse
plusieurs services ? C'est le défi de l'**observabilité**, que nous aborderons dans le prochain module.