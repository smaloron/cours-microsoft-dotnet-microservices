# Module 8 : Conclusion

Un immense bravo ! Vous avez atteint le sommet de notre parcours technique. Vous avez transformé une collection de
projets disparates en une application unifiée, portable et facile à lancer. La complexité de la gestion de votre
environnement de développement local a été domptée.

### Ce que vous avez accompli

En reprenant notre analogie du repas gastronomique, vous n'êtes plus seulement un chef qui sait cuisiner, vous êtes
devenu un expert en logistique et en livraison.

* Vous savez comment emballer chaque plat dans des **boîtes de conservation parfaites** (`Dockerfile`), en vous assurant
  qu'ils sont légers et contiennent tout ce dont ils ont besoin.
* Vous avez conçu le **panier-repas ultime** (`docker-compose.yml`) qui organise toutes ces boîtes, ainsi que les
  boissons et les couverts (`RabbitMQ`, `Jaeger`...), en un seul ensemble cohérent.
* D'une seule action (`docker-compose up`), vous pouvez maintenant déployer votre repas complet sur n'importe quelle
  table (n'importe quelle machine de développeur) avec la garantie qu'il aura exactement le même goût.
* Vous avez également dessiné les plans de la **chaîne de montage automatisée** (`pipeline CI/CD`) qui permettra de
  construire, tester et emballer vos plats sans intervention manuelle, prêts à être livrés à grande échelle.

Vous avez acquis les compétences pratiques pour gérer la complexité d'un environnement de développement microservices. "
Ça marche sur ma machine" a maintenant une réelle signification, car votre "machine" est définie dans le code (IaC -
Infrastructure as Code) et peut être reproduite n'importe où.

### Auto-évaluation

Prenez un dernier instant pour valider votre compréhension des concepts de conteneurisation et d'orchestration locale.

**Questions à choix multiples**

1. Qu'est-ce qu'une **image Docker** ?
    * a) Un processus léger et isolé en cours d'exécution.
    * b) Un fichier de configuration au format YAML.
    * c) Un modèle en lecture seule, un "plan de construction", qui contient tout ce dont une application a besoin pour
      s'exécuter.
    * d) Un réseau virtuel pour les conteneurs.

2. Quel est le principal avantage d'un "multi-stage build" dans un `Dockerfile` pour une application .NET ?
    * a) Il permet de compiler le code plus rapidement.
    * b) Il produit une image finale beaucoup plus petite et plus sécurisée en séparant l'environnement de build (SDK)
      de l'environnement d'exécution (runtime).
    * c) Il permet d'inclure plusieurs applications dans la même image.
    * d) C'est la seule façon de copier des fichiers dans une image.

3. Dans un environnement Docker Compose, comment un conteneur `order-service` doit-il adresser un conteneur
   `catalog-service` sur le réseau ?
    * a) `http://localhost:5001`
    * b) En utilisant l'adresse IP privée du conteneur `catalog-service`.
    * c) `http://catalog-service:8080` (en utilisant le nom du service et le port interne du conteneur).
    * d) `http://docker.internal/catalog-service`

4. À quoi sert la commande `docker-compose up` ?
    * a) Elle arrête et supprime tous les conteneurs de l'application.
    * b) Elle affiche uniquement les logs des conteneurs.
    * c) Elle lit le fichier `docker-compose.yml`, construit les images si nécessaire, et crée puis démarre tous les
      services définis.
    * d) Elle pousse les images vers un registre de conteneurs.

5. Pourquoi Docker Compose n'est-il généralement pas recommandé pour des déploiements en production à grande échelle ?
    * a) Parce qu'il n'est pas open-source.
    * b) Parce qu'il ne sait pas construire des images Docker.
    * c) Parce qu'il lui manque des fonctionnalités avancées comme la haute disponibilité, l'auto-réparation et les
      stratégies de déploiement sans interruption.
    * d) Parce qu'il ne peut pas gérer plus de trois services.

**Questions ouvertes**

6. Vous devez vous assurer que les données de votre base de données PostgreSQL, qui tourne dans un conteneur, ne sont
   pas perdues lorsque vous exécutez `docker-compose down`. Quelle directive devez-vous utiliser dans votre fichier
   `docker-compose.yml` pour le service PostgreSQL ?
7. Décrivez brièvement le rôle d'un **registre de conteneurs** (comme Docker Hub ou Azure Container Registry) dans un
   pipeline de CI/CD.
8. Vous avez modifié le code source du `CatalogService` mais pas son `Dockerfile`. Vous lancez `docker-compose up`.
   Docker Compose va-t-il reconstruire l'image du `catalog-service` ? Que devriez-vous faire pour être sûr que la
   nouvelle image est construite ?

### Pour aller plus loin

Le monde du déploiement cloud-native est vaste.

* **Kubernetes (K8s) :** C'est l'étape suivante logique. Apprenez les concepts de base de Kubernetes : Pods,
  Deployments, Services, Ingress, ConfigMaps, Secrets. Des outils comme **Minikube** ou **Kind** vous permettent de
  faire tourner un cluster Kubernetes localement pour expérimenter.
* **Helm :** C'est le "gestionnaire de paquets" pour Kubernetes. Il vous permet de définir, versionner et partager des
  applications Kubernetes complexes sous forme de "charts" réutilisables.
* **Infrastructure as Code (IaC) :** Des outils comme **Terraform** ou **Bicep** (pour Azure) vous permettent de définir
  votre infrastructure cloud (réseaux, bases de données, clusters Kubernetes) dans des fichiers de code, rendant votre
  infrastructure aussi versionnable et reproductible que votre application.

### Suggestions de projets pour pratiquer

* **Niveau Débutant :**
    * **Projet :** Ajouter un nouveau service (ex: `NotificationService`) à votre écosystème Docker Compose.
    * **Piste technique :** Créez le projet, son `Dockerfile`, puis ajoutez une nouvelle entrée de service dans le
      `docker-compose.yml`. Assurez-vous qu'il se connecte bien au réseau commun et à RabbitMQ.

* **Niveau Intermédiaire :**
    * **Projet :** Mettre en place un pipeline CI simple avec GitHub Actions.
    * **Piste technique :** Créez un workflow GitHub Actions (`.github/workflows/ci.yml`) pour votre `CatalogService`.
      Ce workflow doit se déclencher à chaque `push`. Il doit contenir des étapes pour checkout le code, configurer
      .NET, lancer `dotnet build` et `dotnet test`.

* **Niveau Avancé :**
    * **Projet :** Déployer votre application sur un service cloud "simple".
    * **Piste technique :** Créez un compte sur Azure, AWS ou Google Cloud. Suivez un tutoriel pour déployer un seul de
      vos services conteneurisés (ex: `CatalogService`) sur une offre comme **Azure Container Apps** ou **AWS App Runner
      **. Ces services gèrent une grande partie de la complexité de l'orchestration pour vous et sont un excellent
      premier pas vers le cloud.

Vous êtes arrivé au bout de la partie théorique de cette formation. Vous avez parcouru tout le cycle de vie des
microservices, de la conception à l'observabilité, en passant par la sécurité et le déploiement local. Vous avez tous
les outils en main pour aborder le TP final : la construction d'une mini-application d'e-commerce complète.