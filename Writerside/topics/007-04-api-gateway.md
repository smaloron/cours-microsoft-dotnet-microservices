# API Gateway pour la Centralisation de la Sécurité

Nous avons maintenant des microservices sécurisés. Chaque service qui expose une API publique sait comment valider un
jeton JWT. C'est bien, mais cela présente quelques inconvénients :

* **Duplication de code :** Chaque service doit contenir la logique de configuration de l'authentification JWT. Si nous
  voulons changer la manière de valider les jetons, nous devons le faire dans chaque service.
* **Surface d'attaque élargie :** Chaque microservice est potentiellement exposé sur Internet, ce qui multiplie les
  points d'entrée à sécuriser et à surveiller.
* **Complexité pour le client :** L'application cliente doit connaître l'adresse de chaque microservice (
  `catalog.api.com`, `orders.api.com`, etc.). Si nous ajoutons ou renommons un service, le client doit être mis à jour.

Pour résoudre ces problèmes, on introduit un pattern fondamental dans l'architecture microservices : l'**API Gateway**.

### L'analogie du grand hall d'accueil d'une entreprise

Imaginez une grande entreprise avec de nombreux départements (Ventes, Marketing, RH...).

* **Sans API Gateway :** Pour parler aux RH, vous devez connaître le numéro de leur étage et de leur bureau. Pour parler
  aux Ventes, il vous faut un autre numéro d'étage et de bureau. C'est compliqué et vous avez accès à tous les couloirs.
* **Avec une API Gateway :** Il y a un **grand hall d'accueil** à l'entrée du bâtiment. C'est le seul point d'entrée.
  Vous vous présentez à la réception.
    * **Point d'entrée unique et Routage :** Vous dites "Je voudrais parler aux RH". Le réceptionniste sait où se
      trouvent les RH et vous dirige vers le bon ascenseur.
    * **Sécurité centralisée :** C'est à la réception qu'on vérifie votre identité et votre badge visiteur, une seule
      fois. Une fois à l'intérieur, les départements peuvent faire confiance au fait que vous avez été contrôlé à
      l'entrée.
    * **Fonctions transversales :** La réception gère aussi d'autres choses pour tout le monde : la limitation du nombre
      de visiteurs (`Rate Limiting`), le scan des bagages (`sécurité`), et peut-être même la traduction si vous parlez
      une langue étrangère (`transformation de requêtes`).

Une API Gateway est ce hall d'accueil pour vos microservices.

### Rôles et responsabilités d'une API Gateway

Une API Gateway est un serveur qui agit comme **proxy inverse** : il accepte toutes les requêtes API des clients, puis
les route vers le microservice approprié. Elle peut aussi effectuer des tâches transversales :

* **Routage (Routing) :** Sa fonction première. Une requête `GET /api/products` est routée vers le `CatalogService`. Une
  requête `POST /api/orders` est routée vers le `OrderService`.
* **Authentification et Autorisation :** Elle peut **centraliser la validation des jetons JWT**. Les services en aval
  peuvent alors faire confiance aux requêtes qui leur parviennent, ou recevoir les informations de l'utilisateur dans
  des en-têtes HTTP fiables.
* **Limitation de débit (Rate Limiting) :** Protéger vos services contre les abus en limitant le nombre de requêtes par
  client sur une période donnée.
* **Gestion des CORS :** Centraliser la configuration des Cross-Origin Resource Sharing.
* **Agrégation de requêtes :** Parfois, un client a besoin d'informations provenant de plusieurs services. L'API Gateway
  peut exposer un endpoint unique qui, en interne, appelle plusieurs microservices et agrège leurs réponses en une
  seule.

### YARP : "Yet Another Reverse Proxy"

Il existe de nombreuses solutions d'API Gateway (Ocelot, Kong, Tyk...). Pour l'écosystème .NET, Microsoft a développé et
maintient un projet open-source très performant et flexible : **YARP**.

YARP n'est pas une "boîte noire", mais une bibliothèque que vous ajoutez à une application ASP.NET Core standard. Cela
la transforme en un proxy inverse hautement configurable. Sa configuration se fait principalement via le fichier
`appsettings.json`.

<procedure title="Mise en place d'une API Gateway avec YARP">

1. **Créez un nouveau projet ASP.NET Core**
   Nous allons créer un service dédié pour la Gateway.
   ```bash
   # Dans le dossier src
   dotnet new webapi -n ApiGateway
   # Ajoutez-le à la solution
   dotnet sln add src/ApiGateway/ApiGateway.csproj
   ```

2. **Installez le paquet NuGet de YARP**
   Dans le projet `ApiGateway` :
   ```bash
   dotnet add package Yarp.ReverseProxy
   ```

3. **Configurez YARP dans `appsettings.json`**
   C'est ici que nous définissons les règles de routage.

   ```json
   // src/ApiGateway/appsettings.json
   {
     "Logging": { ... },
     "AllowedHosts": "*",
     "ReverseProxy": {
       "Routes": {
         "catalog-route": {
           "ClusterId": "catalog-cluster",
           "Match": {
             "Path": "/catalog-api/{**catch-all}"
           },
           "Transforms": [
             { "PathPattern": "/api/{**catch-all}" }
           ]
         },
         "orders-route": {
           "ClusterId": "orders-cluster",
           "Match": {
             "Path": "/orders-api/{**catch-all}"
           },
            "Transforms": [
             { "PathPattern": "/api/{**catch-all}" }
           ]
         }
       },
       "Clusters": {
         "catalog-cluster": {
           "Destinations": {
             "destination1": {
               "Address": "http://localhost:5001"
             }
           }
         },
         "orders-cluster": {
           "Destinations": {
             "destination1": {
               "Address": "http://localhost:5002"
             }
           }
         }
       }
     }
   }
   ```
    * **Routes :** Définit comment une requête entrante (`Match`) est associée à un "Cluster".
    * **Clusters :** Un groupe d'une ou plusieurs destinations (instances de microservices) où la requête peut être
      envoyée.
    * **Transforms :** Permet de réécrire l'URL avant de l'envoyer au service de destination. Ici, on transforme
      `/catalog-api/products` en `/api/products`.

4. **Configurez YARP dans `Program.cs`**

   ```c#
   // src/ApiGateway/Program.cs
   var builder = WebApplication.CreateBuilder(args);

   // 1. Récupère la configuration de YARP depuis appsettings.json
   builder.Services.AddReverseProxy()
       .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

   var app = builder.Build();

   // 2. Ajoute le middleware YARP au pipeline de requêtes
   app.MapReverseProxy();

   app.Run();
   ```

</procedure>

Si vous lancez maintenant votre `ApiGateway` (par exemple sur le port 5000), le `CatalogService` (5001) et le
`OrderService` (5002), vous pouvez faire une requête `GET http://localhost:5000/catalog-api/products`. YARP va
l'intercepter et la router vers `http://localhost:5001/api/products` !

### Centraliser la validation JWT dans la Gateway

Le véritable avantage apparaît lorsque nous déplaçons la logique d'authentification dans la Gateway.

1. **Ajoutez la configuration d'authentification JWT** au `Program.cs` de l'**ApiGateway**.
2. Dans `appsettings.json`, ajoutez la directive `AuthorizationPolicy` à vos routes pour indiquer qu'elles doivent être
   protégées.

   ```json
   "catalog-route": {
     "ClusterId": "catalog-cluster",
     "AuthorizationPolicy": "default", // Applique la politique d'auth par défaut
     "Match": { ... }
   }
   ```
3. **Supprimez la validation JWT** des services en aval (`CatalogService`, `OrderService`). Ils n'ont plus besoin de le
   faire. Ils peuvent maintenant opérer dans un réseau de confiance derrière la Gateway.

### Exercice 24 : Protéger une route via la Gateway

**Votre tâche :**

1. Mettez en place le projet `ApiGateway` avec YARP comme décrit ci-dessus. Configurez-le pour écouter sur le port
   `5000`.
2. Ajoutez la configuration d'authentification JWT (comme dans le chapitre précédent) au `Program.cs` de l'**ApiGateway
   **. N'oubliez pas le secret dans son `appsettings.json`.
3. Modifiez la configuration YARP pour que la route `orders-route` requière une authentification, mais que
   `catalog-route` reste publique.
4. Retirez l'attribut `[Authorize]` du `ProductsController` dans le `CatalogService`.
5. Testez :
    * Un appel à `GET http://localhost:5000/catalog-api/products` doit fonctionner sans jeton.
    * Un appel à `POST http://localhost:5000/orders-api/orders` doit échouer avec une erreur `401 Unauthorized` si vous
      n'envoyez pas un jeton JWT valide.

#### Correction exercice 24 {collapsible="true"}

1. **Configuration `appsettings.json` de l'ApiGateway** :
   Le secret JWT est ajouté et la politique d'autorisation est appliquée à la route des commandes.
   ```json
   {
     "Jwt": { "Key": "UnSecretTresLongEtTresSecurisePourLaGateway" },
     "ReverseProxy": {
       "Routes": {
         "catalog-route": {
           "ClusterId": "catalog-cluster",
           "Match": { "Path": "/catalog-api/{**catch-all}" },
           "Transforms": [{ "PathPattern": "/api/{**catch-all}" }]
         },
         "orders-route": {
           "ClusterId": "orders-cluster",
           "AuthorizationPolicy": "default", // <-- Protection de la route
           "Match": { "Path": "/orders-api/{**catch-all}" },
           "Transforms": [{ "PathPattern": "/api/{**catch-all}" }]
         }
       },
       "Clusters": { ... }
     }
   }
   ```

2. **Configuration `Program.cs` de l'ApiGateway** :
   ```c#
   // ...
   // Configuration de YARP
   builder.Services.AddReverseProxy()
       .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
   
   // Configuration de l'authentification JWT (code du chapitre 7.3)
   builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
       .AddJwtBearer(...);
   
   // ...
   var app = builder.Build();

   // L'ordre est important !
   app.UseAuthentication();
   app.UseAuthorization();
   
   app.MapReverseProxy();
   
   app.Run();
   ```

3. Les tests devraient confirmer que la Gateway bloque bien les appels non authentifiés vers `orders-api` tout en
   laissant passer ceux vers `catalog-api`.

### Conclusion de ce chapitre et du module

L'API Gateway est un composant stratégique de votre architecture. Elle simplifie la vie de vos applications clientes et
de vos développeurs de services en créant un point d'entrée unique et en centralisant les préoccupations transversales
comme la sécurité. Avec YARP, vous disposez d'un outil puissant et flexible pour mettre en place ce pattern dans l'
écosystème .NET.

Vous avez maintenant une vision complète de la sécurisation de vos microservices :

* Vous comprenez la différence entre **Authentification** et **Autorisation**.
* Vous connaissez les rôles d'**OAuth2** et **OIDC**.
* Vous savez manipuler et valider des **JWTs**.
* Et vous savez comment **centraliser** tout cela avec une **API Gateway**.

Votre système est non seulement observable et résilient, mais il est maintenant aussi sécurisé. Vous êtes prêt à aborder
la phase finale : comment empaqueter et déployer tout cela.