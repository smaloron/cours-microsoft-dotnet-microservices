# Le Contexte : Monolithes et Leurs Limites

Avant de pouvoir apprécier la destination, il est crucial de comprendre le point de départ. La plupart des grandes
applications que nous connaissons aujourd'hui n'ont pas commencé comme un ensemble complexe de services. Elles ont
souvent débuté sous une forme beaucoup plus simple : le monolithe. Explorons ensemble ce qu'est un monolithe, ses
forces, et les raisons qui nous poussent à chercher d'autres solutions.

### L'analogie du couteau suisse

Imaginez une application comme un couteau suisse. Au début, c'est un outil incroyablement pratique. Il contient une
lame, un tournevis, un ouvre-boîte... tout ce dont vous avez besoin dans un seul et même objet compact. C'est facile à
transporter et à utiliser. C'est votre **monolithe** : une seule application, un seul projet, une seule base de code qui
contient toutes les fonctionnalités.

Maintenant, imaginez que vous deveniez un ébéniste professionnel. Le petit tournevis du couteau suisse ne suffit plus.
La lame est trop petite pour couper du bois efficacement. Vous avez besoin d'outils spécialisés : une scie puissante, un
jeu de tournevis de précision, un rabot électrique. Tenter d'ajouter tous ces outils spécialisés à votre couteau suisse
le rendrait énorme, lourd et inutilisable.

C'est exactement le défi que rencontrent les applications monolithiques lorsqu'elles grandissent.

### Qu'est-ce qu'une application monolithique ?

Une application monolithique est construite comme une **unité unique, indivisible et autonome**. Toutes les
fonctionnalités, de la gestion des utilisateurs à la facturation, en passant par le catalogue de produits, sont
développées, déployées et mises à l'échelle ensemble.

Voici ses caractéristiques principales :

* **Base de code unique :** Tout le code source est généralement contenu dans un seul et même projet.
* **Déploiement unitaire :** L'ensemble de l'application est déployé en une seule fois. Une modification mineure dans le
  module de facturation nécessite de redéployer toute l'application.
* **Base de données unique :** La plupart du temps, toutes les fonctionnalités partagent le même schéma de base de
  données.
* **Couplage fort :** Les différents modules (utilisateurs, produits, commandes) sont souvent étroitement liés. Un
  changement dans le modèle `User` peut avoir des répercussions dans le module `Orders`.

```plantuml
@startuml
skinparam monochrome true
skinparam packageStyle rectangle
title "Architecture d'une Application Monolithique"

' On définit d'abord le bloc principal
rectangle "Application E-Commerce (Monolithe)" as Monolith {
  
  component "Interface Utilisateur (Web)" as UI
  
  package "Modules" {
    component "Gestion des Produits" as Products
    component "Gestion des Commandes" as Orders
    component "Gestion des Paiements" as Payments
    component "Gestion des Utilisateurs" as Users
  }
  
  ' Liaisons internes
  UI --> Products
  UI --> Orders
  UI --> Users
  Orders ..> Products
  Orders ..> Payments
}

' On définit la base de données après
database "Base de Données unique" as DB

' ASTUCE : Utiliser -down-> pour centrer la flèche sous le rectangle Monolith
Monolith -u----> DB

@enduml
```

### Avantages vs. Inconvénients : Le double tranchant

Les monolithes ne sont pas intrinsèquement mauvais. En fait, ils sont souvent le meilleur point de départ ! Mais il est
crucial de comprendre leurs compromis.

<tabs>
<tab title="Les Avantages (Pourquoi commencer avec un monolithe ?)">

* **Simplicité de développement :** Au début, tout est au même endroit. Naviguer dans le code, refactoriser et
  comprendre le flux global est simple. Un seul projet à ouvrir dans votre IDE !
* **Facilité de déploiement :** Vous construisez un seul artefact (une DLL, un WAR, un exécutable) et le déployez sur un
  serveur. Le processus est direct.
* **Performance :** Les appels entre les différents modules sont des appels de fonction en mémoire, ce qui est
  extrêmement rapide. Il n'y a pas de latence réseau à gérer.
* **Gestion des transactions :** Il est très simple de gérer des transactions ACID qui couvrent plusieurs opérations (
  par exemple, créer une commande et décrémenter le stock) car tout se passe dans la même base de données.

</tab>
<tab title="Les Inconvénients (Quand la douleur apparaît-elle ?)">

* **Complexité croissante :** Avec le temps, la base de code devient un "Big Ball of Mud" (une grosse boule de boue).
  Les dépendances deviennent confuses, et la peur de modifier le code s'installe.
* **Scalabilité difficile :** Imaginez que seule votre gestion de produits subisse une charge énorme. Avec un monolithe,
  vous ne pouvez pas mettre à l'échelle uniquement ce module. Vous devez déployer de nouvelles instances de
  l'application entière, ce qui est coûteux et inefficace.
* **Verrouillage technologique :** Vous êtes coincé avec la pile technologique choisie au début du projet. Mettre à jour
  une version majeure d'un framework ou adopter un nouveau langage devient une tâche herculéenne.
* **Déploiements risqués et lents :** Le moindre changement, même une correction de bug mineure, exige un redéploiement
  complet de l'application. Le risque de régression est élevé, et le cycle de déploiement s'allonge.
* **Intégration des nouveaux développeurs :** L'intégration d'un nouveau membre dans l'équipe est lente, car il doit
  comprendre une base de code massive et complexe avant de pouvoir être productif.

</tab>
</tabs>

<tip>
**Quand le monolithe est-il le bon choix ?**

Ne jetez pas le monolithe trop vite ! C'est souvent l'approche idéale pour :

* Les **produits minimum viables (MVP)** et les startups : la vitesse de développement initiale est cruciale.
* Les **petites applications** avec un domaine métier simple et bien défini.
* Les **équipes de petite taille** où la communication est fluide.
  La stratégie "Monolith-First" (commencer par un monolithe bien structuré) est très populaire.

</tip>

### Exercice 1 : Concevoir un blog en mode monolithe

Imaginez que vous devez créer une application de blog simple. Les fonctionnalités requises sont :

1. Gestion des articles (création, lecture, mise à jour, suppression).
2. Gestion des commentaires sur les articles.
3. Gestion des utilisateurs (inscription, connexion).

**Votre tâche :**
Sur papier ou dans un éditeur de texte, décrivez comment vous structureriez cette application en tant que monolithe.
Pensez aux principaux composants et à la manière dont ils interagissent.

#### Correction exercice 1 {collapsible="true"}

Dans une approche monolithique, tous ces composants feraient partie du même projet ASP.NET Core.

**1. Structure du projet**

La structure des dossiers pourrait ressembler à ceci, en séparant les responsabilités par fonctionnalité :

```
/MonolithicBlog.csproj
|
|-- /Controllers
|   |-- PostsController.cs
|   |-- CommentsController.cs
|   |-- UsersController.cs
|
|-- /Models (ou /Entities)
|   |-- Post.cs
|   |-- Comment.cs
|   |-- User.cs
|
|-- /Data
|   |-- BlogDbContext.cs
|
|-- /Services
|   |-- PostService.cs
|   |-- UserService.cs
|
|-- /Views (si c'est une application MVC)
|-- appsettings.json
|-- Program.cs
```

**2. Modèles de données**

Les modèles seraient fortement liés par des clés étrangères, au sein de la même base de données.

```c#
// Fichier : Models/User.cs
public class User
{
    public int Id { get; set; }
    public string Username { get; set; }
    // Une collection de tous les articles écrits par cet utilisateur
    public ICollection<Post> Posts { get; set; }
}

// Fichier : Models/Post.cs
public class Post
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string Content { get; set; }

    // Lien direct vers l'utilisateur (clé étrangère)
    public int UserId { get; set; }
    public User Author { get; set; }

    // Une collection de tous les commentaires de cet article
    public ICollection<Comment> Comments { get; set; }
}

// Fichier : Models/Comment.cs
public class Comment
{
    public int Id { get; set; }
    public string Text { get; set; }
    
    // Lien direct vers l'article (clé étrangère)
    public int PostId { get; set; }
    public Post RelatedPost { get; set; }
}
```

**3. Diagramme de la solution**

Le diagramme illustre bien comment tous les composants coexistent et partagent une base de données unique.

```plantuml
@startuml
skinparam monochrome true
skinparam packageStyle rectangle
title "Structure du Monolithe 'Blog'"

rectangle "Projet Blog.Web" {
  folder "Controllers" {
    [PostsController]
    [CommentsController]
    [UsersController]
  }
  folder "Models" {
    [Post]
    [Comment]
    [User]
  }
  folder "Data" {
    [BlogDbContext]
  }
  
  [PostsController] --> [BlogDbContext]
  [CommentsController] --> [BlogDbContext]
  [UsersController] --> [BlogDbContext]
  
  [BlogDbContext] o-- [Post]
  [BlogDbContext] o-- [Comment]
  [BlogDbContext] o-- [User]
}

database "BlogDB"

[BlogDbContext] -- BlogDB
@enduml
```

Cette structure est simple et efficace pour démarrer. Cependant, on voit déjà le couplage : le modèle `Post` connaît
directement le modèle `User`, et tout changement sur `User` pourrait impacter `Post`.

### Conclusion de ce chapitre

Vous comprenez maintenant parfaitement ce qu'est un monolithe, avec ses avantages initiaux et ses défis à long terme.
C'est un point de départ solide, mais lorsque la complexité et les besoins de scalabilité augmentent, les fissures
commencent à apparaître.

Maintenant que nous avons planté le décor et compris la douleur que peut engendrer un monolithe à grande échelle, nous
sommes prêts à explorer la solution que propose l'architecture microservices dans le prochain chapitre.