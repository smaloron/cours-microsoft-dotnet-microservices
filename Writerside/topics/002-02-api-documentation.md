# Documentation d'API avec Swagger/OpenAPI

Vous venez de créer vos premiers endpoints. C'est génial ! Mais imaginez que vous partiez en vacances et qu'un collègue
doive utiliser votre `CatalogService`. Comment saura-t-il que la route `/products` existe ? Comment devinera-t-il qu'il
faut envoyer un objet JSON avec un `id`, un `name` et un `price` pour créer un nouveau produit ? Le laisser lire votre
code n'est pas une solution efficace.

### L'analogie du menu de restaurant, encore et toujours

Revenons à notre stand à pizzas. Vous ne vous attendez pas à ce qu'un client devine les ingrédients de la pizza "Reine"
ou son prix. Vous lui fournissez un **menu** détaillé. Ce menu est le **contrat** : il décrit l'offre de manière claire
et sans ambiguïté.

Dans le monde des APIs, ce "menu" est défini par la spécification **OpenAPI** (anciennement connue sous le nom de
Swagger Specification). C'est un standard qui permet de décrire une API REST de manière structurée.

**Swagger UI**, quant à lui, est un outil qui prend cette description OpenAPI et génère une magnifique interface web
interactive. C'est comme transformer une liste d'ingrédients en un menu joliment illustré sur lequel on peut directement
cliquer pour commander.

### Pourquoi est-ce crucial dans les microservices ?

Dans une architecture microservices, vous n'aurez pas une seule API à documenter, mais des dizaines, voire des
centaines ! Une documentation claire, standardisée et toujours à jour n'est pas un luxe, c'est une nécessité absolue
pour :

* **La collaboration entre équipes :** L'équipe qui développe le front-end doit savoir comment appeler le
  `CatalogService` sans avoir à demander constamment.
* **La découverte de services :** Un développeur d'un autre service peut rapidement voir ce que votre service propose.
* **Les tests automatisés :** Des outils peuvent utiliser la spécification OpenAPI pour générer automatiquement des
  clients d'API ou des squelettes de tests.
* **Votre "vous" du futur :** Dans six mois, vous serez heureux d'avoir cette documentation pour vous souvenir du
  fonctionnement de votre propre API.

### Intégration de Swashbuckle dans ASP.NET Core

Heureusement, intégrer Swagger UI dans une application ASP.NET Core est incroyablement simple grâce à une bibliothèque
appelée **Swashbuckle.AspNetCore**.

<procedure title="Ajouter Swagger à votre CatalogService">

1. **Ajoutez le paquet NuGet**
   Ouvrez un terminal à la racine de votre projet `CatalogService` (`src/CatalogService`) et exécutez la commande
   suivante :

   ```bash
   dotnet add package Swashbuckle.AspNetCore
   ```

2. **Configurez les services dans `Program.cs`**
   Il faut dire à notre application de "générer" la description OpenAPI.

   ```c#
   // src/CatalogService/Program.cs

   var builder = WebApplication.CreateBuilder(args);

   // --- DEBUT DE L'AJOUT SWAGGER ---
   // Ajoute le générateur de spécification OpenAPI
   builder.Services.AddEndpointsApiExplorer();
   // Ajoute les services nécessaires à Swagger
   builder.Services.AddSwaggerGen();
   // --- FIN DE L'AJOUT SWAGGER ---

   // Si vous utilisez des Controllers, assurez-vous que cette ligne est présente
   // builder.Services.AddControllers();

   var app = builder.Build();

   // ... le reste de votre code
   ```

3. **Activez l'interface utilisateur (UI) dans `Program.cs`**
   Maintenant, il faut dire à l'application de servir l'interface web de Swagger, mais uniquement en environnement de
   développement.

   ```c#
   // src/CatalogService/Program.cs
   
   // ... (après la ligne "var app = builder.Build();")

   // --- DEBUT DE L'AJOUT SWAGGER ---
   // On active Swagger uniquement si on est en environnement de développement
   if (app.Environment.IsDevelopment())
   {
       app.UseSwagger(); // Génère le fichier swagger.json
       app.UseSwaggerUI(); // Affiche l'interface web interactive
   }
   // --- FIN DE L'AJOUT SWAGGER ---

   // ... le reste du code avec vos endpoints
   ```

   <tip>
   Le template `webapi` de `dotnet new` inclut souvent ce code par défaut. C'est une bonne pratique de vérifier qu'il est bien présent et de comprendre à quoi il sert.
   </tip>

4. **Lancez et testez !**
   Relancez votre `CatalogService` :

   ```bash
   dotnet run --project src/CatalogService/CatalogService.csproj
   ```

   Ouvrez votre navigateur et allez à l'URL : `http://localhost:5001/swagger`

   Vous devriez voir une page web magnifique qui liste tous vos endpoints (`GET /products`, `POST /products`, etc.).
   Vous pouvez déplier chaque endpoint pour voir les détails (paramètres, corps de la requête attendu, réponses
   possibles) et même **l'essayer directement depuis votre navigateur** !

</procedure>

```plantuml
@startuml
skinparam monochrome true
title "Flux de génération de la documentation Swagger"

package "Processus de Build/Démarrage" {
  [Code source de l'API] -> [Swashbuckle.AspNetCore] : Réflexion
  [Swashbuckle.AspNetCore] -> [swagger.json] : Génère
  note on link: Le "menu" au format machine
}

package "Processus d'Exécution" {
    [Navigateur du développeur] -> [Middleware Swagger UI] : Requête GET /swagger
    [Middleware Swagger UI] -> [swagger.json] : Lit
    [Navigateur du développeur] <- [Middleware Swagger UI] : Renvoie une page HTML+JS
    
    note on link
      L'interface
      interactive
    end note
}
@enduml
```

### Personnalisation de la documentation

La configuration de base est excellente, mais on peut l'améliorer en ajoutant des descriptions, des exemples, etc. On
peut le faire via des commentaires XML dans le code.

<procedure title="Activer les commentaires XML">

1. **Modifiez le fichier `.csproj`**
   Ouvrez `src/CatalogService/CatalogService.csproj` et ajoutez les lignes suivantes dans le `<PropertyGroup>` :

   ```xml
   <PropertyGroup>
       <!-- ... autres propriétés ... -->
       <GenerateDocumentationFile>true</GenerateDocumentationFile>
       <NoWarn>$(NoWarn);1591</NoWarn>
   </PropertyGroup>
   ```
    * `GenerateDocumentationFile` demande au compilateur de créer un fichier XML à partir de vos commentaires.
    * `NoWarn` désactive les avertissements pour les méthodes publiques non documentées, ce qui peut être pratique.

2. **Modifiez la configuration de `SwaggerGen` dans `Program.cs`**
   Il faut indiquer à Swagger où trouver ce fichier XML.

   ```c#
   // dans builder.Services.AddSwaggerGen();
   builder.Services.AddSwaggerGen(options =>
   {
       // Utilise la réflexion pour trouver le chemin du fichier XML
       var xmlFilename = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
       options.IncludeXmlComments(Path.Combine(AppContext.BaseDirectory, xmlFilename));
   });
   ```
   *(N'oubliez pas d'ajouter `using System.Reflection;` en haut du fichier).*

3. **Ajoutez des commentaires à votre code**
   Maintenant, vous pouvez utiliser les balises de commentaires XML (`///`) pour documenter vos endpoints.

   ```c#
   // Exemple avec une Minimal API
   
   /// <summary>
   /// Récupère la liste de tous les produits du catalogue.
   /// </summary>
   /// <returns>Une liste de produits.</returns>
   /// <response code="200">Retourne la liste des produits.</response>
   app.MapGet("/products", () => { ... });


   // Exemple avec un Controller
   
   /// <summary>
   /// Crée un nouveau produit dans le catalogue.
   /// </summary>
   /// <param name="product">Les informations du produit à créer.</param>
   /// <returns>Le produit nouvellement créé.</returns>
   /// <response code="201">Retourne le produit qui vient d'être créé.</response>
   /// <response code="400">Si les informations du produit sont invalides.</response>
   [HttpPost]
   [ProducesResponseType(StatusCodes.Status201Created)]
   [ProducesResponseType(StatusCodes.Status400BadRequest)]
   public ActionResult<Product> CreateProduct(Product product)
   { ... }
   ```

</procedure>

Relancez l'application et rafraîchissez la page Swagger. Vous verrez maintenant vos descriptions apparaître directement
dans l'interface, la rendant encore plus claire !

### Exercice 6 : Documenter tous les endpoints du CatalogService

**Votre tâche :**
En vous basant sur ce que vous venez d'apprendre :

1. Activez les commentaires XML pour le projet `CatalogService`.
2. Configurez `SwaggerGen` pour qu'il utilise ce fichier XML.
3. Ajoutez des commentaires XML (balise `<summary>` au minimum) pour **tous** les endpoints que vous avez créés dans
   l'exercice précédent (`GET /products`, `GET /products/{id}`, `POST /products`, `DELETE /products/{id}`).
4. Vérifiez le résultat dans l'interface Swagger UI.

#### Correction exercice 6 {collapsible="true"}

1. Le fichier `CatalogService.csproj` doit contenir `<GenerateDocumentationFile>true</GenerateDocumentationFile>`.
2. Le fichier `Program.cs` doit contenir la configuration de `SwaggerGen` pour inclure les commentaires XML.

   ```c#
   using System.Reflection;

   // ...
   builder.Services.AddSwaggerGen(options =>
   {
       var xmlFilename = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
       options.IncludeXmlComments(Path.Combine(AppContext.BaseDirectory, xmlFilename));
   });
   //...
   ```

3. Voici un exemple des commentaires que vous auriez pu ajouter (ici pour la version Controller, mais le principe est le
   même pour les Minimal APIs).

   ```c#
   // src/CatalogService/Controllers/ProductsController.cs
   
   [ApiController]
   [Route("api/[controller]")]
   public class ProductsController : ControllerBase
   {
       // ...
       
       /// <summary>
       /// Récupère la liste de tous les produits.
       /// </summary>
       [HttpGet]
       public ActionResult<List<Product>> GetProducts() { ... }

       /// <summary>
       /// Récupère un produit spécifique par son ID.
       /// </summary>
       /// <param name="id">L'ID du produit à récupérer.</param>
       [HttpGet("{id}")]
       public ActionResult<Product> GetProductById(int id) { ... }
       
       /// <summary>
       /// Crée un nouveau produit.
       /// </summary>
       /// <param name="product">Les données du produit à créer.</param>
       [HttpPost]
       public ActionResult<Product> CreateProduct(Product product) { ... }
       
       /// <summary>
       /// Supprime un produit par son ID.
       /// </summary>
       /// <param name="id">L'ID du produit à supprimer.</param>
       [HttpDelete("{id}")]
       public IActionResult DeleteProduct(int id) { ... }
   }
   ```

4. En lançant l'application et en accédant à `/swagger`, vous devriez voir vos résumés s'afficher pour chaque endpoint,
   rendant l'API beaucoup plus explicite.

### Conclusion de ce chapitre

Vous avez transformé votre API d'une "boîte noire" en un produit bien documenté et facile à utiliser. La documentation
n'est plus une corvée manuelle, mais une partie intégrante de votre processus de développement, générée directement à
partir de votre code. C'est une compétence essentielle pour travailler efficacement dans un écosystème de microservices.

Maintenant que nos clients savent comment appeler notre API, il est temps de nous assurer qu'ils le font correctement.
Dans le prochain chapitre, nous allons mettre en place des gardes-fous en validant les données entrantes.