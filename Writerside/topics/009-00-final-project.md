# TP Final : Construction d'une Mini-Application E-commerce Complète

Bienvenue dans ce projet final ! Vous allez maintenant devenir le chef d'orchestre de votre propre aire de restauration.
L'objectif est de construire et de faire fonctionner ensemble tous les stands que nous avons conçus, en utilisant chaque
technique que nous avons apprise. De la base de données à la communication, en passant par la sécurité et
l'observabilité, tout sera mis à contribution. À la fin de ce TP, vous aurez une application microservices
fonctionnelle, déployée localement avec Docker Compose, et prête à être présentée.

### Objectif du Projet

Construire une application d'e-commerce simplifiée composée des services suivants, tous orchestrés par Docker Compose :

* Un `CatalogService` pour gérer les produits (persistant avec EF Core/SQLite).
* Un `OrderService` qui prend les commandes, vérifie le stock de manière synchrone et résiliente, puis publie un
  événement de manière asynchrone et fiable.
* Un `PaymentService` qui réagit à la création de commandes pour simuler un paiement.
* Un `IdentityService` minimaliste pour générer des jetons JWT.
* Une `ApiGateway` (YARP) qui sert de point d'entrée unique, sécurise les endpoints et route le trafic.
* Une infrastructure complète d'observabilité (Jaeger, Prometheus) et de messagerie (RabbitMQ).

### Architecture Cible

Voici la carte de ce que nous allons construire :

```plantuml
@startuml
skinparam monochrome true
title "Architecture Microservices (Séquence/Flux)"

actor "Utilisateur" as User

' On utilise "box" au lieu de "package"
' On ne peut pas imbriquer les box, donc on les met côte à côte
box "Passerelle" #F9F9F9
    participant "API Gateway (YARP)\n:5000" as GW
end box

box "Services Applicatifs" #EDF2F7
    participant "IdentityService" as IDS
    participant "OrderService" as OS
    participant "CatalogService" as CS
    participant "PaymentService" as PS
end box

box "Infrastructure" #E2E8F0
    participant "RabbitMQ" as RMQ
    database "Jaeger" as J
    database "Prometheus" as P
    database "Catalog DB\n(Volume)" as DB
end box

' Flux de messages
User -> GW : Requêtes HTTP

GW --> IDS : (auth interne)
GW --> CS : Routage public
GW --> OS : Routage protégé

OS -> CS : Appel HTTP Synchrone\n(via Polly)
OS -> RMQ : Publie "OrderCreatedEvent"

' Dans un diagramme de séquence, on préfère la flèche de gauche à droite
RMQ -> PS : Notifie "OrderCreatedEvent"

CS <--> DB : Persistance EF Core

' Monitoring (Note : ces flèches vont beaucoup charger le diagramme)
CS --> J : Traces
OS --> J
PS --> J
GW --> J

CS --> P : Métriques
OS --> P
PS --> P
GW --> P

@enduml
```

![Architecture_Microservices.svg](Architecture_Microservices.svg)


### Prérequis

* La solution complète avec tous les projets créés au cours des modules précédents.
* Docker Desktop installé et fonctionnel.
* Postman ou un outil équivalent.

---

### Étape 1 : Finaliser et Dockeriser chaque Service

Assurez-vous que chaque service est complet et possède son `Dockerfile`.

<procedure title="Checklist de préparation des services">

1. **`CatalogService` :**
    * Doit avoir des endpoints CRUD complets utilisant EF Core et une base de données SQLite.
    * Doit être entièrement instrumenté pour l'observabilité (Health Checks, Serilog, OpenTelemetry).
    * Doit posséder un `Dockerfile` optimisé (multi-stage build).

2. **`OrderService` :**
    * Doit avoir un endpoint `POST /orders` qui :
        * Appelle le `CatalogService` via un client typé configuré avec des politiques Polly.
        * (Simulation) Sauvegarde la commande et publie un événement via un Outbox Pattern.
    * Doit posséder un `BackgroundService` pour relayer les messages de l'Outbox vers RabbitMQ.
    * Doit être entièrement instrumenté pour l'observabilité.
    * Doit posséder son `Dockerfile`.

3. **`PaymentService` :**
    * Doit posséder un `BackgroundService` qui s'abonne aux événements `OrderCreatedEvent` de RabbitMQ et logue un
      message.
    * Doit être instrumenté pour l'observabilité.
    * Doit posséder son `Dockerfile`.

4. **`IdentityService` :**
    * Doit avoir un endpoint `POST /token` qui génère des JWT valides.
    * Doit posséder son `Dockerfile`.

5. **`ApiGateway` :**
    * Doit être configuré pour valider les JWT.
    * Doit avoir une configuration YARP de base dans son `appsettings.json` (les adresses seront surchargées par Docker
      Compose).
    * Doit posséder son `Dockerfile`.

</procedure>

---

### Étape 2 : Adapter les Configurations pour l'Environnement Conteneurisé

Avant d'écrire le fichier `docker-compose.yml`, assurez-vous que toutes les adresses externes (URL d'autres services,
hostname de RabbitMQ) sont lues depuis `IConfiguration` (`appsettings.json` ou variables d'environnement) et non codées
en dur.

* **Exemple pour `OrderService`** : L'URL du `CatalogService` doit être lue depuis la configuration.
* **Exemple pour `ApiGateway`** : Les adresses des clusters YARP doivent être configurables.
* **Exemple pour tous les services utilisant RabbitMQ** : Le `HostName` doit être lu depuis la configuration.

---

### Étape 3 : Créer le `docker-compose.yml` final

C'est la pièce maîtresse qui assemble tout. Créez ce fichier à la racine de votre solution. Ce fichier est une version
complète de celui que nous avons ébauché dans le TP 8.

<procedure title="Écriture du fichier d'orchestration">

```yaml
version: '3.8'

services:
  # --- Infrastructure ---
  rabbitmq:
    image: rabbitmq:3-management
    container_name: rabbitmq
    ports:
      - "5672:5672"
      - "15672:15672"
    networks:
      - ecom-network

  jaeger:
    image: jaeger-all-in-one:latest
    container_name: jaeger
    ports:
      - "6831:6831/udp"
      - "16686:16686"
    networks:
      - ecom-network

  prometheus:
    image: prom/prometheus
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    networks:
      - ecom-network

  # --- Services Applicatifs ---
  identity-service:
    container_name: identity-service
    build:
      context: ./src/IdentityService
      dockerfile: Dockerfile
    ports:
      - "5004:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=http://+:8080
    networks:
      - ecom-network

  catalog-service:
    container_name: catalog-service
    build:
      context: ./src/CatalogService
      dockerfile: Dockerfile
    ports:
      - "5001:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=http://+:8080
      - ConnectionStrings__DefaultConnection=Data Source=/app/data/catalog.db
      - RabbitMq__HostName=rabbitmq
    volumes:
      - catalog-data:/app/data
    networks:
      - ecom-network
    depends_on:
      - rabbitmq

  order-service:
    container_name: order-service
    build:
      context: ./src/OrderService
      dockerfile: Dockerfile
    ports:
      - "5002:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=http://+:8080
      - CatalogServiceBaseUrl=http://catalog-service:8080
      - RabbitMq__HostName=rabbitmq
    networks:
      - ecom-network
    depends_on:
      - catalog-service

  payment-service:
    container_name: payment-service
    build:
      context: ./src/PaymentService
      dockerfile: Dockerfile
    ports:
      - "5003:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=http://+:8080
      - RabbitMq__HostName=rabbitmq
    networks:
      - ecom-network
    depends_on:
      - rabbitmq

  api-gateway:
    container_name: api-gateway
    build:
      context: ./src/ApiGateway
      dockerfile: Dockerfile
    ports:
      - "5000:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=http://+:8080
      - ReverseProxy__Clusters__catalog-cluster__Destinations__destination1__Address=http://catalog-service:8080
      - ReverseProxy__Clusters__orders-cluster__Destinations__destination1__Address=http://order-service:8080
      - ReverseProxy__Clusters__identity-cluster__Destinations__destination1__Address=http://identity-service:8080
    networks:
      - ecom-network
    depends_on:
      - catalog-service
      - order-service
      - identity-service

# Définition du réseau et des volumes
networks:
  ecom-network:
    driver: bridge

volumes:
  catalog-data:
```

<note>
La variable `ASPNETCORE_URLS=http://+:8080` est une bonne pratique dans les conteneurs pour s'assurer que le serveur Kestrel écoute sur toutes les interfaces réseau à l'intérieur du conteneur.
</note>
</procedure>

---

### Étape 4 : Lancement et Validation de Bout en Bout

1. **Assurez-vous que le fichier `prometheus.yml`** est présent à la racine de votre projet.
2. **Lancez l'écosystème :**
   ```bash
   docker-compose up --build -d
   ```
3. **Suivez les logs** pour vous assurer que tous les services démarrent correctement : `docker-compose logs -f`.
4. **Exécutez le scénario utilisateur complet :**
    1. **Authentification :** `POST` sur `http://localhost:5000/identity/token` (en supposant que vous ayez ajouté une
       route YARP pour l'identité) ou `http://localhost:5004/api/token` pour obtenir un jeton JWT.
    2. **Consultation :** `GET` sur `http://localhost:5000/catalog/products` pour voir les produits.
    3. **Commande :** `POST` sur `http://localhost:5000/orders/orders` avec le jeton JWT pour créer une commande.
5. **Vérifiez le résultat à chaque niveau :**
    * **Logs :** Les consoles de `OrderService` et `PaymentService` doivent montrer les logs de la commande et de la
      réception de l'événement.
    * **RabbitMQ UI (`localhost:15672`) :** Vous pouvez observer le message passer par l'échangeur.
    * **Traces (Jaeger UI - `localhost:16686`) :** Retrouvez la trace de votre commande. Elle doit traverser la Gateway,
      le `OrderService` et le `CatalogService`.
    * **Métriques (Prometheus UI - `localhost:9090`) :** Vérifiez que les compteurs de requêtes ont été incrémentés pour
      les services concernés.
    * **Persistance :** Arrêtez tout avec `docker-compose down` (SANS `-v`), puis relancez avec `docker-compose up`. Les
      produits dans `CatalogService` doivent toujours être présents.

---

#### Correction du TP Final {collapsible="true"}

La réussite de ce TP ne réside pas dans une "correction" unique du code, mais dans le **fonctionnement harmonieux de
l'ensemble de l'écosystème**. Si vous avez réussi à exécuter le scénario de l'étape 4 et à observer les résultats
attendus dans chaque outil de surveillance, vous avez atteint tous les objectifs de ce projet et de cette formation.

**Checklist de validation finale :**

- [ ] Tous les conteneurs démarrent sans erreur via `docker-compose up`.
- [ ] Une requête non authentifiée vers la Gateway sur une route protégée (`/orders`) est rejetée avec un `401`.
- [ ] Une requête authentifiée vers la Gateway sur une route protégée est correctement routée vers le `OrderService`.
- [ ] Le `OrderService` appelle avec succès le `CatalogService` via le réseau Docker.
- [ ] Le `OrderService` publie un événement dans RabbitMQ.
- [ ] Le `PaymentService` reçoit et traite cet événement.
- [ ] Une trace complète de la requête de commande est visible dans Jaeger.
- [ ] Les métriques de requêtes sont incrémentées dans Prometheus.
- [ ] Les données du `CatalogService` persistent après un redémarrage des conteneurs.

Si vous pouvez cocher toutes ces cases, alors félicitations ! Vous avez non seulement appris la théorie des
microservices, mais vous avez aussi prouvé que vous pouviez la mettre en pratique pour construire une application
distribuée, résiliente, observable, sécurisée et déployable.