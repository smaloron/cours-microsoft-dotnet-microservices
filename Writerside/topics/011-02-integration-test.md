# Tests d'Intégration (WebApplicationFactory)

Nos tests unitaires nous ont donné confiance dans nos pièces de logique individuelles. Mais un microservice est plus que
la somme de ses parties. Il a un `Controller`, des services, un `DbContext`, des configurations... Comment tester que
tout ce petit monde fonctionne harmonieusement ? Comment s'assurer que notre endpoint `POST /products` ajoute bien un
produit dans la base de données et retourne un statut `201 Created` ?

C'est le rôle des **tests d'intégration**. Un test d'intégration pour un microservice API vise à tester le service **de
bout en bout**, de la requête HTTP entrante jusqu'à l'interaction avec ses dépendances internes (principalement la base
de données), mais **sans appeler d'autres microservices externes**.

### L'analogie du banc d'essai moteur

L'horloger a vérifié chaque engrenage. Le motoriste a fait de même avec chaque piston. Maintenant, il est temps
d'assembler le **moteur complet**.

* On le pose sur un **banc d'essai**.
* On lui branche une arrivée d'essence et une ligne d'échappement (**ses dépendances directes**).
* On le démarre et on simule une accélération. On mesure sa puissance, sa consommation, ses émissions.

On ne met pas le moteur dans une voiture pour le tester sur la route. On le teste sur un environnement contrôlé qui
simule les conditions réelles de ses dépendances les plus proches.

Pour nos tests d'intégration d'API, le **banc d'essai** est une bibliothèque magique fournie par Microsoft :
`WebApplicationFactory`.

### `WebApplicationFactory` : Votre service en mémoire

`WebApplicationFactory<TEntryPoint>` est un outil incroyable qui nous permet de démarrer une version complète de notre
application web ASP.NET Core **en mémoire** pour les besoins d'un test.

* Il configure un serveur de test en mémoire (Kestrel).
* Il charge toute la configuration de notre service (`Program.cs`, `appsettings.json`).
* Il construit le conteneur d'injection de dépendances.
* Il nous donne un `HttpClient` préconfiguré pour envoyer des requêtes à cette instance en mémoire de notre service.

L'énorme avantage est que nous pouvons **personnaliser le conteneur d'injection de dépendances** pour remplacer
certaines dépendances réelles par des fausses. La cible numéro un ? La base de données.

### Remplacer la Base de Données

Pour que nos tests d'intégration soient fiables et rapides, ils doivent être **isolés** les uns des autres. On ne veut
pas qu'un test qui ajoute un produit affecte un autre test qui compte le nombre de produits.

La meilleure façon de le faire est de remplacer notre base de données réelle (SQLite sur fichier, SQL Server...) par une
**base de données en mémoire** pour chaque test ou chaque classe de test. Pour EF Core,
`Microsoft.EntityFrameworkCore.InMemory` est parfait pour cela.

<procedure title="Écriture d'un test d'intégration pour le CatalogService">

1. **Installez les paquets NuGet nécessaires**
   Dans votre projet de test `CatalogService.Tests` :
   ```bash
   dotnet add package Microsoft.AspNetCore.Mvc.Testing
   dotnet add package Microsoft.EntityFrameworkCore.InMemory
   ```

2. **Créez une `CustomWebApplicationFactory`**
   C'est ici que nous allons surcharger la configuration pour remplacer la base de données. Créez un nouveau fichier
   `CustomWebApplicationFactory.cs`.

   ```c#
   using CatalogService.Data;
   using Microsoft.AspNetCore.Hosting;
   using Microsoft.AspNetCore.Mvc.Testing;
   using Microsoft.EntityFrameworkCore;
   using Microsoft.Extensions.DependencyInjection;

   namespace CatalogService.Tests;

   // TEntryPoint est généralement la classe Program de votre projet API
   public class CustomWebApplicationFactory : WebApplicationFactory<Program> 
   {
       protected override void ConfigureWebHost(IWebHostBuilder builder)
       {
           builder.ConfigureServices(services =>
           {
               // 1. Trouve le descripteur de service pour notre DbContext
               var descriptor = services.SingleOrDefault(
                   d => d.ServiceType == typeof(DbContextOptions<CatalogDbContext>));

               // 2. Si trouvé, on le supprime
               if (descriptor != null)
               {
                   services.Remove(descriptor);
               }

               // 3. On ajoute un nouveau DbContext configuré pour utiliser une BD en mémoire
               // Le nom de la base est unique pour éviter les conflits entre les tests
               services.AddDbContext<CatalogDbContext>(options =>
               {
                   options.UseInMemoryDatabase($"InMemoryDbForTesting-{Guid.NewGuid()}");
               });
           });
       }
   }
   ```

3. **Écrivez la classe de test**
   Créez un fichier `ProductsControllerTests.cs`.

   ```c#
   using System.Net;
   using System.Net.Http.Json;
   using CatalogService.Dtos;
   using CatalogService.Models;
   using Xunit;

   namespace CatalogService.Tests;
   
   // On indique à xUnit d'utiliser notre factory personnalisée
   public class ProductsControllerTests : IClassFixture<CustomWebApplicationFactory>
   {
       private readonly HttpClient _client;

       public ProductsControllerTests(CustomWebApplicationFactory factory)
       {
           _client = factory.CreateClient();
       }

       [Fact]
       public async Task PostProduct_ShouldCreateProductAndReturn201Created()
       {
           // --- ARRANGE ---
           var newProductRequest = new CreateProductRequest("Test Product", "Description", 99.99m, 10);
           
           // --- ACT ---
           var response = await _client.PostAsJsonAsync("/api/products", newProductRequest);

           // --- ASSERT ---
           // 1. Vérifie le code de statut HTTP
           Assert.Equal(HttpStatusCode.Created, response.StatusCode);

           // 2. Vérifie que le produit a bien été retourné dans le corps de la réponse
           var createdProduct = await response.Content.ReadFromJsonAsync<Product>();
           Assert.NotNull(createdProduct);
           Assert.Equal(newProductRequest.Name, createdProduct.Name);
           Assert.True(createdProduct.Id > 0); // L'ID doit avoir été généré
           
           // 3. (Optionnel) Vérifie que l'en-tête "Location" est correct
           Assert.Equal($"http://localhost/api/products/{createdProduct.Id}", 
               response.Headers.Location?.ToString());
       }
   }
   ```

</procedure>

Ce test est incroyable : il a démarré notre service, envoyé une vraie requête HTTP, traversé le middleware, atteint le
controller, utilisé EF Core pour écrire dans une base de données en mémoire, puis a généré une vraie réponse HTTP que
nous avons pu inspecter. C'est un niveau de confiance bien supérieur à celui d'un test unitaire.

### Exercice 22 (nouvelle numérotation)

**Votre tâche :**
En vous basant sur la `CustomWebApplicationFactory` et la classe de test ci-dessus, ajoutez un nouveau test
d'intégration à `ProductsControllerTests.cs`.
Ce test, nommé `GetProductById_ShouldReturnNotFound_WhenProductDoesNotExist`, doit :

1. Appeler l'endpoint `GET /api/products/{id}` avec un ID qui n'existe pas (par exemple, 999).
2. Vérifier (`Assert`) que le code de statut de la réponse est bien `404 Not Found`.

#### Correction exercice 22 {collapsible="true"}

Ajoutez simplement cette nouvelle méthode de test à votre classe `ProductsControllerTests.cs`.

```c#
// Dans ProductsControllerTests.cs

[Fact]
public async Task GetProductById_ShouldReturnNotFound_WhenProductDoesNotExist()
{
    // --- ARRANGE ---
    var nonExistentProductId = 999;

    // --- ACT ---
    var response = await _client.GetAsync($"/api/products/{nonExistentProductId}");

    // --- ASSERT ---
    Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
}

// Un autre test intéressant serait de d'abord créer un produit,
// puis de vérifier qu'on peut le récupérer avec un GET.
[Fact]
public async Task GetProductById_ShouldReturnProduct_WhenProductExists()
{
    // Arrange: D'abord, créons un produit pour être sûr qu'il y en a un à récupérer
    var newProductRequest = new CreateProductRequest("Find Me", "Desc", 10, 1);
    var createResponse = await _client.PostAsJsonAsync("/api/products", newProductRequest);
    var createdProduct = await createResponse.Content.ReadFromJsonAsync<Product>();
    
    // Act
    var response = await _client.GetAsync($"/api/products/{createdProduct.Id}");
    
    // Assert
    response.EnsureSuccessStatusCode(); // Vérifie que le statut est 2xx
    var foundProduct = await response.Content.ReadFromJsonAsync<Product>();
    Assert.NotNull(foundProduct);
    Assert.Equal(createdProduct.Id, foundProduct.Id);
    Assert.Equal("Find Me", foundProduct.Name);
}
```

Ce deuxième exemple illustre bien comment on peut enchaîner les actions pour créer un état de départ connu pour notre
test.

### Conclusion de ce chapitre

Les tests d'intégration sont votre "deuxième filet de sécurité". Ils vous donnent une grande confiance dans le
fonctionnement interne de chacun de vos microservices. Avec `WebApplicationFactory`, vous disposez d'un outil
extrêmement puissant pour écrire des tests réalistes, rapides et isolés qui valident vos APIs de bout en bout.

Maintenant, la grande question demeure : nous savons que notre `CatalogService` fonctionne, et nous savons que notre
`OrderService` fonctionne. Mais comment être sûr qu'ils peuvent toujours se parler correctement, même après avoir évolué
chacun de leur côté ? C'est le défi que les tests de contrat vont nous aider à relever.