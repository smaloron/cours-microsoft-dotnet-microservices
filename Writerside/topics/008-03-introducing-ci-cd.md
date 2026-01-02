# Introduction au CI/CD pour les Microservices

Nous avons atteint un jalon incroyable : avec une seule commande, `docker-compose up`, nous pouvons lancer l'intégralité
de notre écosystème sur n'importe quelle machine de développeur. C'est fantastique pour le développement et les tests
locaux. Mais comment passons-nous de "ça marche sur ma machine" à "c'est en production et ça marche pour nos clients" ?

Le processus manuel (construire les images, les pousser vers un registre, se connecter au serveur de production et les
lancer) est lent, source d'erreurs et irréalisable à l'échelle. Nous avons besoin d'automatisation. C'est le domaine de
l'**Intégration Continue** et du **Déploiement Continu (CI/CD)**.

### L'analogie de la chaîne de montage de voitures

Pensez à la construction d'une voiture.

* **Sans CI/CD :** C'est un travail artisanal. Chaque ingénieur construit sa pièce (le moteur, la carrosserie), puis on
  essaie de tout assembler à la main à la fin. On se rend compte que le moteur ne rentre pas dans le châssis. C'est le
  chaos.
* **Avec CI/CD :** C'est une **chaîne de montage automatisée**.
    1. **Intégration Continue (CI) : La Qualité à Chaque Étape**
        * Un ingénieur modifie le plan du moteur (`git push`).
        * **Automatiquement**, un robot prend le plan, assemble un moteur (`build`).
        * Il le met sur un banc d'essai et le fait tourner pour vérifier qu'il fonctionne (`test`).
        * Si le test réussit, le moteur est approuvé et stocké dans l'entrepôt des pièces validées (une **image Docker**
          est poussée vers un **registre de conteneurs**).
        * Si le test échoue, la chaîne s'arrête et l'ingénieur est notifié immédiatement.
          L'**Intégration Continue** est la pratique d'automatiser la vérification de chaque changement de code pour s'
          assurer qu'il s'intègre bien au reste du projet. Son but est de détecter les problèmes le plus tôt possible.

    2. **Déploiement Continu (CD) : La Livraison Automatisée**
        * Une fois que nous avons un ensemble de pièces validées (moteur, châssis, roues), un autre processus automatisé
          prend le relais.
        * Il assemble une voiture complète sur un environnement de test ("staging") qui est une réplique exacte de la
          route.
        * Il effectue des tests de bout en bout (la voiture roule-t-elle ?).
        * Si tout est parfait, la voiture est **automatiquement livrée** à la concession (déployée en **production**).

Le **Déploiement Continu** est la pratique d'automatiser la publication de votre logiciel vers les environnements de
production.

### Les Étapes d'un Pipeline CI/CD Simplifié pour un Microservice

Un "pipeline" est la séquence d'étapes automatisées qui s'exécute sur un serveur de CI/CD (comme **GitHub Actions**,
Azure DevOps, GitLab CI, Jenkins). Pour un de nos microservices (ex: `CatalogService`), le pipeline ressemblerait à
ceci :

1. **Source :** Le développeur pousse son code sur une branche Git (`git push`).
2. **Build :** Le serveur de CI/CD récupère le code et exécute `dotnet build` pour compiler le projet.
3. **Test :** Il exécute les tests unitaires et d'intégration (`dotnet test`). Si un test échoue, le pipeline s'arrête
   ici.
4. **Package :** Si les tests passent, il construit l'image Docker (`docker build`) en utilisant le `Dockerfile` du
   projet.
5. **Push :** Il pousse l'image Docker fraîchement construite vers un **registre de conteneurs** (comme Docker Hub,
   Azure Container Registry, AWS ECR). C'est l'entrepôt de nos "pièces validées".
6. **Deploy :** Il se connecte au serveur de destination (staging ou production) et lui ordonne de tirer (`pull`) la
   nouvelle version de l'image et de lancer un nouveau conteneur, en remplaçant l'ancien.

```plantuml
@startuml
skinparam monochrome true

actor Developer
database "Git Repository" as Git

box "CI/CD Server (ex: GitHub Actions)"
    participant "1. Trigger\n(on push)" as T
    participant "2. Build" as B
    participant "3. Test" as Test
    participant "4. Package\n(Docker Build)" as P
    participant "5. Push to\nRegistry" as Push
    participant "6. Deploy" as D
end box

database "Container Registry" as Registry

' Utilisation de participant (node/cloud ne marchent pas ici)
participant "Production Server" as Prod

Developer -> Git : git push
Git -> T
T -> B
B -> Test
Test -> P
P -> Push
Push -> Registry
Push -> D
D -> Prod : docker pull & run
@enduml
```

![ci-cd.svg](ci-cd.svg)


### Problématiques de Déploiement Avancées (Au-delà de Docker Compose)

Docker Compose est fantastique pour les environnements locaux, mais il n'est généralement **pas utilisé pour la
production** à grande échelle. Pourquoi ? Car il lui manque des fonctionnalités cruciales pour gérer un environnement de
production :

* **Haute disponibilité :** Que se passe-t-il si le serveur où tourne Docker Compose tombe en panne ? Toute votre
  application est hors service.
* **Scalabilité :** Comment lancer 10 instances du `CatalogService` et répartir la charge entre elles ? C'est possible,
  mais manuel et limité.
* **Auto-réparation ("Self-healing") :** Si un conteneur plante, qui le redémarre automatiquement ?
* **Déploiements sans interruption ("Zero-downtime deployments") :** Comment déployer une nouvelle version sans qu'il n'
  y ait une seule seconde d'interruption de service pour les utilisateurs ?

C'est là qu'interviennent les **Orchestrateurs de Conteneurs** comme **Kubernetes** (le standard de l'industrie) ou des
services managés plus simples comme **Azure Container Apps**, **AWS ECS/Fargate**, ou **Google Cloud Run**.

Ces plateformes sont conçues pour résoudre ces problèmes. Vous leur dites : "Je veux que 3 instances de l'image
`catalog-service:v1.2` tournent en permanence, avec 1 CPU et 512Mo de RAM chacune, et qu'elles soient accessibles via
cette adresse publique." L'orchestrateur s'occupe de tout le reste : trouver des serveurs où les lancer, répartir la
charge, surveiller leur santé (avec nos Health Checks !) et les redémarrer s'ils plantent.

### Exercice 27 : Conception d'un pipeline simple

Vous venez de modifier le code du `CatalogService` pour ajouter un nouveau champ à un DTO. Vous poussez votre code sur
Git.

**Votre tâche :**
Décrivez, dans l'ordre, les 5 étapes principales que votre pipeline de CI/CD devrait effectuer automatiquement après
votre `git push`, avant que votre modification ne soit prête à être déployée.

#### Correction exercice 27 {collapsible="true"}

1. **Étape 1 : Build**
    * Le serveur de CI/CD récupère la dernière version du code depuis le dépôt Git.
    * Il exécute la commande `dotnet build` sur le projet `CatalogService` pour s'assurer que le code compile sans
      erreur.

2. **Étape 2 : Test**
    * Il exécute la commande `dotnet test` pour lancer tous les projets de tests associés au `CatalogService` (tests
      unitaires, tests d'intégration). Si le moindre test échoue, le pipeline s'arrête et signale une erreur.

3. **Étape 3 : Package (Docker Build)**
    * Si les tests réussissent, le serveur se place dans le dossier du `CatalogService`.
    * Il exécute la commande `docker build -t catalog-service:latest -t catalog-service:v1.3.0 .` pour créer une
      nouvelle image Docker en utilisant le `Dockerfile`. On lui donne souvent deux tags : `latest` et un tag de version
      spécifique.

4. **Étape 4 : Push to Registry**
    * Le serveur s'authentifie auprès du registre de conteneurs de l'entreprise (ex: Azure Container Registry).
    * Il exécute `docker push myregistry.azurecr.io/catalog-service:v1.3.0` pour téléverser la nouvelle image, la
      rendant disponible pour le déploiement.

5. **Étape 5 (Optionnelle mais recommandée) : Scan de sécurité**
    * Le registre de conteneurs ou un outil intégré au pipeline scanne la nouvelle image à la recherche de
      vulnérabilités de sécurité connues dans ses dépendances.

À la fin de ce processus, nous avons un **artefact de déploiement** (l'image Docker) qui est testé, validé, versionné et
prêt à être déployé par le pipeline de CD.

### Conclusion de ce chapitre et du module

Vous avez maintenant une vision complète du cycle de vie d'un microservice, de sa conception à sa mise en production
automatisée. Vous savez comment :

* **Empaqueter** vos services de manière portable avec **Docker**.
* **Orchestrer** votre environnement de développement local avec **Docker Compose**.
* **Automatiser** le processus de validation et de packaging avec un **pipeline de CI/CD**.

Même si nous n'avons pas mis en place un pipeline de CI/CD complet (ce qui est un cours en soi), vous comprenez les
principes et les étapes. Vous êtes prêt à intégrer vos services dans des chaînes de production modernes.

Le TP qui suit vous permettra de mettre tout cela en pratique en créant un fichier `docker-compose.yml` complet pour
lancer toute notre application, y compris notre infrastructure d'observabilité.