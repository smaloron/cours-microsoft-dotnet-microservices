# Exposition des APIs : Minimal APIs et Controllers

Nous avons nos services, mais ils sont silencieux. Pour qu'ils deviennent utiles, nous devons leur donner un moyen de
recevoir des requêtes et d'envoyer des réponses. En d'autres termes, nous devons exposer une API (Application
Programming Interface). En ASP.NET Core, nous avons principalement deux approches pour y parvenir.

### L'analogie du food truck vs. le restaurant traditionnel

Imaginez deux manières de servir de la nourriture :

1. **Le Food Truck (Minimal APIs) :** C'est simple, direct et rapide. Le client commande directement au cuisinier par
   une petite fenêtre. Le menu est affiché sur une ardoise. C'est parfait pour servir quelques plats spécialisés de
   manière très efficace. Le code est concis, tout est au même endroit, et il y a très peu de "cérémonie".

2. **Le Restaurant Traditionnel (Controllers) :** C'est une opération plus structurée. Il y a une salle, des serveurs,
   et une cuisine organisée en plusieurs postes (les "actions" du contrôleur). Le chef de cuisine (le "contrôleur")
   supervise l'ensemble. Cette structure est idéale pour gérer un menu complexe, de nombreuses tables et une grande
   équipe. Elle offre une organisation claire et une séparation des responsabilités.

Les deux approches servent de la nourriture, mais elles le font de manière différente, chacune avec ses avantages. En
ASP.NET Core, c'est la même chose !

### Petit rappel sur les API RESTful et HTTP

Avant de plonger dans le code, rappelons-nous que nos APIs communiqueront via le protocole HTTP. Nous utilisons des "
verbes" HTTP pour indiquer l'intention de la requête :

* `GET` : Récupérer des données (ex: lister tous les produits).
* `POST` : Créer une nouvelle ressource (ex: ajouter un nouveau produit).
* `PUT` : Mettre à jour une ressource existante dans son intégralité.
* `DELETE` : Supprimer une ressource.
* `PATCH` : Mettre à jour partiellement une ressource.

Une API bien conçue, qui respecte ces conventions, est dite "RESTful".

### Approche 1 : Les Minimal APIs

Introduites avec .NET 6, les Minimal APIs permettent de créer des endpoints HTTP avec un minimum de code, directement
dans le fichier `Program.cs`. C'est l'approche "food truck".

**Exemple : Créer des endpoints pour des produits avec les Minimal APIs**

Modifions le `Program.cs` de notre `CatalogService` pour gérer une liste de produits en mémoire.

```c#
// src/CatalogService/Program.cs

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// Notre "base de données" en mémoire pour l'exemple.
var products = new List<Product>
{
    new Product(1, "Super Chaise Gamer", 299.99m),
    new Product(2, "Clavier Mécanique RGB", 120.50m)
};

// Endpoint pour récupérer tous les produits
// GET /products
app.MapGet("/products", () => {
    return Results.Ok(products);
});

// Endpoint pour créer un nouveau produit
// POST /products
app.MapPost("/products", (Product product) => {
    products.Add(product);
    // Retourne un statut 201 Created avec l'URL pour récupérer le nouveau produit
    return Results.Created($"/products/{product.Id}", product);
});

app.Run();

// Notre modèle de données simple
public record Product(int Id, string Name, decimal Price);
```

<note>
Le type `record` en C# est parfait pour les objets de transfert de données (DTOs). Il est immuable et simplifie grandement la déclaration des modèles.
</note>

### Approche 2 : Les Controllers

C'est l'approche classique et plus structurée, disponible depuis les débuts d'ASP.NET Core. La logique de l'API est
placée dans des classes dédiées appelées "Controllers". C'est notre "restaurant traditionnel".

**Exemple : Créer les mêmes endpoints avec un Controller**

1. D'abord, créez un dossier `Controllers` dans le projet `CatalogService`.
2. Ensuite, créez un fichier `ProductsController.cs` à l'intérieur.

```c#
// src/CatalogService/Controllers/ProductsController.cs

using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")] // Définit la route de base : /api/Products
public class ProductsController : ControllerBase
{
    // "Base de données" en mémoire, statique pour la garder entre les appels
    private static readonly List<Product> _products = new List<Product>
    {
        new Product(1, "Super Chaise Gamer", 299.99m),
        new Product(2, "Clavier Mécanique RGB", 120.50m)
    };

    // GET /api/products
    [HttpGet]
    public ActionResult<List<Product>> GetProducts()
    {
        return Ok(_products);
    }

    // POST /api/products
    [HttpPost]
    public ActionResult<Product> CreateProduct(Product product)
    {
        _products.Add(product);
        return CreatedAtAction(nameof(GetProducts), 
            new { id = product.Id }, product);
    }
}

// Le modèle peut être dans un fichier séparé, par exemple Models/Product.cs
public record Product(int Id, string Name, decimal Price);
```

3. Enfin, il faut modifier le `Program.cs` pour qu'il reconnaisse les controllers.

```c#
// src/CatalogService/Program.cs (version pour les Controllers)

var builder = WebApplication.CreateBuilder(args);

// Ajoute les services nécessaires pour les controllers
builder.Services.AddControllers();

var app = builder.Build();

// Indique à l'application d'utiliser le routage des controllers
app.MapControllers();

app.Run();
```

### Alors, que choisir ?

C'est la grande question ! Aucune approche n'est meilleure que l'autre, tout dépend du contexte.

<tabs>
<tab title="Quand utiliser les Minimal APIs ?">
✅ **Idéal pour :**
*   Les microservices très simples avec peu d'endpoints.
*   Le prototypage rapide.
*   Les applications où la performance est critique (moins de couches intermédiaires).
*   Si vous aimez un style de codage plus fonctionnel et concis.

❌ **Moins adapté pour :**

* Les grosses APIs avec des dizaines d'endpoints. Le fichier `Program.cs` peut vite devenir illisible.
* Les projets où une séparation stricte des responsabilités est une priorité pour l'équipe.

</tab>
<tab title="Quand utiliser les Controllers ?">
✅ **Idéal pour :**
*   Les APIs complexes avec de nombreux endpoints et une logique métier riche.
*   Les équipes habituées au pattern MVC (Modèle-Vue-Contrôleur).
*   Quand vous avez besoin de regrouper des actions liées (toutes les actions sur les `Products` dans `ProductsController`).
*   La structure est claire et évolutive.

❌ **Moins adapté pour :**

* Des APIs très simples où le "boilerplate" (code de cérémonie) des controllers peut sembler lourd.

</tab>
</tabs>

```plantuml
@startuml
skinparam monochrome true

package "Minimal API" {
    [Program.cs] <<File>> as ProgMin
    note right of ProgMin
      - Configuration
      - Définition des routes
      - Logique des handlers
    end note
}

package "API avec Controllers" {
    [Program.cs] <<File>> as ProgCtrl
    folder "Controllers" {
        [ProductsController.cs] <<File>> as Ctrl
    }
    
    ProgCtrl -> Ctrl : "MapControllers()"
    
    note right of Ctrl
      - Logique des handlers
      - Regroupement par ressource
    end note
}
@enduml
```

<tip>
**Le meilleur des deux mondes !** Rien ne vous empêche de mixer les deux approches dans un même projet. Vous pouvez utiliser des controllers pour vos ressources métier complexes et une Minimal API pour un endpoint simple comme un "health check".
</tip>

### Exercice 5 : Ajouter des endpoints de lecture et de suppression

**Votre tâche :**
En partant de l'un des exemples ci-dessus (au choix, Minimal APIs ou Controller), ajoutez les deux endpoints suivants à
votre `CatalogService`:

1. Un endpoint pour **récupérer un produit par son ID**.
    * Verbe HTTP : `GET`
    * Route : `/products/{id}` (ou `/api/products/{id}` pour le controller)
    * Comportement : S'il est trouvé, retourne le produit avec un statut `200 OK`. Sinon, retourne un statut
      `404 Not Found`.

2. Un endpoint pour **supprimer un produit par son ID**.
    * Verbe HTTP : `DELETE`
    * Route : `/products/{id}` (ou `/api/products/{id}`)
    * Comportement : S'il est trouvé, le supprime et retourne un statut `204 No Content`. Sinon, retourne un statut
      `404 Not Found`.

#### Correction exercice 5 {collapsible="true"}

<tabs>
<tab title="Solution avec Minimal APIs">
Ajoutez simplement ces deux `Map...` à votre fichier `Program.cs`.

```c#
// src/CatalogService/Program.cs (ajouts)

// ... (code existant avec la liste de produits) ...

// Endpoint pour récupérer un produit par son ID
// GET /products/1
app.MapGet("/products/{id}", (int id) => {
    var product = products.FirstOrDefault(p => p.Id == id);
    if (product is null)
    {
        // Si le produit n'est pas trouvé, retourne 404 Not Found
        return Results.NotFound();
    }
    return Results.Ok(product);
});

// Endpoint pour supprimer un produit par son ID
// DELETE /products/1
app.MapDelete("/products/{id}", (int id) => {
    var product = products.FirstOrDefault(p => p.Id == id);
    if (product is null)
    {
        return Results.NotFound();
    }
    products.Remove(product);
    // Retourne un statut 204 No Content pour indiquer le succès
    return Results.NoContent();
});

app.Run();

// ... (record Product) ...
```

</tab>
<tab title="Solution avec Controllers">
Ajoutez ces deux méthodes d'action à votre classe `ProductsController.cs`.

```c#
// src/CatalogService/Controllers/ProductsController.cs (ajouts)

// ... (using et classe de controller) ...

    // GET /api/products/1
    [HttpGet("{id}")]
    public ActionResult<Product> GetProductById(int id)
    {
        var product = _products.FirstOrDefault(p => p.Id == id);
        if (product == null)
        {
            // Si le produit n'est pas trouvé, retourne 404 Not Found
            return NotFound();
        }
        return Ok(product);
    }

    // DELETE /api/products/1
    [HttpDelete("{id}")]
    public IActionResult DeleteProduct(int id)
    {
        var product = _products.FirstOrDefault(p => p.Id == id);
        if (product == null)
        {
            return NotFound();
        }
        _products.Remove(product);
        // Retourne un statut 204 No Content
        return NoContent();
    }
}
```

</tab>
</tabs>



### Conclusion de ce chapitre

Vous savez désormais comment "ouvrir" vos services au monde extérieur en créant des APIs. Vous maîtrisez les deux
approches principales proposées par ASP.NET Core et, surtout, vous avez les clés pour décider laquelle utiliser en
fonction de votre situation.

Nous avons un comptoir de service, mais nous n'avons pas encore de menu clair pour nos clients. Comment un autre
développeur peut-il savoir quels endpoints existent et comment les appeler ? C'est ce que nous allons résoudre dans le
prochain chapitre en intégrant la documentation OpenAPI avec Swagger.