# Module 1 : Conclusion

Félicitations pour avoir terminé ce premier module ! Vous avez parcouru un chemin conceptuel dense mais essentiel. Ce
que vous avez appris ici constitue le fondement sur lequel repose toute architecture microservices réussie.

### Ce que vous avez accompli

Reprenons notre analogie du début : vous êtes passé de la gestion d'un grand restaurant unique à la conception d'une
aire de restauration complète.

* Vous avez compris pourquoi le modèle du "grand restaurant" (**monolithe**) atteint ses limites en termes de
  flexibilité et de croissance.
* Vous avez découvert le modèle de "l'aire de restauration" (**microservices**), où chaque stand est autonome,
  spécialisé et résilient.
* Plus important encore, vous avez appris la méthode pour dessiner les plans de cette aire de restauration. Grâce au *
  *Domain-Driven Design**, vous savez maintenant comment définir les frontières entre les stands (`Bounded Contexts`) et
  comment organiser chaque cuisine interne (`Aggregates`).
* Vous êtes également conscient des pièges de construction, comme utiliser de la super-glue entre les murs (**monolithe
  distribué**) ou partager la même plomberie partout (**base de données partagée**).
* Enfin, vous avez coulé les premières fondations en **créant la structure de votre projet** et en démarrant vos
  premiers services.

Vous avez posé les bases intellectuelles et techniques nécessaires pour construire quelque chose de robuste et de
scalable.

### Auto-évaluation

Prenez un moment pour réfléchir à ce que vous avez appris. Essayez de répondre à ces questions pour vous-même. Les
réponses seront fournies à la fin du support de cours.

**Questions à choix multiples**

1. Quel est le principal inconvénient d'une architecture monolithique à grande échelle ?
    * a) La performance initiale est mauvaise.
    * b) La scalabilité est difficile et les déploiements sont risqués.
    * c) Il est impossible d'utiliser une base de données relationnelle.
    * d) La sécurité est intrinsèquement faible.

2. Lequel de ces principes n'est PAS une caractéristique clé des microservices ?
    * a) Déploiement autonome.
    * b) Base de code partagée entre tous les services.
    * c) Organisation autour des capacités métier.
    * d) Propriété des données ("Database per service").

3. Dans le Domain-Driven Design (DDD), quel concept est le plus souvent utilisé pour définir la frontière d'un
   microservice ?
    * a) L'Agrégat (Aggregate).
    * b) L'Entité (Entity).
    * c) Le Contexte Délimité (Bounded Context).
    * d) L'Objet Valeur (Value Object).

4. Qu'est-ce que l'anti-pattern du "Monolithe Distribué" ?
    * a) Un seul service qui est devenu trop gros.
    * b) Des services si petits qu'ils sont difficiles à gérer.
    * c) Des services fortement couplés par des appels synchrones, qui doivent être déployés ensemble.
    * d) Le partage d'une base de données unique entre plusieurs services.

5. Pourquoi le partage d'une base de données entre plusieurs microservices est-il considéré comme un anti-pattern ?
    * a) Parce que cela augmente les coûts de licence de la base de données.
    * b) Parce que cela rend les requêtes SQL plus complexes.
    * c) Parce que cela empêche l'utilisation de transactions.
    * d) Parce que cela brise l'autonomie des services et crée un couplage fort au niveau du schéma.

**Questions ouvertes**

6. Expliquez avec vos propres mots la différence entre une Entité et un Objet Valeur (Value Object) en DDD. Donnez un
   exemple pour chacun.
7. Vous devez concevoir un système de gestion pour une bibliothèque. Quelles seraient vos premières questions aux
   experts métier pour essayer d'identifier les Bounded Contexts ?
8. Un collègue vous propose de créer un microservice `LoggingService` que tous les autres services appelleraient de
   manière synchrone à chaque fois qu'ils ont besoin d'écrire un log. Quel(s) problème(s) identifiez-vous dans cette
   approche ?

### Pour aller plus loin

Ce module n'était que la première étape. Si vous souhaitez approfondir ces concepts fondamentaux, voici quelques
pistes :

* **Lecture :** Le livre de référence est "Domain-Driven Design: Tackling Complexity in the Heart of Software" par Eric
  Evans. Pour une approche plus pragmatique, "Building Microservices" par Sam Newman est un incontournable.
* **Réflexion :** Prenez une application que vous connaissez bien (un de vos projets passés ou une application que vous
  utilisez tous les jours) et essayez de la décomposer en Bounded Contexts sur papier. C'est un excellent exercice
  mental.
* **Pratique :** Avant de passer au module suivant, essayez d'ajouter un quatrième service à votre solution, par exemple
  un `NotificationService` sur le port `5004`, et vérifiez qu'il fonctionne avec les autres.

### Suggestions de projets pour pratiquer

Mettre en pratique ces concepts est le meilleur moyen de les assimiler. Voici quelques idées de projets que vous
pourriez réaliser en vous basant uniquement sur ce que nous avons vu.

* **Niveau Débutant :**
    * **Projet :** Une application de "To-Do List" découpée en services.
    * **Piste technique :** Créez un `UserService` (pour gérer qui possède la liste) et un `TaskService` (pour gérer les
      tâches CRUD). Faites en sorte que le `TaskService` stocke un `UserId` pour savoir à qui appartient une tâche. La
      communication entre les deux n'est pas encore nécessaire. Contentez-vous d'initialiser les deux services.

* **Niveau Intermédiaire :**
    * **Projet :** Un système de gestion de blog simple (comme dans nos exercices).
    * **Piste technique :** Créez les trois services identifiés (`UserService`, `PostService`, `CommentService`). Pour
      l'instant, ne vous souciez pas de la communication. L'objectif est de bien définir les responsabilités et les
      modèles de données de chaque service dans son propre projet.

* **Niveau Avancé :**
    * **Projet :** Concevoir (sur papier) l'architecture microservices d'un système plus complexe comme un clone de
      Twitter ou un site de réservation d'hôtels.
    * **Piste technique :** Utilisez des diagrammes PlantUML ou un autre outil pour modéliser les Bounded Contexts, les
      principaux Agrégats dans chaque contexte, et les flux de communication potentiels entre eux (sans les
      implémenter).

Dans le prochain module, nous allons donner vie à notre `CatalogService` en lui ajoutant une véritable API, de la
documentation et des règles de validation. Préparez-vous à écrire du code plus concret 