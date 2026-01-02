# Logging Structuré avec Serilog

Tout développeur connaît l'instruction `Console.WriteLine("La valeur de X est : " + x)`. C'est utile pour un débogage
rapide, mais dans un système de production complexe avec des dizaines de services générant des milliers de lignes de
logs par minute, cette approche est inutilisable. Comment chercher un message spécifique ? Comment filtrer les logs pour
un client particulier ? C'est comme chercher une aiguille dans une botte de foin.

### L'analogie du rapport de police

Imaginez deux manières de rédiger un rapport d'incident :

1. **Le Log non structuré :** C'est un long paragraphe de texte libre. "Aujourd'hui, vers 15h, une voiture bleue a
   percuté un lampadaire sur la grande avenue. Le conducteur, M. Dupont, allait vite. C'était assez spectaculaire. La
   plaque était peut-être 123-ABC." C'est difficile à analyser par une machine. Pour trouver tous les accidents
   impliquant une voiture bleue, il faut lire tous les rapports.
2. **Le Log structuré :** C'est un formulaire avec des champs bien définis.
    * `Timestamp`: `2023-10-27T15:02:45`
    * `EventType`: `Accident`
    * `Location`: `Grande Avenue`
    * `Vehicles`: `[{ "Color": "Blue", "LicensePlate": "123-ABC-75" }]`
    * `Driver`: `{ "Name": "Dupont" }`
    * `Severity`: `Moderate`

Avec ce format, il devient trivial de poser des questions complexes : "Montre-moi tous les accidents de `Severity: High`
impliquant un véhicule de `Color: Blue` à `Location: Grande Avenue` durant le dernier mois." Une machine peut analyser
ces données, créer des graphiques et des alertes.

Le **logging structuré** consiste à écrire des logs non pas comme des chaînes de texte, mais comme des événements riches
avec des paires clé-valeur (souvent au format JSON).

### Pourquoi le logging structuré est-il crucial pour les microservices ?

* **Filtrage et recherche puissants :** Vous pouvez facilement filtrer les logs par `UserId`, `OrderId`, `MachineName`,
  ou toute autre propriété métier que vous ajoutez à vos logs.
* **Corrélation :** Comme nous le verrons plus tard, si chaque log à travers tous les services contient un `TraceId`
  unique pour une même requête utilisateur, vous pouvez reconstruire tout le parcours de cette requête en une seule
  recherche.
* **Analyse et tableaux de bord :** Les logs structurés peuvent être envoyés à des systèmes de centralisation de logs (
  comme **Seq**, ELK Stack, Splunk, Datadog) qui peuvent les parser, les indexer et vous permettre de créer des
  graphiques et des alertes (ex: "Alerte-moi si le nombre d'événements `EventType: PaymentFailed` dépasse 10 par
  minute").

### Serilog : La référence du logging structuré en .NET

**Serilog** est une bibliothèque de logging pour .NET qui excelle dans la création de logs structurés. Sa philosophie
est de séparer l'instrumentation de votre code (comment vous écrivez les logs) de la destination de ces logs (les "
Sinks").

<procedure title="Intégrer Serilog dans le CatalogService">

1. **Installez les paquets NuGet**
   Nous allons installer Serilog, son intégration avec ASP.NET Core, et deux "sinks" : un pour la console (formaté pour
   le développement) et un pour les fichiers.
   ```bash
   dotnet add package Serilog.AspNetCore
   dotnet add package Serilog.Sinks.Console
   dotnet add package Serilog.Sinks.File
   ```

2. **Configurez Serilog dans `Program.cs`**
   La configuration de Serilog se fait tout au début du processus de démarrage de l'application.

   ```c#
   // src/CatalogService/Program.cs
   using Serilog;

   // --- DEBUT CONFIGURATION SERILOG ---
   // Configure le logger Serilog en lisant la configuration depuis appsettings.json
   // et en écrivant dans la console et un fichier.
   Log.Logger = new LoggerConfiguration()
       .ReadFrom.Configuration(builder.Configuration) // Permet de configurer depuis appsettings
       .Enrich.FromLogContext()
       .WriteTo.Console()
       .CreateBootstrapLogger();

   // Remplace le logger par défaut de .NET par Serilog.
   builder.Host.UseSerilog((context, services, configuration) => configuration
       .ReadFrom.Configuration(context.Configuration)
       .ReadFrom.Services(services)
       .Enrich.FromLogContext());
   // --- FIN CONFIGURATION SERILOG ---
   
   var builder = WebApplication.CreateBuilder(args);
   // ...
   ```

   <note>
   On configure Serilog en deux temps : une première fois avant `CreateBuilder` pour pouvoir logger les erreurs de démarrage, puis une deuxième fois avec `UseSerilog` pour une configuration complète qui peut utiliser l'injection de dépendances.
   </note>

3. **Utilisez le logger dans votre code**
   Injectez `ILogger<T>` dans vos classes (comme les controllers) et utilisez-le.

   ```c#
   // src/CatalogService/Controllers/ProductsController.cs
   
   public class ProductsController : ControllerBase
   {
       private readonly CatalogDbContext _context;
       private readonly ILogger<ProductsController> _logger; // Injection

       public ProductsController(CatalogDbContext context, ILogger<ProductsController> logger)
       {
           _context = context;
           _logger = logger;
       }

       [HttpGet("{id}")]
       public async Task<ActionResult<Product>> GetProductById(int id)
       {
           // Exemple de log structuré
           _logger.LogInformation("Recherche du produit avec l'ID {ProductId}", id);
           
           var product = await _context.Products.FindAsync(id);

           if (product == null)
           {
               _logger.LogWarning("Produit avec l'ID {ProductId} non trouvé", id);
               return NotFound();
           }

           _logger.LogInformation("Produit {ProductId} trouvé : {ProductName}", id, product.Name);
           return Ok(product);
       }
   }
   ```
   Remarquez la syntaxe `"{ProductId}"`. Serilog ne fait pas une simple interpolation de chaîne. Il capture le nom
   `ProductId` et la valeur `id` comme des propriétés structurées.

</procedure>

Quand vous lancez l'application, la sortie console sera joliment colorée et formatée. Si vous configurez un sink JSON,
le log ressemblera à ceci :

```json
{
  "Timestamp": "2023-10-27T12:34:56.789Z",
  "Level": "Information",
  "MessageTemplate": "Produit {ProductId} trouvé : {ProductName}",
  "Properties": {
    "ProductId": 2,
    "ProductName": "Casque Audio Bluetooth"
  }
}
```

C'est ce format qui est incroyablement puissant pour l'analyse.

### Correlation ID : Le fil d'Ariane

Comment relier les logs d'une même requête qui traverse plusieurs services ? En utilisant un **Correlation ID**. C'est
un identifiant unique (un GUID) généré au tout début de la requête (souvent par l'API Gateway ou le premier service
touché) et qui est ensuite **propagé** dans les en-têtes HTTP à tous les appels en aval.

Chaque service doit alors enrichir **tous ses logs** avec ce Correlation ID. Ainsi, pour déboguer une requête, il suffit
de chercher ce `CorrelationId` dans votre système de logs centralisé pour voir instantanément tous les logs de tous les
services liés à cette unique opération.

Nous verrons dans le prochain chapitre comment **OpenTelemetry** gère cette propagation de contexte de manière
quasi-automatique.

### Exercice 18 : Logger la création de commande

**Votre tâche :**

1. Intégrez Serilog dans le projet `OrderService` (console sink suffit).
2. Injectez `ILogger<OrdersController>` dans `OrdersController`.
3. Dans la méthode `CreateOrder`, ajoutez des logs structurés pour tracer les étapes importantes :
    * Un log d'information au début de la méthode, qui inclut le `CustomerId`.
    * Un log d'information pour chaque `ProductId` et `Quantity` que vous vérifiez.
    * Un log d'information à la fin, qui inclut le nouvel `OrderId` qui a été généré.
    * Si un produit n'est pas trouvé ou si le stock est insuffisant, loguez un avertissement (`LogWarning`) avec les
      détails pertinents.

#### Correction exercice 18 {collapsible="true"}

1. **Installation et configuration de Serilog dans `OrderService`** :
   Le processus est identique à celui du `CatalogService` (installation des paquets NuGet, configuration dans
   `Program.cs`).

2. **`OrdersController.cs` modifié** :
   ```c#
   // src/OrderService/Controllers/OrdersController.cs
   
   [ApiController]
   [Route("api/[controller]")]
   public class OrdersController : ControllerBase
   {
       private readonly ILogger<OrdersController> _logger;
       private readonly CatalogServiceClient _catalogServiceClient;
   
       public OrdersController(ILogger<OrdersController> logger, CatalogServiceClient catalogServiceClient)
       {
           _logger = logger;
           _catalogServiceClient = catalogServiceClient;
       }
   
       [HttpPost]
       public async Task<IActionResult> CreateOrder(CreateOrderRequest request)
       {
           _logger.LogInformation("Début de la création de commande pour le client {CustomerId}", request.CustomerId);
           
           if (request.Items == null || !request.Items.Any())
           {
               _logger.LogWarning("Tentative de création de commande sans articles pour le client {CustomerId}", request.CustomerId);
               return BadRequest("La commande doit contenir au moins un article.");
           }
   
           foreach (var item in request.Items)
           {
               _logger.LogInformation("Vérification du produit {ProductId} en quantité {Quantity}", item.ProductId, item.Quantity);
               
               var product = await _catalogServiceClient.GetProductByIdAsync(item.ProductId);
   
               if (product == null)
               {
                   _logger.LogWarning("Produit {ProductId} non trouvé dans le catalogue.", item.ProductId);
                   return BadRequest($"Le produit avec l'ID {item.ProductId} n'existe pas.");
               }
   
               if (product.Stock < item.Quantity)
               {
                   _logger.LogWarning("Stock insuffisant pour le produit {ProductId}. Demandé: {Quantity}, Disponible: {Stock}", 
                       item.ProductId, item.Quantity, product.Stock);
                   return BadRequest($"Stock insuffisant pour le produit '{product.Name}'.");
               }
           }
           
           var orderId = Guid.NewGuid();
           _logger.LogInformation("Commande {OrderId} créée avec succès pour le client {CustomerId}", orderId, request.CustomerId);
   
           return Ok(new { OrderId = orderId });
       }
   }
   ```
   En exécutant une requête, vous verrez ces logs détaillés et structurés dans la console de votre `OrderService`, prêts
   à être analysés.

### Conclusion de ce chapitre

Vous avez remplacé des `Console.WriteLine` par un système de logging professionnel. Le logging structuré est la pierre
angulaire de l'observabilité. Il transforme vos logs d'un simple texte en une source de données riche et interrogeable,
indispensable pour comprendre le comportement de vos systèmes distribués.

Mais les logs, même corrélés, ne nous donnent pas une vue d'ensemble du timing et des dépendances. Pour cela, nous avons
besoin du troisième pilier : le traçage distribué.