# Module 3 : Conclusion

Excellent travail sur ce module ! Vous avez franchi une étape décisive : vos services ne sont plus des coquilles vides,
ils ont maintenant une mémoire. Ils peuvent se souvenir, stocker et gérer des informations de manière durable. C'est le
passage de la théorie à une application réellement fonctionnelle.

### Ce que vous avez accompli

En reprenant notre analogie de l'aire de restauration, vous êtes désormais bien plus qu'un simple concepteur de stands.
Vous êtes aussi devenu un gestionnaire d'inventaire expert.

* Vous avez compris la règle d'or : chaque stand doit avoir son **propre garde-manger privé et verrouillé** (
  `Database per Service`). C'est le secret pour garantir l'autonomie et éviter le chaos.
* Vous savez comment aménager ce garde-manger. Vous connaissez les avantages du **robot de cuisine multifonction** (
  `Entity Framework Core`) pour la productivité, et ceux du **couteau de chef de précision** (`Dapper`) pour la
  performance. Vous êtes capable de choisir le bon outil pour la bonne tâche.
* Vous avez un système infaillible pour suivre les changements. Grâce aux **plans d'architecte et aux notes d'avenant
  ** (`Migrations EF Core`), chaque modification de l'aménagement de votre garde-manger est tracée, contrôlée et
  reproductible.
* Enfin, vous avez entrevu comment les stands peuvent collaborer sur des commandes complexes (comme un menu "pizza +
  boisson") sans se bloquer mutuellement, grâce au principe de la **commande par courrier** (`Cohérence Éventuelle`).

Vos services sont maintenant autonomes, non seulement dans leur code, mais aussi dans leurs données. C'est une
réalisation fondamentale dans la construction d'une architecture microservices robuste.

### Auto-évaluation

Prenez un moment pour valider votre compréhension des concepts de ce module. C'est essentiel avant de passer à l'étape
suivante, qui s'appuiera fortement sur ces acquis.

**Questions à choix multiples**

1. Quel est le principal avantage du principe "Database per Service" ?
    * a) Il réduit le coût total des bases de données.
    * b) Il garantit l'autonomie des services et le découplage au niveau des données.
    * c) Il simplifie les requêtes de jointure entre les données de différents services.
    * d) Il rend les transactions distribuées plus faciles.

2. Dans quel scénario Dapper serait-il un meilleur choix qu'Entity Framework Core ?
    * a) Pour un service simple avec des opérations CRUD basiques où la vitesse de développement est prioritaire.
    * b) Pour un service qui doit exécuter une requête de lecture très complexe et hautement optimisée pour un tableau
      de bord.
    * c) Quand on a besoin d'un système de migration de base de données intégré.
    * d) Quand on souhaite changer de fournisseur de base de données facilement.

3. À quoi sert la commande `dotnet ef migrations add MyNewChange` ?
    * a) Elle applique immédiatement les changements du modèle C# à la base de données.
    * b) Elle génère un fichier de code C# qui décrit les changements entre le modèle actuel et la dernière migration.
    * c) Elle annule la dernière migration appliquée à la base de données.
    * d) Elle crée un script SQL pour mettre à jour la base de données.

4. Qu'est-ce que la "cohérence éventuelle" ?
    * a) Un état où la base de données est peut-être corrompue.
    * b) Un modèle où les transactions sont toujours immédiatement visibles par tous les services.
    * c) Un modèle de système distribué qui garantit que, en l'absence de nouvelles mises à jour, toutes les lectures
      d'une donnée finiront par retourner la dernière valeur mise à jour.
    * d) Une technique pour forcer la cohérence forte entre plusieurs bases de données.

5. Quelle est la fonction de la table `__EFMigrationsHistory` ?
    * a) Elle stocke une sauvegarde de toutes les données avant chaque migration.
    * b) Elle contient l'historique de toutes les requêtes SQL exécutées par EF Core.
    * c) C'est une table de log pour les erreurs de migration.
    * d) Elle permet à EF Core de savoir quelles migrations ont déjà été appliquées à la base de données pour ne pas les
      rejouer.

**Questions ouvertes**

6. Votre `OrderService` a besoin d'afficher le nom du client sur une commande. Le nom du client est géré par le
   `UserService`. Décrivez comment le `OrderService` obtient cette information sans violer le principe "Database per
   Service".
7. Vous venez de supprimer une propriété `IsActive` de votre classe C# `User`. Décrivez les deux commandes `dotnet ef`
   que vous devez exécuter, et dans quel ordre, pour que ce changement soit répercuté dans votre base de données.
8. Expliquez la différence fondamentale entre une "jointure SQL" (dans un monolithe) et une "jointure applicative" (dans
   les microservices).

### Pour aller plus loin

La gestion des données est un domaine vaste et passionnant. Si vous souhaitez approfondir :

* **Patterns de persistance avancés :** Renseignez-vous sur les patterns CQRS (Command Query Responsibility Segregation)
  et Event Sourcing. Ce sont des manières très puissantes de gérer les données dans des systèmes complexes, qui
  s'alignent parfaitement avec la philosophie des microservices.
* **Transactions distribuées (Saga Pattern) :** Nous avons évoqué le problème de la cohérence. Le "Saga Pattern" est une
  solution mature pour gérer des "transactions" longues qui s'étendent sur plusieurs services, en utilisant une
  chorégraphie d'événements et de compensations.
* **Bases de données NoSQL :** Prenez le temps d'installer et de tester une base de données comme MongoDB ou Redis.
  Essayez de construire un petit service autour d'elle pour comprendre sa philosophie et ses cas d'usage.

### Suggestions de projets pour pratiquer

* **Niveau Débutant :**
    * **Projet :** Faire persister les données du `UserService` (si vous en avez créé un).
    * **Piste technique :** Créez une entité `User` (Id, Name, Email, PasswordHash). Mettez en place un `UserDbContext`
      avec EF Core et SQLite. Créez la migration initiale et adaptez les endpoints de votre `UserController` pour qu'ils
      utilisent le DbContext.

* **Niveau Intermédiaire :**
    * **Projet :** Mettre en place la persistance pour le `OrderService`.
    * **Piste technique :** Concevez les entités `Order` et `OrderItem`. L'entité `Order` aura une relation "
      un-à-plusieurs" avec `OrderItem`. Configurez cette relation dans votre `OrderDbContext` en utilisant EF Core.
      Créez les migrations et implémentez l'endpoint `POST /orders` pour qu'il sauvegarde une commande et ses lignes
      associées dans la base de données.

* **Niveau Avancé :**
    * **Projet :** Implémenter le "Repository Pattern" dans le `CatalogService`.
    * **Piste technique :** Créez une interface `IProductRepository` qui définit les méthodes de persistance (ex:
      `GetByIdAsync`, `GetAllAsync`, `AddAsync`). Créez une classe `ProductRepository` qui implémente cette interface en
      utilisant le `CatalogDbContext`. Enfin, dans votre `ProductsController`, injectez `IProductRepository` au lieu du
      `DbContext` directement. Cela crée une couche d'abstraction supplémentaire qui découple votre logique métier de la
      technologie de persistance.

Nos services sont maintenant des silos fonctionnels, autonomes et dotés d'une mémoire. Mais pour créer une application
utile, ils vont devoir commencer à se parler. Le prochain module est entièrement consacré à ce sujet : la communication
inter-services. Nous allons explorer comment nos services peuvent collaborer, de manière synchrone et résiliente.