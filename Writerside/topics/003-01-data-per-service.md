# Principe "Database per Service"

Nous avons effleuré ce sujet dans le premier module en parlant des anti-patterns, mais il est si fondamental qu'il
mérite son propre chapitre. Le principe **"Database per Service"** (une base de données par service) est sans doute la
règle la plus importante à respecter pour garantir le succès d'une architecture microservices. Elle est la clé de
l'autonomie et du découplage.

### L'analogie du compte bancaire personnel

Imaginez que toute votre famille (vous, vos parents, vos frères et sœurs) utilise un seul et unique compte bancaire
joint pour toutes les dépenses.

* **Chaos et manque de visibilité :** Il serait impossible de savoir qui a dépensé quoi et de gérer un budget personnel.
* **Couplage fort :** Si votre frère décide de vider le compte pour acheter une voiture, cela vous impacte directement :
  vous ne pouvez plus payer votre loyer. Une action unilatérale a des conséquences sur tout le monde.
* **Conflits et blocages :** Pour toute dépense importante, il faudrait que tout le monde se mette d'accord. Le
  processus serait lent et source de conflits.

C'est exactement ce qui se passe quand plusieurs microservices partagent la même base de données.

La solution évidente dans la vie réelle est que **chaque personne a son propre compte bancaire**. Chacun est responsable
de ses finances. Si vous avez besoin d'argent de la part de vos parents, vous ne prenez pas leur carte de crédit. Vous
leur **demandez** de vous faire un virement. Ce "virement" est l'équivalent d'un **appel API** entre services.

Le principe "Database per Service" applique cette logique saine à nos logiciels.

### Définition et avantages clés

Ce principe stipule que la base de données d'un microservice est **privée** et ne peut être accédée que par ce
microservice via sa propre couche de persistance. Aucun autre service n'est autorisé à s'y connecter directement.

**1. Autonomie et Découplage**
C'est l'avantage le plus important. L'équipe du `CatalogService` peut :

* **Modifier le schéma** de sa base de données (ajouter une table, renommer une colonne) sans avoir à consulter ou à
  coordonner avec l'équipe du `OrderService`.
* **Optimiser ses requêtes**, ajouter des index ou même changer complètement de technologie de base de données sans que
  personne d'autre ne s'en aperçoive.
* Le seul contrat qui lie les services est le **contrat d'API**, pas la structure interne de la base de données.

**2. Flexibilité Technologique (Polyglot Persistence)**
Chaque service a des besoins de stockage différents.

* Le `CatalogService` a peut-être besoin de capacités de recherche plein texte. Une base de données comme Elasticsearch
  ou une base SQL avec des index spécifiques serait idéale.
* Le `UserService` gère des données très structurées et transactionnelles (utilisateurs, rôles). Une base de données
  relationnelle (SQL Server, PostgreSQL) est parfaite.
* Un service de `ShoppingCart` qui gère des données volatiles et souvent lues/écrites pourrait bénéficier d'une base de
  données en mémoire ultra-rapide comme Redis.

Ce principe permet de choisir le **meilleur outil pour chaque tâche**.

```plantuml
@startuml
skinparam monochrome true
title "Flexibilité Technologique (Polyglot Persistence)"

node "CatalogService" {
  [API Produits] -- [Base de données SQL]
  note right: Idéal pour les données\nrelationnelles et structurées.
}

node "SearchService" {
  [API Recherche] -- [Base de données\n Full-Text (Elasticsearch)]
  note right: Optimisé pour la recherche\ntextuelle rapide.
}

node "ShoppingCartService" {
  [API Panier] -- [Base de données\n In-Memory (Redis)]
  note right: Ultra-rapide pour les données\nsesssion et le cache.
}
@enduml
```

**3. Scalabilité Indépendante**
Les charges de travail ne sont pas uniformes.

* Le `CatalogService` peut subir une charge de lecture très intense, nécessitant des réplicas de base de données en
  lecture seule.
* Le `OrderService` peut avoir une charge d'écriture intense lors des pics de vente, nécessitant une base de données
  optimisée pour les écritures rapides.

Le principe "Database per Service" permet de mettre à l'échelle la persistance de chaque service indépendamment des
autres, optimisant ainsi les coûts et les performances.

### Les Conséquences et les Nouveaux Défis

Cette autonomie a un prix. Elle introduit de nouveaux défis que le monolithe, avec sa base de données unique, n'avait
pas.

**1. Comment joindre des données entre services ?**
Dans un monolithe, si vous voulez afficher une commande avec le nom des produits, vous faites une simple jointure SQL :
`SELECT * FROM Orders o JOIN Products p ON o.ProductId = p.Id`.
**Ceci est maintenant impossible et interdit !**

La solution est de faire une **"jointure applicative"**. Le `OrderService`, après avoir récupéré les données de la
commande de sa propre base, doit faire un appel API au `CatalogService` pour récupérer les informations des produits
correspondants.

**2. Comment garantir la cohérence des données (Transactions) ?**
Dans un monolithe, pour créer une commande, vous pouviez faire une transaction unique :
`BEGIN TRANSACTION;`
`INSERT INTO Orders (...);`
`UPDATE Products SET Stock = Stock - 1 WHERE Id = ...;`
`COMMIT;`
C'était atomique : soit tout réussissait, soit tout échouait.

Avec des bases de données séparées, cette transaction ACID distribuée sur plusieurs services est extrêmement complexe et
souvent déconseillée (voir le protocole 2PC - Two-Phase Commit). Nous devons adopter un nouveau modèle de cohérence.
C'est ici qu'intervient la **cohérence éventuelle**, que nous introduirons à la fin de ce module.

### Exercice 9 : Scénario de conception

Vous concevez une plateforme de e-learning. Vous avez identifié deux Bounded Contexts principaux :

1. **Gestion des Cours (`CourseService`) :** Responsable de la création des cours, des leçons, du contenu vidéo, etc.
2. **Gestion des Inscriptions (`EnrollmentService`) :** Responsable de l'inscription des étudiants aux cours et du suivi
   de leur progression (ex: "leçon 3/10 complétée").

**Votre tâche :**

1. Décrivez quelles données chaque service devrait posséder dans sa base de données privée.
2. Un étudiant est connecté et regarde la page d'un cours. L'interface doit afficher les détails du cours (titre,
   description) ET si l'étudiant est déjà inscrit à ce cours. Décrivez la séquence d'appels API nécessaires pour que l'
   interface puisse afficher ces informations, en respectant le principe "Database per Service".

#### Correction exercice 9 {collapsible="true"}

**1. Données possédées par chaque service**

* **`CourseService Database` :**
    * Table `Courses` (Id, Title, Description, AuthorId, etc.)
    * Table `Lessons` (Id, CourseId, Title, VideoUrl, etc.)
    * Le `CourseService` est le propriétaire de tout ce qui définit un cours.

* **`EnrollmentService Database` :**
    * Table `Enrollments` (Id, StudentId, CourseId, Status, etc.)
    * Table `Progress` (Id, EnrollmentId, LessonId, CompletedDate, etc.)
    * Ce service ne connaît que les *références* aux étudiants et aux cours (des ID), mais pas leurs détails (comme le
      titre du cours ou le nom de l'étudiant).

**2. Séquence d'appels pour la page de cours**

L'interface utilisateur (ou une API Gateway qui agrège les appels) doit orchestrer les appels suivants :

1. **Appel 1 (au `CourseService`) :**
    * Le client fait un `GET /api/courses/{courseId}`.
    * Le `CourseService` retourne toutes les informations sur le cours (titre, description, liste des leçons, etc.)
      depuis sa propre base de données.

2. **Appel 2 (au `EnrollmentService`) :**
    * Parallèlement ou après le premier appel, le client fait un
      `GET /api/enrollments?studentId={currentUserId}&courseId={courseId}`.
    * Le `EnrollmentService` regarde dans sa base de données s'il existe une entrée correspondant à cet étudiant et ce
      cours.
    * Il retourne une réponse simple, par exemple `{ "isEnrolled": true, "progress": "3/10" }` ou
      `{ "isEnrolled": false }`.

3. **Agrégation :**
    * L'interface utilisateur reçoit les réponses des deux appels et combine les informations pour afficher la page
      complète : le titre du cours venant du premier appel, et le bouton "Reprendre la lecture" ou "S'inscrire" en
      fonction de la réponse du deuxième appel.

Ce processus est une "jointure applicative". C'est un pattern fondamental dans les architectures microservices.

### Conclusion de ce chapitre

Vous comprenez maintenant pourquoi le principe "Database per Service" est non négociable. Il est le garant de
l'autonomie, de la flexibilité et de la scalabilité qui sont la promesse même des microservices. Vous êtes également
conscient des nouveaux défis que cela impose, notamment en matière de récupération de données et de gestion de la
cohérence.

Maintenant que nous avons décidé de donner à chaque service son propre "garde-manger", la question suivante est :
comment allons-nous construire les étagères à l'intérieur ? C'est ce que nous verrons dans le prochain chapitre en
explorant différentes technologies de persistance.