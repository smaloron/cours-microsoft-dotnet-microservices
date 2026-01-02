# Introduction aux Microservices

Dans le chapitre précédent, nous avons vu notre "couteau suisse" monolithique devenir trop lourd et complexe. Nous avons
compris que pour certaines tâches, des outils spécialisés sont bien plus efficaces. Il est temps de découvrir comment
construire cette "boîte à outils" d'expert, où chaque outil est parfaitement adapté à sa fonction. C'est l'essence même
de l'architecture microservices.

### L'analogie de l'aire de restauration (Food Court)

Revenons à notre restaurant monolithique qui peine à gérer son succès. La solution n'est pas d'agrandir indéfiniment la
cuisine centrale, mais de la réorganiser complètement.

Imaginez que nous la transformions en une **aire de restauration**.

* Le **stand à pizzas** (`CatalogService`) a son propre four, ses ingrédients et son pizzaiolo. Il ne fait que des
  pizzas, mais il les fait exceptionnellement bien.
* Le **stand à boissons** (`PaymentService`) a ses propres frigos et machines. Il gère uniquement les paiements et la
  distribution des boissons.
* Un **comptoir de commande central** (`OrderService`) prend les commandes des clients, puis envoie des "tickets" au
  stand à pizzas et au stand à boissons.

Chaque stand est une entreprise indépendante (un **microservice**). Ils peuvent être gérés par des équipes différentes,
utiliser des équipements différents (technologies) et si le stand à pizzas est en rupture de stock de mozzarella, vous
pouvez toujours commander une boisson. L'ensemble du système est plus résilient et plus facile à faire évoluer.

### Qu'est-ce qu'une architecture microservices ?

L'architecture microservices est un style architectural qui structure une application comme une **collection de petits
services autonomes, modélisés autour d'un domaine métier**.

Voici les principes clés qui définissent un microservice :

* **Petite taille et focalisation (Single Responsibility) :** Chaque service est responsable d'une seule capacité
  métier. Il fait une chose, et il la fait bien.
* **Autonomie :** Chaque service peut être développé, testé, déployé et mis à l'échelle de manière indépendante des
  autres. Une mise à jour du `PaymentService` ne nécessite pas de redéployer le `CatalogService`.
* **Faible couplage (Loosely Coupled) :** Les services communiquent entre eux via des interfaces bien définies (des
  APIs), mais ne partagent pas leur code interne ni leurs données. Changer l'implémentation d'un service ne doit pas
  impacter les autres, tant que le contrat d'API est respecté.
* **Propriété des données :** Chaque service est propriétaire de ses propres données et de sa propre base de données. Le
  `CatalogService` ne peut pas accéder directement à la base de données du `OrderService`.

```plantuml
@startuml
skinparam monochrome true
skinparam packageStyle rectangle
title "Architecture Microservices : Vision Conceptuelle"

package "Système E-Commerce" {
    rectangle "Service Catalogue" as Catalog {
        component "API"
        component "Logique Métier"
        database "DB Produits"
    }

    rectangle "Service Commandes" as Orders {
        component "API"
        component "Logique Métier"
        database "DB Commandes"
    }

    rectangle "Service Utilisateurs" as Users {
        component "API"
        component "Logique Métier"
        database "DB Utilisateurs"
    }
}

Users ..> Orders : Communique via API
Orders ..> Catalog : Communique via API

note right of Catalog
  Déployable
  indépendamment
end note

@enduml
```

### Avantages vs. Inconvénients : Il n'y a pas de repas gratuit

Adopter les microservices apporte une puissance considérable, mais cette puissance a un coût en termes de complexité.

<tabs>
<tab title="Les Avantages (La promesse des microservices)">

* **Scalabilité granulaire :** Vous pouvez mettre à l'échelle uniquement les services qui en ont besoin. Si votre
  service de catalogue de produits est très sollicité pendant les soldes, vous pouvez en déployer 10 instances sans
  toucher au service de facturation qui, lui, est peu utilisé.
* **Résilience accrue :** La défaillance d'un service non critique n'entraîne pas la chute de toute l'application. Si le
  service de recommandation de produits tombe en panne, le client peut toujours chercher, commander et payer ses
  articles.
* **Agilité et déploiement rapide :** Des équipes plus petites et autonomes peuvent travailler sur des services
  distincts. Les cycles de développement et de déploiement sont beaucoup plus courts et moins risqués.
* **Liberté technologique :** Chaque service peut être développé avec la technologie la plus appropriée. Vous pouvez
  avoir un service en .NET pour la logique métier, un autre en Python pour du machine learning, et un troisième en
  Node.js pour des opérations temps réel.
* **Maintenance facilitée :** Il est beaucoup plus simple de comprendre, maintenir et faire évoluer une base de code de
  5 000 lignes qu'une base de code de 500 000 lignes.

</tab>
<tab title="Les Inconvénients (Le prix à payer)">

* **Complexité opérationnelle :** Gérer, déployer, et monitorer 1 monolithe est simple. En gérer 20 est un défi majeur.
  Vous avez besoin d'outils et de compétences en automatisation (CI/CD), orchestration et observabilité.
* **Transactions distribuées :** Assurer la cohérence des données à travers plusieurs services est très complexe.
  Comment garantir qu'un produit est bien retiré du stock (`CatalogService`) au moment où la commande est validée (
  `OrderService`) ?
* **Communication réseau :** Les appels entre services se font via le réseau. Cela introduit de la latence et des points
  de défaillance potentiels. Le réseau n'est jamais fiable à 100%.
* **Tests complexes :** Tester un processus métier qui traverse plusieurs services est bien plus difficile que de
  réaliser un test d'intégration sur un monolithe.
* **Observabilité :** Suivre une requête d'un utilisateur qui passe par 5 services différents pour trouver la source d'
  une erreur peut vite devenir un cauchemar sans les bons outils de traçage distribué.

</tab>
</tabs>

<warning>
**Les microservices ne sont pas une solution miracle !**

Ils ajoutent leur propre complexité. Une règle d'or souvent citée est : *"Si vous n'êtes pas capable de construire un
monolithe bien structuré, qu'est-ce qui vous fait penser que les microservices sont la solution ?"*
Adoptez les microservices pour résoudre des problèmes que vous avez réellement (scalabilité, agilité d'équipe), pas
parce que c'est à la mode.
</warning>

### Exercice 2 : Découper le blog en microservices

Reprenons notre application de blog de l'exercice précédent (gestion des articles, des commentaires et des
utilisateurs).

**Votre tâche :**
Proposez un découpage de cette application en microservices. Pour chaque service que vous identifiez :

1. Donnez-lui un nom.
2. Décrivez sa responsabilité principale.
3. Précisez quelles données il "possède".

#### Correction exercice 2 {collapsible="true"}

Voici une proposition de découpage logique pour l'application de blog :

**1. Service `UserService`**

* **Responsabilité :** Gérer tout ce qui concerne les utilisateurs. Cela inclut l'inscription, la connexion, la gestion
  des profils (nom, email, etc.) et l'authentification.
* **Données possédées :** La table des `Users` avec leurs identifiants, mots de passe hachés, et informations de profil.

**2. Service `PostService`**

* **Responsabilité :** Gérer le cycle de vie des articles de blog (CRUD : Create, Read, Update, Delete). Il est
  responsable du contenu, du titre, de la date de publication, etc.
* **Données possédées :** La table des `Posts`. Chaque `Post` contiendrait une référence à l'ID de l'auteur (
  `AuthorId`), mais pas l'objet `User` complet.

**3. Service `CommentService`**

* **Responsabilité :** Gérer les commentaires associés aux articles. Cela inclut l'ajout, la modération et la
  suppression des commentaires.
* **Données possédées :** La table des `Comments`. Chaque `Comment` contiendrait une référence à l'ID de l'article
  auquel il est rattaché (`PostId`) et à l'ID de l'utilisateur qui l'a posté (`UserId`).

**Diagramme des interactions :**

Ce diagramme montre comment ces services pourraient interagir. Notez que les dépendances sont des appels réseau (API),
pas des liens directs dans le code ou la base de données.

```plantuml
@startuml
skinparam monochrome true

!define BROWSER(name) rectangle "Navigateur du client" as name

BROWSER(Client)

package "Architecture Blog" {
    rectangle "UserService" as US
    rectangle "PostService" as PS
    rectangle "CommentService" as CS
}

database "UserDB"
database "PostDB"
database "CommentDB"

Client --> US : POST /register, POST /login
Client --> PS : GET /posts, POST /posts
Client --> CS : POST /posts/{id}/comments

PS ..> US : GET /users/{id} (pour récupérer le nom de l'auteur)
CS ..> US : GET /users/{id} (pour récupérer le nom du commentateur)

US -- UserDB
PS -- PostDB
CS -- CommentDB
@enduml
```

**Analyse de ce découpage :**
Ce découpage respecte les principes des microservices : chaque service a une responsabilité unique et gère ses propres
données. Pour afficher un article avec le nom de l'auteur et les commentaires, l'interface utilisateur (ou une API
Gateway) devrait faire plusieurs appels : un au `PostService` pour l'article, puis un au `UserService` pour les détails
de l'auteur, et enfin un au `CommentService` pour les commentaires.

### Conclusion de ce chapitre

Vous savez maintenant ce que sont les microservices, non seulement en théorie mais aussi en pratique. Vous comprenez la
balance entre leurs puissants avantages et la complexité qu'ils introduisent. Nous avons vu que passer d'un monolithe à
des microservices est avant tout un exercice de **découpage métier**.

La question la plus importante demeure : comment bien faire ce découpage ? Comment définir les frontières entre les
services pour qu'elles soient logiques et durables ? C'est le défi que nous allons relever dans le prochain chapitre en
explorant les principes du **Domain-Driven Design (DDD)**.