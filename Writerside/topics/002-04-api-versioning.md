# Versioning d’API

Vous avez construit une superbe API pour votre `CatalogService`. Elle est documentée, validée, et utilisée par plusieurs
clients : une application web, une application mobile, et même un autre microservice. Tout fonctionne à merveille. Mais
un jour, le métier vous demande un changement majeur : "Nous voulons que le prix des produits soit désormais géré dans
plusieurs devises. Le champ `Price` ne doit plus être un simple nombre, mais un objet complexe."

Catastrophe ! Si vous modifiez votre DTO `Product` pour refléter ce changement, vous allez casser instantanément toutes
les applications clientes qui s'attendaient à recevoir un nombre pour le prix. Comment introduire ce changement sans
tout faire exploser ? La réponse est le **versioning**.

### L'analogie de la mise à jour logicielle

Pensez à votre système d'exploitation ou à vos logiciels préférés. Quand une nouvelle version majeure sort (par exemple,
Windows 10 vers Windows 11), l'ancienne version continue de fonctionner et de recevoir des mises à jour de sécurité
pendant un certain temps. On ne force pas tous les utilisateurs du monde à mettre à jour instantanément. On leur laisse
le temps de s'adapter.

Le versioning d'API applique le même principe : vous introduisez de nouvelles versions de votre API tout en maintenant
les anciennes disponibles pour les clients existants. Cela permet une transition en douceur.

### Pourquoi versionner une API ?

* **Pour éviter les "breaking changes" :** C'est la raison principale. Un "breaking change" est une modification qui
  casse la compatibilité avec les clients existants (ex: changer le type d'un champ, renommer un endpoint, supprimer un
  champ).
* **Pour permettre une évolution indépendante :** L'équipe du `CatalogService` peut faire évoluer son API à son propre
  rythme, sans avoir à coordonner un déploiement "big bang" avec les équipes de toutes les applications clientes.
* **Pour communiquer clairement les changements :** Une nouvelle version (`v2`) signale clairement aux consommateurs
  qu'il y a des changements, et potentiellement des nouveautés passionnantes à utiliser.
* **Pour déprécier progressivement :** Vous pouvez annoncer qu'une version `v1` est "dépréciée" et sera supprimée dans 6
  mois, donnant aux clients le temps de migrer vers la `v2`.

### Stratégies de Versioning

Il existe plusieurs façons pour un client d'indiquer quelle version de l'API il souhaite utiliser. Voici les plus
courantes :

<tabs>
<tab title="Versioning par URI (URL Path)">
C'est la méthode la plus visible et la plus courante. La version est incluse directement dans l'URL.

**Exemple :**

* `GET /api/v1/products/1`
* `GET /api/v2/products/1`

**Avantages :** Très simple à comprendre et à explorer depuis un navigateur.
**Inconvénients :** L'URL ne représente plus uniquement la ressource, mais aussi sa version. Certains puristes de REST
n'aiment pas cette approche.
</tab>
<tab title="Versioning par Query String">
La version est passée comme un paramètre dans la chaîne de requête.

**Exemple :**

* `GET /api/products/1?api-version=1.0`
* `GET /api/products/1?api-version=2.0`

**Avantages :** L'URL de base de la ressource reste propre. Simple à utiliser.
**Inconvénients :** Moins "propre" que le versioning par URI pour certains.
</tab>
<tab title="Versioning par Header">
La version est spécifiée dans un en-tête HTTP personnalisé.

**Exemple :**

* Requête avec l'en-tête : `X-Api-Version: 1.0`
* Requête avec l'en-tête : `X-Api-Version: 2.0`

**Avantages :** L'URL reste complètement pure. C'est une approche techniquement élégante.
**Inconvénients :** Plus difficile à tester directement dans un navigateur. Le client doit savoir quel en-tête utiliser.
</tab>
</tabs>

<tip>
**Quelle stratégie choisir ?** Le versioning par URI est le plus répandu et le plus facile à comprendre pour la plupart des développeurs. C'est un excellent point de départ. L'important est de **choisir une stratégie et de s'y tenir** sur l'ensemble de vos microservices pour garantir la cohérence.
</tip>

### Implémentation avec `Asp.Versioning.Http`

Heureusement, il existe une excellente bibliothèque pour gérer cela proprement en ASP.NET Core : `Asp.Versioning.Http` (
anciennement `Microsoft.AspNetCore.Mvc.Versioning`).

<procedure title="Ajouter le versioning au CatalogService">

1. **Installez les paquets NuGet**
   Pour une API basée sur les controllers, vous aurez besoin de `Asp.Versioning.Mvc` et
   `Asp.Versioning.Mvc.ApiExplorer` (pour l'intégration Swagger).

   ```bash
   dotnet add package Asp.Versioning.Mvc
   dotnet add package Asp.Versioning.Mvc.ApiExplorer
   ```

2. **Configurez les services dans `Program.cs`**

   ```c#
   // src/CatalogService/Program.cs
   
   // ...
   
   builder.Services.AddControllers();

   // --- DEBUT AJOUT VERSIONING ---
   builder.Services.AddApiVersioning(options =>
   {
       // Indique que la version par défaut est 1.0 si le client n'en spécifie pas
       options.DefaultApiVersion = new Asp.Versioning.ApiVersion(1, 0);
       // Le client DOIT spécifier une version ; sinon, la version par défaut est utilisée
       options.AssumeDefaultVersionWhenUnspecified = true;
       // Affiche les versions supportées dans les en-têtes de réponse (api-supported-versions)
       options.ReportApiVersions = true;
       // Configure le versioning par chemin d'URL (ex: /api/v1/...)
       options.ApiVersionReader = new Asp.Versioning.UrlSegmentApiVersionReader();
   }).AddApiExplorer(options =>
   {
       // Format du nom de la version dans l'URL et Swagger
       options.GroupNameFormat = "'v'VVV";
       // Crée automatiquement des descriptions pour chaque version dans Swagger
       options.SubstituteApiVersionInUrl = true;
   });
   // --- FIN AJOUT VERSIONING ---
   
   // ...
   ```

3. **Annotez vos Controllers**
   Maintenant, vous pouvez décorer vos controllers pour indiquer à quelle(s) version(s) ils appartiennent.

   ```c#
   // src/CatalogService/Controllers/ProductsController.cs

   using Asp.Versioning;
   
   [ApiController]
   // La route contient maintenant le placeholder {v:apiVersion}
   [Route("api/v{v:apiVersion}/[controller]")]
   [ApiVersion("1.0")] // Ce controller est pour la version 1.0 de l'API
   public class ProductsController : ControllerBase
   {
       // ... vos actions GET, POST, etc. de la v1 ...
   }
   ```

4. **Créer un nouveau Controller pour la v2**
   Imaginons que nous introduisions notre changement sur le prix. Nous créons un NOUVEAU controller.

   ```c#
   // src/CatalogService/Controllers/ProductsControllerV2.cs

   using Asp.Versioning;
   
   [ApiController]
   [Route("api/v{v:apiVersion}/products")] // On peut spécifier "products" manuellement
   [ApiVersion("2.0")] // Ce controller est pour la v2
   public class ProductsControllerV2 : ControllerBase
   {
       [HttpGet]
       public IActionResult GetProducts()
       {
           // La logique pour la v2, qui retourne des produits avec des prix complexes
           var productsV2 = new[] {
               new { Id = 1, Name = "Super Chaise Gamer", Prices = new { Eur = 299.99m, Usd = 320.00m } }
           };
           return Ok(productsV2);
       }
   }
   ```

</procedure>

**Intégration avec Swagger**

La configuration `AddApiExplorer` que nous avons ajoutée va automatiquement intégrer le versioning à Swagger. Vous aurez
un menu déroulant en haut à droite de l'interface Swagger UI pour choisir la version de la documentation que vous
souhaitez voir (`v1`, `v2`, etc.). C'est extrêmement pratique !

### Exercice 8 : Versionner l'API du `CatalogService`

**Votre tâche :**

1. Implémentez le versioning par URI dans le `CatalogService` en utilisant `Asp.Versioning.Http`.
2. Assurez-vous que votre `ProductsController` existant répond à la version `1.0` de l'API. La route doit devenir
   `api/v1/products`.
3. Créez un nouveau controller (ou de nouvelles actions si vous utilisez les Minimal APIs) pour la version `2.0`.
4. Dans cette `v2`, l'endpoint `GET /api/v2/products` ne doit plus retourner la liste des produits. À la place, il doit
   retourner un simple message : `"Cette API v2 est en construction !"`.
5. Vérifiez que :
    * `GET http://localhost:5001/api/v1/products` retourne bien votre liste de produits.
    * `GET http://localhost:5001/api/v2/products` retourne bien votre message de construction.
    * L'interface Swagger UI affiche bien un sélecteur de version.

#### Correction exercice 8 {collapsible="true"}

1. **Installation des paquets NuGet**
   `dotnet add package Asp.Versioning.Mvc`
   `dotnet add package Asp.Versioning.Mvc.ApiExplorer`

2. **Configuration dans `Program.cs`**
   Le code de configuration présenté dans la procédure ci-dessus doit être ajouté.

3. **Modification du `ProductsController` (v1)**

   ```c#
   using Asp.Versioning;
   // ...

   [ApiController]
   [Route("api/v{v:apiVersion}/[controller]")]
   [ApiVersion("1.0")] // Indique que c'est la v1
   public class ProductsController : ControllerBase
   {
       // Le code existant ne change pas
   }
   ```

4. **Création du `ProductsV2Controller` (v2)**
   Créez un nouveau fichier `Controllers/ProductsV2Controller.cs`.

   ```c#
   using Asp.Versioning;
   using Microsoft.AspNetCore.Mvc;

   namespace CatalogService.Controllers;

   [ApiController]
   [Route("api/v{v:apiVersion}/products")] // Route pour la v2
   [ApiVersion("2.0")] // Indique que c'est la v2
   public class ProductsV2Controller : ControllerBase
   {
       [HttpGet]
       public IActionResult GetProducts()
       {
           return Ok("Cette API v2 est en construction !");
       }
   }
   ```

5. **Tests**
   Les tests avec Postman ou le navigateur sur les URLs `/api/v1/products` et `/api/v2/products` doivent donner les
   résultats attendus. En accédant à `/swagger`, vous devriez voir un menu déroulant en haut à droite vous permettant de
   basculer entre la documentation de la `v1.0` et celle de la `v2.0`.

### Conclusion de ce chapitre et du module

Vous avez ajouté la dernière pièce maîtresse à la gestion de vos contrats d'API. Le versioning vous donne le pouvoir de
faire évoluer vos services de manière sûre et contrôlée, un aspect non négociable dans une architecture distribuée où de
nombreux clients dépendent de la stabilité de vos interfaces.

Au cours de ce module, vous avez appris à construire des APIs complètes et professionnelles :

* Vous savez comment les **exposer** avec des Minimal APIs ou des Controllers.
* Vous pouvez les **documenter** clairement avec Swagger.
* Vous savez comment les **protéger** avec une validation robuste grâce à FluentValidation.
* Et vous pouvez maintenant les **faire évoluer** sereinement grâce au versioning.

Vous êtes maintenant équipé pour construire des "façades" de services solides. Dans le prochain module, nous allons
enfin nous intéresser à ce qui se passe "derrière le comptoir" : la persistance des données. Nous allons connecter notre
`CatalogService` à une base de données pour que nos produits ne disparaissent plus à chaque redémarrage 