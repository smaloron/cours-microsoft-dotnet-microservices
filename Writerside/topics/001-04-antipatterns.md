# Anti-patterns à Éviter

Vous avez maintenant une bonne compréhension des monolithes, des microservices et de la manière de les découper avec le
DDD. Vous êtes prêt à vous lancer ! Mais attention, le chemin est parsemé d'embûches. Connaître les erreurs communes est
tout aussi important que de connaître les bonnes pratiques. Ce sont les **anti-patterns**.

### L'analogie du chantier de construction

Imaginez que vous construisiez une maison avec des briques LEGO. L'idée est de pouvoir facilement changer un mur ou
ajouter une pièce (la flexibilité des microservices).

* **Anti-pattern 1 :** Vous construisez plusieurs murs séparés, mais vous utilisez de la super-glue entre toutes les
  briques de murs différents. Résultat ? Pour bouger un mur, vous devez tout casser. C'est le **Monolithe Distribué**.
* **Anti-pattern 2 :** Vous construisez un mur pour la cuisine et un pour la salle de bain, mais vous faites passer
  toute la plomberie et l'électricité à travers un seul et même conduit partagé qui traverse les deux. C'est la **Base
  de Données Partagée**.
* **Anti-pattern 3 :** Vous décidez de construire votre maison avec des milliers de briques LEGO minuscules, chacune
  peinte par un artisan différent. La coordination devient un cauchemar et la maison est fragile. C'est la **Granularité
  Excessive**.

Explorons ces pièges plus en détail.

### 1. Le Monolithe Distribué : Le pire des deux mondes

C'est l'anti-pattern le plus courant et le plus dangereux. Vous pensez avoir des microservices, mais en réalité, vous
avez un monolithe dont les composants communiquent via des appels réseau lents et peu fiables.

**Comment le reconnaître ?**

* **Couplage excessif par appels synchrones :** Pour accomplir une simple action utilisateur, le `ServiceA` doit appeler
  le `ServiceB`, qui doit appeler le `ServiceC`, qui doit appeler le `ServiceD`. Toute la chaîne doit être disponible et
  fonctionner pour que la requête réussisse.
* **Déploiements "Big Bang" :** Vous ne pouvez pas déployer une nouvelle version du `ServiceA` sans déployer en même
  temps les `ServiceB` et `ServiceC` car ils ont des dépendances directes. Vous avez perdu le bénéfice du déploiement
  indépendant.
* **Modèles de données partagés :** Les services partagent des bibliothèques de modèles de données complexes. Une
  modification du modèle `Product` dans une bibliothèque partagée force la recompilation et le redéploiement de tous les
  services qui l'utilisent.

**Comment l'éviter ?**

* **Favorisez la communication asynchrone :** Utilisez des événements et des bus de messages (nous verrons cela en
  détail plus tard). Le `OrderService` publie un événement `OrderCreated`, et les autres services (Paiement,
  Notification) y réagissent quand ils le peuvent.
* **Chaque service doit être autonome :** Un service doit pouvoir accomplir sa fonction principale même si d'autres
  services sont temporairement indisponibles (en utilisant des caches, des données répliquées, etc.).
* **Évitez de partager des modèles de données complexes :** Chaque service doit définir sa propre représentation des
  données dont il a besoin.

```plantuml
@startuml
skinparam monochrome true
title "Anti-pattern : Le Monolithe Distribué"

package "Requête utilisateur" {
  [Service A] -[#red,bold]-> [Service B]
  [Service B] -[#red,bold]-> [Service C]
  [Service C] -[#red,bold]-> [Service D]
}

note right of [Service D]
  Si D tombe en panne,
  toute la chaîne échoue.
  Dépendances en cascade.
end note
@enduml
```

### 2. Base de Données Partagée : Le briseur d'autonomie

C'est une erreur tentante, surtout lorsqu'on migre depuis un monolithe. "Gardons la base de données unique, ce sera plus
simple pour les requêtes !" C'est un piège qui détruit le principal avantage des microservices : l'autonomie.

**Pourquoi est-ce un problème ?**

* **Couplage au niveau du schéma :** Si le `CatalogService` veut renommer une colonne dans la table `Products`, il
  risque de casser le `OrderService` qui lit peut-être cette même table. Les équipes ne sont plus autonomes.
* **Verrouillage technologique :** Tous les services sont contraints d'utiliser une technologie de base de données
  compatible. Vous ne pouvez pas utiliser une base de données NoSQL optimisée pour le catalogue si le service des
  commandes requiert une base de données relationnelle.
* **Scalabilité impossible :** Vous ne pouvez pas mettre à l'échelle la base de données d'un seul service.

**Comment l'éviter ?**

* **Principe "une base de données par service" :** C'est une règle d'or. Chaque microservice est le seul et unique
  propriétaire de ses données.
* **Communication par API :** Si le `OrderService` a besoin d'informations sur un produit, il doit **demander** ces
  informations au `CatalogService` via son API. Il ne doit **jamais** accéder directement à sa base de données.

```plantuml
@startuml
skinparam monochrome true
title "Anti-pattern : Base de Données Partagée"

rectangle "Service Catalogue" as S1
rectangle "Service Commandes" as S2
rectangle "Service Inventaire" as S3

database "Base de Données unique" as DB {
  [Table Produits]
  [Table Commandes]
  [Table Stock]
}

S1 -[#red,bold]-> DB
S2 -[#red,bold]-> DB
S3 -[#red,bold]-> DB

note as N1
  Si S1 modifie la table Produits,
  S2 et S3 peuvent être cassés.
  L'autonomie est perdue.
end note
S1 .. N1
@enduml
```

### 3. Granularité Excessive : Les "Nanoservices"

Dans l'enthousiasme, on peut être tenté de créer des services extrêmement petits. Un service pour `AddUser`, un pour
`GetUser`, un pour `UpdateUserPassword`, etc. C'est ce qu'on appelle parfois les "nanoservices".

**Pourquoi est-ce un problème ?**

* **Explosion de la complexité :** La gestion, le déploiement et la surveillance de centaines de services minuscules
  deviennent un cauchemar opérationnel.
* **Augmentation du trafic réseau :** La moindre action métier nécessite une multitude d'appels réseau entre les
  services, augmentant la latence et les points de défaillance.
* **Perte de cohésion métier :** Souvent, ces "nanoservices" ne représentent pas une capacité métier cohérente. La
  logique est éparpillée et difficile à suivre.

**Comment l'éviter ?**

* **Pensez en termes de Bounded Context (DDD) :** Un service doit encapsuler un domaine métier, pas une seule fonction
  ou une seule table de base de données. Le `UserService` est un bon candidat car il regroupe toutes les opérations
  liées à l'utilisateur.
* **Commencez plus gros :** En cas de doute, il est souvent plus facile de scinder un service trop gros en deux plus
  tard, que de fusionner dix services trop petits.

### Exercice 4 : Identifier les anti-patterns

Vous analysez une nouvelle architecture microservices pour un site de streaming vidéo. Voici ce que vous observez :

1. Il y a un service `VideoIngestionService` qui encode les vidéos, un `MetadataService` qui gère les titres et
   descriptions, et un `StreamingService` qui diffuse la vidéo. Pour qu'un utilisateur puisse regarder une vidéo, le
   `StreamingService` doit appeler le `MetadataService` pour obtenir le titre, puis appeler le `VideoIngestionService`
   pour vérifier le format d'encodage avant de commencer la diffusion.
2. Tous les services (`VideoIngestionService`, `MetadataService`, `StreamingService`, ainsi que le `UserService`) se
   connectent à une seule et même base de données PostgreSQL qui contient les tables `users`, `videos`,
   `encoding_formats`, `streams`.
3. Il existe un service distinct pour chaque action de l'API : `CreateUser`, `GetUser`, `UpdateUser`, `DeleteUser`.

**Votre tâche :**
Identifiez les 3 anti-patterns décrits dans ce chapitre et expliquez pourquoi chaque observation correspond à un
anti-pattern.

#### Correction exercice 4 {collapsible="true"}

**1. Le Monolithe Distribué**

* **Observation :** "Pour qu'un utilisateur puisse regarder une vidéo, le `StreamingService` doit appeler le
  `MetadataService` pour obtenir le titre, puis appeler le `VideoIngestionService` pour vérifier le format d'encodage
  avant de commencer la diffusion."
* **Explication :** Il s'agit d'une chaîne d'appels synchrones. Si le `MetadataService` est en panne, personne ne peut
  regarder de vidéo, même si le `StreamingService` lui-même est parfaitement fonctionnel. Le système est fragile et
  fortement couplé. Une meilleure approche serait que le `StreamingService` possède une copie des métadonnées
  essentielles dont il a besoin (cohérence éventuelle via des événements).

**2. La Base de Données Partagée**

* **Observation :** "Tous les services (...) se connectent à une seule et même base de données PostgreSQL..."
* **Explication :** C'est l'exemple parfait de cet anti-pattern. Si l'équipe du `UserService` décide de modifier la
  table `users`, elle pourrait casser le `StreamingService` qui a peut-être besoin de lire des informations de cette
  table. L'autonomie des équipes et des services est complètement anéantie.

**3. La Granularité Excessive**

* **Observation :** "Il existe un service distinct pour chaque action de l'API : `CreateUser`, `GetUser`, `UpdateUser`,
  `DeleteUser`."
* **Explication :** Ces quatre services sont trop petits. Ils sont tous liés à la même capacité métier : la gestion des
  utilisateurs. Ils devraient être regroupés en un seul `UserService`. Avoir quatre services distincts multiplie
  inutilement la complexité opérationnelle (4 déploiements, 4 surveillances, etc.) pour aucun gain métier.

### Conclusion de ce module

Félicitations ! Vous avez traversé les concepts fondamentaux qui sous-tendent les architectures modernes.

* Vous avez compris les **limites du monolithe** et pourquoi nous cherchons d'autres solutions.
* Vous avez découvert la **promesse des microservices** : agilité, scalabilité et résilience.
* Vous avez appris à utiliser le **Domain-Driven Design** comme un guide pour découper intelligemment votre application
  en services métier cohérents.
* Enfin, vous êtes maintenant armé pour **reconnaître et éviter les pièges** les plus courants qui peuvent faire
  dérailler un projet microservices.

Vous avez posé des fondations solides. Dans le prochain module, nous allons passer de la théorie à la pratique. Nous
allons commencer à construire nos premiers services avec ASP.NET Core, leur donner des APIs, et nous assurer qu'ils sont
bien documentés et valident correctement les données qu'ils reçoivent. Préparez votre IDE 