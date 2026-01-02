# Traces Distribuées avec OpenTelemetry et Jaeger

Nous avons maintenant des logs structurés. Si nous y ajoutons un `CorrelationId`, nous pouvons rechercher tous les logs
liés à une seule requête. C'est déjà très puissant, mais cela ne nous dit pas tout. Par exemple :

* Combien de temps a pris la requête globale ?
* Combien de temps a été passé dans le `OrderService` ?
* Combien de temps l'appel HTTP vers le `CatalogService` a-t-il pris ?
* Le `CatalogService` a-t-il lui-même appelé un autre service ?

Répondre à ces questions en se basant uniquement sur les timestamps des logs est fastidieux et imprécis. Nous avons
besoin d'un outil spécialisé : le **traçage distribué**.

### L'analogie du colis postal suivi

Imaginez que vous envoyiez un colis à l'autre bout du monde.

* **Les logs :** Chaque centre de tri sur le chemin écrit dans son propre journal "Colis #XYZ reçu à 10h05", "Colis #XYZ
  parti à 11h20". C'est utile, mais il faut rassembler tous les journaux pour reconstituer le trajet.
* **Le traçage distribué :** C'est le **système de suivi en ligne** que vous utilisez. Le colis a un **`TraceId`**
  unique (le numéro de suivi). Chaque étape de son parcours est un **`Span`** (un segment) : "Prise en charge par le
  transporteur local", "Transit par le hub international", "Passage en douane", "Livraison finale".
  Le système de suivi vous présente une vue unifiée et visuelle de tout le parcours (la **Trace**) :

```
|-------------------------- Trace (Durée totale: 3 jours) ---------------------------|
|-- Span A: Prise en charge (2h) --|
    |-- Span B: Hub international (1 jour) --|
        |-- Span C: Douane (1.5 jours) --| <-- Ah ! C'est là que ça a bloqué !
            |-- Span D: Livraison (4h) --|
```

Cette visualisation vous permet d'identifier immédiatement les goulots d'étranglement.

### OpenTelemetry : Le standard de l'industrie

Pendant des années, plusieurs standards de télémétrie (logs, traces, métriques) ont coexisté (OpenTracing, OpenCensus).
**OpenTelemetry (OTel)** est né de la fusion de ces projets pour devenir LE standard unifié pour l'instrumentation de
vos applications.

OpenTelemetry est une spécification ET un ensemble de bibliothèques qui permettent de :

1. **Instrumenter** votre code pour générer des données de télémétrie (principalement des traces et des métriques).
2. **Collecter** ces données.
3. **Exporter** ces données vers le "backend" de votre choix (Jaeger, Prometheus, Datadog, etc.).

L'avantage est que vous instrumentez votre code une seule fois avec OTel, et vous pouvez changer de backend de
visualisation plus tard sans modifier votre application.

### Jaeger : La visualisation de vos traces

**Jaeger** est un système de traçage distribué open-source (créé par Uber et maintenant un projet de la CNCF) qui permet
de stocker, rechercher et visualiser vos traces. C'est l'interface web qui vous affichera de beaux diagrammes de Gantt
de vos requêtes.

### Implémentation dans nos services

Grâce à la magie des bibliothèques d'instrumentation automatique d'OpenTelemetry pour ASP.NET Core, la mise en place est
étonnamment simple. OTel va "patcher" automatiquement les bibliothèques courantes (`HttpClient`, `EF Core`, etc.) pour
qu'elles génèrent des spans sans que vous ayez à écrire beaucoup de code.

<procedure title="Ajouter OpenTelemetry à nos services">

1. **Lancez Jaeger avec Docker**
   Comme pour RabbitMQ, Docker est notre ami.
   ```bash
   docker run -d --name jaeger \
     -e COLLECTOR_ZIPKIN_HOST_PORT=:9411 \
     -p 6831:6831/udp \
     -p 16686:16686 \
     jaeger-all-in-one:latest
   ```
    * `-p 16686:16686` mappe le port de l'interface web de Jaeger.

2. **Installez les paquets NuGet OpenTelemetry**
   Vous devez faire cela dans **tous vos services** (`CatalogService`, `OrderService`, etc.).
   ```bash
   # Paquet principal
   dotnet add package OpenTelemetry.Extensions.Hosting
   # Exporter pour Jaeger
   dotnet add package OpenTelemetry.Exporter.Jaeger
   # Instrumentation automatique pour ASP.NET Core et HttpClient
   dotnet add package OpenTelemetry.Instrumentation.AspNetCore
   dotnet add package OpenTelemetry.Instrumentation.Http
   ```

3. **Configurez OpenTelemetry dans `Program.cs`**
   Encore une fois, cette configuration doit être ajoutée à **tous vos services**.

   ```c#
   // Dans Program.cs de chaque service
   using OpenTelemetry.Resources;
   using OpenTelemetry.Trace;

   var builder = WebApplication.CreateBuilder(args);

   // --- DEBUT CONFIGURATION OPENTELEMETRY ---
   // Définit un nom de service pour identifier les traces provenant de ce service
   var serviceName = "CatalogService"; // Changez ceci pour chaque service !
   var serviceVersion = "1.0.0";

   builder.Services.AddOpenTelemetry()
       .ConfigureResource(resource => resource
           .AddService(serviceName: serviceName, serviceVersion: serviceVersion))
       .WithTracing(tracing => tracing
           .AddAspNetCoreInstrumentation() // Instrumentation auto pour ASP.NET Core (requêtes entrantes)
           .AddHttpClientInstrumentation()   // Instrumentation auto pour HttpClient (requêtes sortantes)
           .AddSource(serviceName)
           .AddJaegerExporter(options =>
           {
               options.AgentHost = "localhost";
               options.AgentPort = 6831;
           }));
   // --- FIN CONFIGURATION OPENTELEMETRY ---
   
   // ... reste de Program.cs
   ```
   Cette configuration minimale suffit pour commencer. OTel va automatiquement :
    * Créer un `span` pour chaque requête HTTP entrante.
    * Créer un `span` pour chaque requête HTTP sortante faite avec `HttpClient`.
    * **Propager le contexte de trace** (le `TraceId`) dans les en-têtes HTTP (`traceparent`) entre les services.

</procedure>

### Tester le traçage distribué

1. Assurez-vous que Jaeger, `CatalogService` et `OrderService` sont tous en cours d'exécution.
2. Faites un appel `POST` à `http://localhost:5002/api/orders` (votre `OrderService`).
3. Ouvrez l'interface web de Jaeger : `http://localhost:16686`.
4. Dans le menu déroulant "Service", sélectionnez `OrderService` et cliquez sur "Find Traces".
5. Vous devriez voir une trace apparaître. Cliquez dessus.
6. **Magie !** Vous verrez un diagramme de Gantt montrant :
    * Un `span` parent pour la requête `POST /api/orders` dans le `OrderService`.
    * Un `span` enfant pour la requête `GET /api/products/{id}` faite par `HttpClient` depuis le `OrderService`.
    * Un autre `span` (faisant partie de la même trace) pour la requête `GET /api/products/{id}` reçue par le
      `CatalogService`.

Vous pouvez voir précisément combien de temps chaque étape a pris.

### Exercice 19 : Ajouter un Span personnalisé

L'instrumentation automatique est excellente, mais parfois on veut tracer une opération métier spécifique qui ne
correspond pas à un appel HTTP ou à une requête de base de données.

**Votre tâche :**

1. Dans `OrderService`, injectez un `ActivitySource` (la classe d'OTel pour créer des spans) dans votre
   `OrdersController`.
2. À l'intérieur de la méthode `CreateOrder`, créez un `span` personnalisé qui englobe la boucle `foreach` où vous
   vérifiez les produits. Nommez ce span "Vérification des produits".
    * **Indice :**
      ```c#
      // Injecter via le constructeur
      private readonly ActivitySource _activitySource;
      public OrdersController(ActivitySource activitySource, ...) {
          _activitySource = activitySource;
      }

      // Utiliser dans la méthode
      using (var activity = _activitySource.StartActivity("Nom du Span"))
      {
          // ... le code que vous voulez tracer ...
          activity?.SetTag("nombre.articles", request.Items.Count); // Ajouter des métadonnées
      }
      ```
3. Refaites un appel à l'API et retrouvez la trace dans Jaeger. Vous devriez maintenant voir votre span personnalisé
   apparaître comme un enfant du span principal, vous donnant une mesure précise du temps passé uniquement dans la
   boucle de vérification.

#### Correction exercice 19 {collapsible="true"}

1. **Configuration dans `Program.cs` de `OrderService`**
   Il faut d'abord enregistrer un `ActivitySource` dans le conteneur de DI.
   ```c#
   // Dans Program.cs, après la configuration d'OpenTelemetry
   var serviceName = "OrderService";
   var serviceVersion = "1.0.0";
   
   // ...
   // Enregistre un ActivitySource singleton pour notre service
   builder.Services.AddSingleton(new ActivitySource(serviceName));
   // ...
   ```

2. **Modification du `OrdersController`**
   ```c#
   // src/OrderService/Controllers/OrdersController.cs
   using System.Diagnostics; // Namespace requis pour ActivitySource

   public class OrdersController : ControllerBase
   {
       private readonly ILogger<OrdersController> _logger;
       private readonly CatalogServiceClient _catalogServiceClient;
       private readonly ActivitySource _activitySource; // 1. Déclarer

       // 2. Injecter
       public OrdersController(..., ActivitySource activitySource) 
       {
           // ...
           _activitySource = activitySource;
       }

       [HttpPost]
       public async Task<IActionResult> CreateOrder(CreateOrderRequest request)
       {
           // ... log du début
   
           // 3. Créer le span personnalisé
           using (var activity = _activitySource.StartActivity("Vérification des produits"))
           {
               activity?.SetTag("order.items.count", request.Items.Count);

               foreach (var item in request.Items)
               {
                   // ... logique de vérification
               }
           }
           
           // ... reste de la méthode
       }
   }
   ```
   En rafraîchissant Jaeger après un nouvel appel, vous verrez ce nouveau span apparaître, ce qui vous permet d'affiner
   votre analyse de performance.

### Conclusion de ce chapitre

Le traçage distribué est un super-pouvoir pour le débogage et l'optimisation des performances dans les microservices. Il
transforme le chaos d'un système distribué en une histoire claire et visuelle. Avec OpenTelemetry, l'instrumentation de
base est devenue incroyablement simple et vous offre une visibilité immense pour un effort minimal.

Nous avons vu l'état de santé, les journaux de bord et le suivi des pièces. Il nous manque un dernier élément dans notre
salle de contrôle : les compteurs de performance en temps réel. C'est le rôle des métriques, que nous aborderons dans le
dernier chapitre de ce module.