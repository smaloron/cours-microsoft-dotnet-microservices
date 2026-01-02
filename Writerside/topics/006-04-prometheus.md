# Métriques avec Prometheus

Nous avons des logs pour savoir **ce qui s'est passé** et des traces pour savoir **où et pourquoi c'est lent**. Il nous
manque une dernière pièce du puzzle : les **métriques**, pour savoir **comment le système se comporte globalement et en
temps réel**.

Les métriques sont des mesures numériques agrégées et collectées à intervalles réguliers. Contrairement aux logs qui
décrivent des événements discrets, les métriques décrivent l'état et la performance du système sur la durée.

### L'analogie du tableau de bord d'une voiture

Pensez au tableau de bord de votre voiture :

* **Les logs** sont comme le journal d'entretien du garagiste. Il note chaque réparation, chaque changement d'huile.
  C'est détaillé, mais vous ne le regardez pas en conduisant.
* **Les traces** sont comme le rapport d'un expert après un long voyage, qui détaille chaque segment de route, la
  vitesse moyenne, les arrêts, etc.
* **Les métriques** sont les **cadrans sur votre tableau de bord** :
    * **Compteur (Counter) :** La **distance totale parcourue** (odomètre). C'est une valeur qui ne fait qu'augmenter.
      *Exemple en microservices : Nombre total de commandes créées.*
    * **Jauge (Gauge) :** Le **niveau d'essence actuel**. C'est une valeur qui peut monter et descendre. *Exemple :
      Nombre d'utilisateurs connectés en ce moment.*
    * **Histogramme (Histogram) :** La **répartition de vos vitesses de conduite** sur le dernier trajet. Il vous dit "
      Vous avez passé 50% du temps entre 80-90 km/h, 30% entre 40-50 km/h, etc.". *Exemple : Latence des réponses de
      l'API (combien de requêtes ont répondu en <100ms, entre 100-200ms, etc.).*

Ces métriques vous donnent une vue d'ensemble instantanée de la santé et de la performance de votre "voiture" (votre
service).

### Prometheus : Le standard de la surveillance par métriques

**Prometheus** est un système de surveillance et d'alertes open-source qui est devenu le standard de fait pour la
collecte de métriques dans les environnements cloud-native.

Son modèle de fonctionnement est différent de celui de Jaeger :

* **Pull vs. Push :** Jaeger (pour les traces) fonctionne en mode "push". Les applications envoient activement leurs
  traces à Jaeger. Prometheus, lui, fonctionne en mode **"pull"** (tirer).
    1. Chaque application expose un endpoint HTTP (généralement `/metrics`) qui affiche l'état actuel de toutes ses
       métriques dans un format texte simple.
    2. Le serveur Prometheus est configuré pour "scraper" (interroger) cet endpoint à intervalles réguliers (ex: toutes
       les 15 secondes) et stocker les valeurs.
* **Time-Series Database (TSDB) :** Prometheus stocke ces données dans une base de données optimisée pour les séries
  temporelles, ce qui rend les requêtes sur des périodes de temps très efficaces.
* **PromQL :** Il dispose d'un langage de requête puissant, PromQL, pour interroger, agréger et analyser ces métriques.
* **Alerting :** Il intègre un module d'alertes (`Alertmanager`) qui peut vous notifier (par email, Slack, etc.) si une
  métrique dépasse un certain seuil (ex: "le taux d'erreur de l'API est supérieur à 5% depuis 10 minutes").

### Implémentation avec OpenTelemetry

Une fois de plus, OpenTelemetry nous simplifie la vie. Il peut collecter des métriques standards et les exposer dans un
format que Prometheus peut comprendre.

<procedure title="Exposer des métriques pour Prometheus">

1. **Lancez Prometheus avec Docker**
   D'abord, il nous faut un fichier de configuration pour dire à Prometheus quels services il doit surveiller. Créez un
   fichier `prometheus.yml` à la racine de votre projet :
   ```yaml
   global:
     scrape_interval: 15s # Scrape toutes les 15 secondes

   scrape_configs:
     - job_name: 'microservices'
       static_configs:
         - targets: ['host.docker.internal:5001', 'host.docker.internal:5002']
           # host.docker.internal est une astuce Docker pour que le conteneur
           # puisse atteindre les services qui tournent sur la machine hôte.
   ```
   Maintenant, lancez Prometheus en lui fournissant ce fichier :
   ```bash
   # Assurez-vous d'être dans le dossier où se trouve prometheus.yml
   docker run -d --name prometheus -p 9090:9090 \
     -v ./prometheus.yml:/etc/prometheus/prometheus.yml \
     prom/prometheus
   ```
    * `-p 9090:9090` mappe le port de l'interface web de Prometheus.
    * `-v ...` monte notre fichier de configuration à l'intérieur du conteneur.

2. **Installez les paquets NuGet OTel pour les métriques**
   Dans **chaque service** (`CatalogService`, `OrderService`) :
   ```bash
   # Exporter au format Prometheus
   dotnet add package OpenTelemetry.Exporter.Prometheus.AspNetCore
   # Instrumentation automatique pour les métriques .NET et ASP.NET Core
   dotnet add package OpenTelemetry.Instrumentation.AspNetCore
   dotnet add package OpenTelemetry.Instrumentation.Runtime
   ```

3. **Configurez OpenTelemetry pour les métriques dans `Program.cs`**
   Ajoutez la section `WithMetrics` à votre configuration OpenTelemetry existante.

   ```c#
   // Dans Program.cs de chaque service
   using OpenTelemetry.Metrics;
   
   // ...
   
   builder.Services.AddOpenTelemetry()
       .ConfigureResource(...) // <- Configuration existante
       .WithTracing(...)      // <- Configuration existante
       // --- DEBUT CONFIGURATION METRIQUES ---
       .WithMetrics(metrics => metrics
           .AddAspNetCoreInstrumentation()
           .AddRuntimeInstrumentation() // Métriques sur le runtime .NET (GC, etc.)
           .AddPrometheusExporter());   // Expose le endpoint /metrics
   // --- FIN CONFIGURATION METRIQUES ---

   var app = builder.Build();

   // ...
   // Ajoute le middleware qui expose le endpoint /metrics
   app.MapPrometheusScrapingEndpoint();
   
   app.Run();
   ```

</procedure>

### Tester la collecte de métriques

1. Lancez `CatalogService`, `OrderService` et Prometheus.
2. Dans votre navigateur, allez sur `http://localhost:5001/metrics`. Vous verrez un grand nombre de métriques
   textuelles. C'est ce que Prometheus va lire.
3. Ouvrez l'interface web de Prometheus : `http://localhost:9090`.
4. Allez dans le menu "Status" -> "Targets". Vous devriez voir vos deux services (`localhost:5001` et `localhost:5002`)
   avec un état "UP".
5. Retournez à la page "Graph". Dans la barre d'expression, commencez à taper `http_server`. Prometheus vous proposera
   des métriques comme `http_server_request_duration_seconds_count` (un compteur du nombre total de requêtes HTTP
   reçues). Sélectionnez-la et cliquez sur "Execute".
6. Générez du trafic en appelant vos APIs avec Postman.
7. Rafraîchissez le graphique dans Prometheus. Vous verrez la valeur de la métrique augmenter !

### Exercice 20 : Créer une métrique personnalisée

Les métriques automatiques sont excellentes. Mais la vraie puissance vient des métriques métier personnalisées.

**Votre tâche :**
Dans le `OrderService`, nous voulons créer un **compteur** pour le nombre total de commandes créées.

1. Dans `Program.cs`, ajoutez l'instrumentation personnalisée : `.AddMeter(serviceName)`.
2. Injectez `IMeterFactory` dans votre `OrdersController`.
3. Dans le constructeur, créez un `Meter` et un `Counter<int>` nommé `orders.created.count`.
4. Dans la méthode `CreateOrder`, juste avant de retourner `Ok`, incrémentez le compteur :
   `_ordersCreatedCounter.Add(1);`.
5. Générez quelques commandes avec Postman, puis recherchez et affichez votre nouvelle métrique
   `orders_created_count_total` dans Prometheus.

#### Correction exercice 20 {collapsible="true"}

1. **Configuration dans `Program.cs` de `OrderService`**
   ```c#
   // ...
   .WithMetrics(metrics => metrics
       .AddAspNetCoreInstrumentation()
       .AddRuntimeInstrumentation()
       .AddMeter(serviceName) // Ajoute la source de métriques personnalisées
       .AddPrometheusExporter());
   // ...
   ```

2. **Modification du `OrdersController`**
   ```c#
   // src/OrderService/Controllers/OrdersController.cs
   using System.Diagnostics.Metrics;

   public class OrdersController : ControllerBase
   {
       // ... autres injections
       private readonly Counter<int> _ordersCreatedCounter;

       public OrdersController(..., IMeterFactory meterFactory)
       {
           // ...
           var meter = meterFactory.Create("OrderService.Api");
           _ordersCreatedCounter = meter.CreateCounter<int>("orders.created.count");
       }
   
       [HttpPost]
       public async Task<IActionResult> CreateOrder(CreateOrderRequest request)
       {
           // ... toute la logique de vérification ...
           
           var orderId = Guid.NewGuid();
           _logger.LogInformation(...);

           // Incrémente notre compteur personnalisé
           _ordersCreatedCounter.Add(1);

           return Ok(new { OrderId = orderId });
       }
   }
   ```
   Après avoir créé quelques commandes, la requête `orders_created_count_total` dans Prometheus affichera le nombre
   total de commandes que vous avez créées. Vous pouvez maintenant créer des graphiques et des alertes basés sur votre
   logique métier !

### Conclusion de ce chapitre et du module

Vous avez complété votre salle de contrôle ! L'observabilité n'est plus un mystère pour vous. Vous savez comment :

* Vérifier si un service est en vie et prêt avec les **Health Checks**.
* Enregistrer des journaux de bord détaillés et exploitables avec le **Logging Structuré**.
* Suivre le parcours de chaque pièce à travers l'usine avec le **Traçage Distribué**.
* Et surveiller les performances globales avec les **Métriques**.

Ces quatre piliers, lorsqu'ils sont utilisés ensemble, vous donnent une compréhension profonde et complète de votre
système distribué. Ils sont indispensables pour opérer, déboguer et maintenir une architecture microservices en
production. Le TP qui suit vous permettra de mettre en place tous ces éléments sur vos services.