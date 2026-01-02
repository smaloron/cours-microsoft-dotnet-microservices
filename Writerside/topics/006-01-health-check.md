# Health Checks (Liveness/Readiness)

Avant de plonger dans des outils complexes, posons-nous la question la plus basique : **mon service est-il en vie et
prêt à travailler ?** C'est le rôle des "Health Checks" (bilans de santé). Un Health Check est un endpoint d'API
spécial (généralement `/health`) que des systèmes externes peuvent appeler pour vérifier l'état du service.

### L'analogie du contrôle médical

Imaginez que vous êtes le médecin d'une équipe de sportifs avant une grande compétition. Vous devez évaluer leur état.

1. **Le test "Est-il conscient ?" (Liveness Probe) :** Vous vous approchez d'un athlète et lui demandez "Pouvez-vous me
   répondre ?". S'il répond, même groggy, il est "vivant". Il ne s'est pas évanoui. C'est un test très basique. Dans le
   monde des microservices, un test de "Liveness" vérifie simplement si le processus de l'application est en cours d'
   exécution et n'est pas bloqué (deadlocked). Si ce test échoue, cela signifie que le service est dans un état
   irrécupérable et doit être redémarré.

2. **Le test "Est-il prêt à jouer ?" (Readiness Probe) :** Juste parce que l'athlète est conscient ne signifie pas qu'il
   est prêt à courir un marathon. Il est peut-être en train de s'échauffer, ou il a une légère blessure. Vous lui faites
   donc passer des tests plus approfondis : "Pouvez-vous courir un sprint ?", "Votre rythme cardiaque est-il stable ?".
   Ce n'est que s'il réussit tous ces tests qu'il est "prêt" à recevoir la pression de la compétition. Un test de "
   Readiness" vérifie que le service est non seulement en vie, mais que ses dépendances critiques (base de données,
   autres services) sont également accessibles et qu'il est prêt à accepter du trafic. Si ce test échoue, le service ne
   doit pas être redémarré, mais simplement mis "hors-jeu" temporairement (on arrête de lui envoyer du trafic) jusqu'à
   ce qu'il soit à nouveau prêt.

### Qui utilise ces Health Checks ?

Principalement les **orchestrateurs de conteneurs** comme Kubernetes (même si nous ne l'étudions pas, le principe est le
même) ou les **load balancers** (répartiteurs de charge).

* L'orchestrateur appelle régulièrement le endpoint de **Liveness** (`/health/live`). S'il ne répond pas après plusieurs
  tentatives, il conclut que le conteneur est "mort" et le redémarre.
* Le load balancer appelle le endpoint de **Readiness** (`/health/ready`). S'il répond par un échec, il arrête de lui
  envoyer de nouvelles requêtes utilisateur et les redirige vers d'autres instances saines du service, le temps que le
  service en difficulté se rétablisse.

### Implémentation dans ASP.NET Core

ASP.NET Core dispose d'un framework intégré pour les Health Checks qui est extrêmement facile à utiliser.

<procedure title="Ajouter des Health Checks au CatalogService">

1. **Installez le paquet NuGet pour l'interface utilisateur (optionnel mais pratique)**
   Pour avoir une belle vue d'ensemble de l'état de santé de vos services, vous pouvez installer un paquet qui fournit
   une interface web.
   ```bash
   dotnet add package AspNetCore.HealthChecks.UI.Client
   ```

2. **Configurez les Health Checks dans `Program.cs`**
   Nous allons définir deux endpoints : un pour la Liveness et un pour la Readiness.

   ```c#
   // src/CatalogService/Program.cs
   using HealthChecks.UI.Client;
   using Microsoft.AspNetCore.Diagnostics.HealthChecks;

   var builder = WebApplication.CreateBuilder(args);
   
   // ... autres services (DbContext, etc.) ...

   // --- DEBUT CONFIGURATION HEALTH CHECKS ---
   builder.Services.AddHealthChecks()
       // Ajoute un bilan de santé pour notre base de données SQLite
       .AddSqlite(builder.Configuration.GetConnectionString("DefaultConnection")!, 
                  name: "database", 
                  tags: new[] { "ready" }); // On tague ce test comme "ready"

   var app = builder.Build();

   // ... autres configurations ...

   // Mappe les endpoints de Health Checks
   app.MapHealthChecks("/health/live", new HealthCheckOptions
   {
       // On exclut les tests tagués "ready" pour le test de liveness.
       // Un service peut être "vivant" même si sa DB est en panne.
       Predicate = (check) => !check.Tags.Contains("ready"),
       ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
   });
   
   app.MapHealthChecks("/health/ready", new HealthCheckOptions
   {
       // Le test de readiness inclut tous les tests.
       ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
   });
   // --- FIN CONFIGURATION HEALTH CHECKS ---
   
   app.Run();
   ```

3. **Testez les endpoints**
    * Lancez votre `CatalogService`.
    * Naviguez vers `http://localhost:5001/health/live`. Vous devriez voir une réponse `Healthy`. C'est normal, car nous
      n'avons pas de test de liveness spécifique. Par défaut, si l'application répond, elle est considérée comme
      vivante.
    * Naviguez vers `http://localhost:5001/health/ready`. Vous devriez voir une réponse JSON détaillée indiquant que le
      service et sa dépendance "database" sont `Healthy`.
    * **Simulez une panne :** Arrêtez votre application, renommez ou supprimez votre fichier `catalog.db`, puis relancez
      l'application.
    * Rafraîchissez `http://localhost:5001/health/ready`. La réponse devrait maintenant être `Unhealthy`, avec un détail
      indiquant que la connexion à la base de données a échoué.
    * Rafraîchissez `http://localhost:5001/health/live`. La réponse devrait toujours être `Healthy`, car l'application
      elle-même fonctionne, même si elle n'est pas "prête" à servir des requêtes.

</procedure>

### Ajouter des bilans de santé pour d'autres dépendances

L'écosystème des Health Checks est très riche. Il existe des paquets NuGet pour vérifier l'état de presque tout :

* Autres bases de données (`.AddSqlServer()`, `.AddNpgSql()`, `.AddMongoDb()`)
* RabbitMQ (`.AddRabbitMQ()`)
* Autres APIs (`.AddUrlGroup(new Uri(...))`)
* Redis, Elasticsearch, etc.

Chaque bilan de santé que vous ajoutez à la sonde de **Readiness** renforce la robustesse de votre système en empêchant
que du trafic ne soit envoyé à un service dont les dépendances critiques sont en panne.

### Exercice 17 (Erratum : devrait être exercice 17, mais numérotation continue)

**Votre tâche :**
Dans le `OrderService`, vous devez implémenter des Health Checks. Le `OrderService` dépend du `CatalogService` (il
l'appelle via HTTP).

1. Ajoutez le framework de Health Checks au `OrderService`.
2. Créez un endpoint `/health/live` (Liveness) qui n'effectue aucune vérification particulière.
3. Créez un endpoint `/health/ready` (Readiness) qui contient un bilan de santé vérifiant que le `CatalogService` est
   accessible.
    * **Indice :** Utilisez le paquet `AspNetCore.HealthChecks.Uris` et la méthode `.AddUrlGroup()` pour vérifier l'état
      de l'endpoint `/health/live` du `CatalogService` (`http://localhost:5001/health/live`).
4. Testez le comportement :
    * Quand les deux services tournent, `/health/ready` de `OrderService` doit être `Healthy`.
    * Quand vous arrêtez le `CatalogService`, `/health/ready` de `OrderService` doit devenir `Unhealthy`.

#### Correction exercice 17 {collapsible="true"}

1. **Installation des paquets dans `OrderService`**
   ```bash
   dotnet add package AspNetCore.HealthChecks.UI.Client
   dotnet add package AspNetCore.HealthChecks.Uris
   ```

2. **Configuration dans `Program.cs` de `OrderService`**
   ```c#
   using HealthChecks.UI.Client;
   using Microsoft.AspNetCore.Diagnostics.HealthChecks;

   var builder = WebApplication.CreateBuilder(args);
   
   // ... autres services ...
   
   builder.Services.AddHealthChecks()
       .AddUrlGroup(
           new Uri("http://localhost:5001/health/live"), // URL à vérifier
           name: "catalog-service",                      // Nom du bilan de santé
           tags: new[] { "ready" }                       // Tag pour la sonde de readiness
       );

   var app = builder.Build();

   // ...

   app.MapHealthChecks("/health/live", new HealthCheckOptions
   {
       Predicate = (check) => !check.Tags.Contains("ready"),
       ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
   });
   
   app.MapHealthChecks("/health/ready", new HealthCheckOptions
   {
       ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
   });
   
   // ...
   ```

3. **Tests**
    * Lancez `CatalogService` et `OrderService`. Accédez à `http://localhost:5002/health/ready`. Le statut global doit
      être `Healthy`, et le bilan de santé "catalog-service" aussi.
    * Arrêtez le `CatalogService`.
    * Rafraîchissez `http://localhost:5002/health/ready`. Le statut global doit passer à `Unhealthy`, et le détail du
      bilan "catalog-service" doit indiquer une erreur (par exemple, un timeout ou un échec de connexion).

### Conclusion de ce chapitre

Les Health Checks sont la première ligne de défense de votre système de surveillance. Ils sont simples à mettre en place
et fournissent une information binaire et vitale : "ça marche" ou "ça ne marche pas". C'est le fondement sur lequel
repose la gestion automatisée de la santé de vos applications par les orchestrateurs et les load balancers.

Maintenant que nous savons si nos services sont en vie, il est temps de leur demander ce qu'ils font en détail. C'est le
rôle du logging structuré, que nous aborderons dans le chapitre suivant.