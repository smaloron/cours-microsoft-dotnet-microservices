# Module 8 : Déploiement Local avec Docker Compose et CI/CD

Félicitations, vous avez construit une architecture microservices quasi complète ! Vos services sont bien conçus,
résilients, observables et sécurisés. Mais pour l'instant, pour faire tourner votre application, vous devez ouvrir cinq
terminaux, lancer chaque service manuellement, sans oublier de démarrer RabbitMQ, Jaeger et Prometheus. Ce n'est pas une
manière viable de travailler, ni pour le développement, ni pour la production.

Ce module est consacré à la **conteneurisation** de nos services avec **Docker** et à leur orchestration locale avec *
*Docker Compose**. Nous introduirons également les concepts de CI/CD qui permettent d'automatiser tout ce processus.

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Créer** un `Dockerfile` pour conteneuriser une application ASP.NET Core.
* **Comprendre** et utiliser les "multi-stage builds" pour créer des images Docker optimisées.
* **Écrire** un fichier `docker-compose.yml` pour définir et lancer l'ensemble de votre application (services et
  infrastructure) avec une seule commande.
* **Décrire** les principes d'un pipeline de CI/CD (Continuous Integration/Continuous Deployment) pour les
  microservices.

### Pourquoi ce module est-il important pour vous ?

Imaginez que vous ayez préparé un repas gastronomique incroyable, avec cinq plats différents (vos microservices), une
sélection de vins (RabbitMQ) et des sauces spéciales (Jaeger).

* **Sans conteneurisation :** Vous donnez à votre ami une liste d'ingrédients et une recette de 50 pages. "Bonne chance
  pour refaire ça chez toi !". Votre ami n'a peut-être pas les mêmes ustensiles de cuisine (la bonne version de .NET),
  ni le même four (système d'exploitation). Le résultat sera probablement un désastre.
* **Avec Docker :** Vous ne donnez pas la recette, vous livrez chaque plat dans une **boîte de conservation parfaitement
  scellée et autonome** (un **conteneur Docker**). Chaque boîte contient le plat et tout ce dont il a besoin pour être
  parfait (sa garniture, sa sauce...). Votre ami n'a qu'à réchauffer la boîte, sans se soucier de la préparation. "Ça
  marche sur ma machine" devient enfin "Ça marche partout".
* **Avec Docker Compose :** C'est encore mieux. Vous livrez le tout dans un **panier-repas complet** (défini par le
  fichier `docker-compose.yml`). Ce panier a des compartiments pour chaque boîte. D'une seule action ("Ouvrir le
  panier"), votre ami met en place la table, ouvre toutes les boîtes dans le bon ordre et peut commencer à déguster.

Docker résout le problème de la portabilité et de la reproductibilité de nos services. Docker Compose résout le problème
de la gestion de l'ensemble de notre environnement applicatif complexe.

```plantuml
@startuml
skinparam monochrome true
title "Déploiement avec Docker Compose"

package "Fichier : docker-compose.yml" {
  [Définition du service 'catalog-api']
  [Définition du service 'orders-api']
  [Définition du service 'rabbitmq']
  [Définition du service 'jaeger']
}

package "Environnement Docker" {
    node "Docker Host" {
        rectangle "Conteneur\nCatalogService" as CS
        rectangle "Conteneur\nOrderService" as OS
        rectangle "Conteneur\nRabbitMQ" as RMQ
        rectangle "Conteneur\nJaeger" as J
        
        [docker-compose.yml] ..> CS : "docker-compose up"
        [docker-compose.yml] ..> OS
        [docker-compose.yml] ..> RMQ
        [docker-compose.yml] ..> J
        
        OS ..> CS : Communication via le réseau Docker
        OS ..> RMQ
    }
}

note as N1
  Une seule commande
  pour lancer tout
  l'écosystème !
end note
[docker-compose.yml] .. N1
@enduml
```

Ce module est la dernière étape avant de pouvoir considérer notre application comme véritablement "cloud-native". Il
rend le développement, les tests et le déploiement infiniment plus simples et plus fiables.