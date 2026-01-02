# Orchestration Locale avec Docker Compose

Nous avons réussi à "dockeriser" nos services individuellement. C'est une grande avancée. Mais pour lancer notre
application complète, nous devons toujours :

1. Lancer manuellement le conteneur `rabbitmq`.
2. Lancer manuellement le conteneur `jaeger`.
3. Lancer manuellement le conteneur `prometheus`.
4. Lancer manuellement le conteneur `catalog-service`.
5. Lancer manuellement le conteneur `order-service`.
   ... et ainsi de suite.

De plus, nous avons vu dans l'exercice précédent que la communication entre conteneurs n'est pas triviale. L'adresse
`localhost` ne fonctionne plus comme avant. Nous avons besoin d'un outil pour définir, configurer et lancer notre
application **multi-conteneurs** comme une seule unité. Cet outil, pour le développement local et les environnements
simples, est **Docker Compose**.

### Qu'est-ce que Docker Compose ?

Docker Compose est un outil qui utilise un fichier de configuration au format **YAML** (généralement
`docker-compose.yml`) pour définir tous les **services** qui composent votre application. Un "service" dans Docker
Compose correspond à un conteneur.

Avec un seul fichier, vous pouvez définir :

* Quelles images Docker utiliser pour chaque service.
* Comment les construire si elles n'existent pas (en utilisant nos `Dockerfile`).
* Quels ports mapper.
* Quelles variables d'environnement passer.
* Quels volumes de données monter.
* Et surtout, comment les services sont **connectés via un réseau virtuel**.

Une fois ce fichier défini, une seule commande magique, `docker-compose up`, suffit pour tout démarrer. Une autre,
`docker-compose down`, suffit pour tout arrêter et nettoyer.

### La Magie du Réseau Docker Compose

Quand vous lancez `docker-compose up`, Docker Compose fait quelque chose de très intelligent : il crée un **réseau
virtuel privé** pour votre application. Tous les conteneurs définis dans votre fichier `docker-compose.yml` sont
automatiquement attachés à ce réseau.

À l'intérieur de ce réseau, chaque service peut communiquer avec les autres en utilisant simplement son **nom de service
** comme nom d'hôte (hostname).

* Depuis le conteneur `order-service`, si vous voulez appeler le `catalog-service`, vous n'utiliserez plus
  `http://localhost:5001`, mais `http://catalog-service:8080`.

Docker gère la résolution DNS interne pour vous. C'est ce qui résout notre problème de communication inter-conteneurs de
manière élégante.

### Création de notre fichier `docker-compose.yml`

Créons un fichier `docker-compose.yml` à la **racine de notre solution** pour orchestrer notre écosystème.

<procedure title="Écriture du fichier Docker Compose">

1. **Créez le fichier `docker-compose.yml`**
   À la racine de votre projet (au même niveau que le `.sln`), créez un fichier `docker-compose.yml`.

2. **Remplissez le fichier avec la définition des services**
   Le YAML est sensible à l'indentation, alors soyez prudent !

   ```yaml
   version: '3.8' # Spécifie la version du format de fichier

   services:
     # --- Notre infrastructure ---
     rabbitmq:
       image: rabbitmq:3-management # Utilise une image publique de Docker Hub
       container_name: rabbitmq
       ports:
         - "5672:5672"   # Port AMQP
         - "15672:15672" # Port de l'UI de management
       networks:
         - microservices-network

     # --- Nos microservices applicatifs ---
     catalog-service:
       container_name: catalog-service
       build:
         context: ./src/CatalogService # Le chemin vers le Dockerfile
         dockerfile: Dockerfile
       ports:
         - "5001:8080" # Mappe le port 5001 de l'hôte au port 8080 du conteneur
       environment:
         # On peut surcharger la configuration ici
         - ASPNETCORE_ENVIRONMENT=Development
         - ConnectionStrings__DefaultConnection=Data Source=/app/data/catalog.db
       volumes:
         - ./data/catalog:/app/data # Monte un volume pour rendre la DB persistante
       depends_on:
         - rabbitmq # Ne démarre qu'après que RabbitMQ soit (probablement) prêt
       networks:
         - microservices-network

     order-service:
       container_name: order-service
       build:
         context: ./src/OrderService
         dockerfile: Dockerfile
       ports:
         - "5002:8080"
       environment:
         - ASPNETCORE_ENVIRONMENT=Development
         # IMPORTANT : On utilise le nom du service Docker, pas localhost !
         - CatalogServiceBaseUrl=http://catalog-service:8080 
       depends_on:
         - catalog-service
         - rabbitmq
       networks:
         - microservices-network

   # Définit notre réseau personnalisé
   networks:
     microservices-network:
       driver: bridge
   ```

3. **Adaptez le code pour utiliser la nouvelle URL**
   Dans le `Program.cs` du `OrderService`, nous avions codé en dur `http://localhost:5001`. Nous devons maintenant lire
   cette URL depuis la configuration.

   ```c#
   // src/OrderService/Program.cs
   
   // ...
   builder.Services.AddHttpClient<CatalogServiceClient>(client =>
   {
       // Lit l'URL depuis la configuration (appsettings ou variable d'environnement)
       var baseUrl = builder.Configuration["CatalogServiceBaseUrl"];
       client.BaseAddress = new Uri(baseUrl!);
   })
   .AddPolicyHandler(...); // Les politiques Polly restent les mêmes
   ```

</procedure>

### Les Commandes Clés de Docker Compose

Ouvrez un terminal à la racine de votre projet (là où se trouve `docker-compose.yml`).

* `docker-compose up` : Construit les images si nécessaire, crée et démarre tous les conteneurs. Utilisez `-d` pour le
  mode détaché.
* `docker-compose down` : Arrête et supprime tous les conteneurs et le réseau. Utilisez `-v` pour supprimer aussi les
  volumes.
* `docker-compose ps` : Liste les conteneurs en cours d'exécution pour cette application.
* `docker-compose logs -f [nom-du-service]` : Affiche les logs en direct d'un service spécifique (ex:
  `docker-compose logs -f order-service`).

### Exercice 26 : Ajouter l'API Gateway au Compose

Notre `docker-compose.yml` est presque complet, mais il manque notre point d'entrée : l'API Gateway.

**Votre tâche :**

1. Créez un `Dockerfile` pour le projet `ApiGateway` (il sera très simple).
2. Ajoutez un nouveau service nommé `api-gateway` à votre fichier `docker-compose.yml`.
3. Ce service doit :
    * Se construire à partir du `Dockerfile` de l'`ApiGateway`.
    * Mapper le port `5000` de l'hôte au port `8080` du conteneur.
    * Faire partie du même réseau `microservices-network`.
4. Modifiez la configuration YARP dans l'`appsettings.json` de l'`ApiGateway` pour qu'elle utilise les noms de service
   Docker (`http://catalog-service:8080`, `http://order-service:8080`) au lieu de `localhost`.
5. Lancez tout l'écosystème avec `docker-compose up` et vérifiez que vous pouvez appeler vos services via la gateway sur
   le port `5000`.

#### Correction exercice 26 {collapsible="true"}

1. **`Dockerfile` pour `ApiGateway`** : Identique aux autres, en remplaçant les noms de projet et de DLL.

2. **Ajout au `docker-compose.yml`** :
   ```yaml
   services:
     # ... (rabbitmq, catalog-service, order-service)
     api-gateway:
       container_name: api-gateway
       build:
         context: ./src/ApiGateway
         dockerfile: Dockerfile
       ports:
         - "5000:8080"
       depends_on:
         - catalog-service
         - order-service
       networks:
         - microservices-network
   ```

3. **Modification de `appsettings.json` de l'`ApiGateway`** :
   ```json
   "ReverseProxy": {
     "Routes": { ... },
     "Clusters": {
       "catalog-cluster": {
         "Destinations": {
           "destination1": { "Address": "http://catalog-service:8080" }
         }
       },
       "orders-cluster": {
         "Destinations": {
           "destination1": { "Address": "http://order-service:8080" }
         }
       }
     }
   }
   ```

4. **Test :** Après un `docker-compose down` (pour nettoyer) et `docker-compose up -d`, un appel à
   `http://localhost:5000/catalog/products` (ou l'équivalent de votre route YARP) devrait fonctionner, prouvant que la
   Gateway route bien le trafic vers le conteneur du `CatalogService` via le réseau Docker.

### Conclusion de ce chapitre

Docker Compose est un outil indispensable dans la boîte à outils d'un développeur de microservices. Il élimine la
complexité de la gestion d'un environnement de développement local multi-conteneurs, vous permettant de lancer et de
tester l'ensemble de votre système avec une seule commande. Vous avez maintenant un environnement de développement
complet, portable et reproductible.

Maintenant que tout est automatisé localement, comment automatiser le processus de build, de test et de déploiement vers
un environnement de production ? C'est le rôle du CI/CD, que nous allons introduire dans le dernier chapitre.