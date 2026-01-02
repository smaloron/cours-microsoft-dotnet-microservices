# Validation des Requêtes et des DTOs

Notre API est maintenant exposée et documentée. Un client sait comment nous envoyer des données pour créer un produit.
Mais que se passe-t-il si ce client nous envoie des données invalides ? Par exemple, un produit sans nom, ou avec un
prix négatif ? Si nous ne faisons rien, nous risquons d'enregistrer des données incohérentes dans notre base de données,
ce qui peut provoquer des bugs difficiles à tracer.

### L'analogie du formulaire administratif

Imaginez que vous remplissiez un formulaire pour obtenir une carte d'identité.

* Certains champs sont **obligatoires**, comme votre nom et votre date de naissance.
* Certains champs ont des **formats spécifiques**, comme la date de naissance (JJ/MM/AAAA) ou le code postal (5
  chiffres).
* Certains champs ont des **règles logiques**, comme "la date de naissance ne peut pas être dans le futur".

Si vous rendez un formulaire avec des champs manquants ou mal remplis, l'agent administratif (le **validateur**) le
rejette immédiatement en vous disant exactement ce qui ne va pas. Il ne commence pas le processus de création de la
carte d'identité avec des informations erronées. La validation dans une API a exactement le même rôle : rejeter les
requêtes incorrectes à la source.

### Pourquoi valider les données entrantes ?

C'est un principe de sécurité et de robustesse fondamental, connu sous le nom de "Ne jamais faire confiance à l'entrée
utilisateur" (Never trust user input).

* **Protéger votre domaine métier :** Votre logique métier ne devrait jamais avoir à traiter des données invalides. Elle
  doit pouvoir supposer que le nom d'un produit n'est pas vide et que son prix est positif.
* **Fournir un feedback clair au client :** Au lieu d'une erreur générique `500 Internal Server Error`, une bonne
  validation retourne une erreur `400 Bad Request` avec un message clair : "Le champ 'Name' ne doit pas être vide."
* **Sécurité :** La validation est la première ligne de défense contre des attaques simples comme l'injection de scripts
  ou le dépassement de tampon (buffer overflow).

### Les DTOs : Data Transfer Objects

Avant de parler de validation, introduisons un concept clé : le DTO. Un DTO est une classe simple dont le seul but est
de **transférer des données** entre les couches de votre application, typiquement entre le client et votre API.

On sépare nos **modèles de domaine** (ceux qui contiennent la logique métier) de nos **DTOs** (ceux qui représentent
les "contrats" de l'API).

```c#
// Modèle de Domaine (Entity) - pourrait avoir de la logique métier
public class Product
{
    public int Id { get; private set; }
    public string Name { get; private set; }
    public decimal Price { get; private set; }
    // ... potentiellement beaucoup de logique ici
}

// DTO pour la création d'un produit - simple conteneur de données
public record CreateProductRequest(string Name, decimal Price);
```

On valide le `CreateProductRequest` à l'entrée, et si la validation passe, on l'utilise pour créer une véritable
instance de `Product`.

### Approche 1 : Les Data Annotations

ASP.NET Core intègre un système de validation simple basé sur des attributs, appelés Data Annotations.

```c#
// On a besoin du namespace System.ComponentModel.DataAnnotations
using System.ComponentModel.DataAnnotations;

public record CreateProductRequest(
    [Required(ErrorMessage = "Le nom du produit est obligatoire.")]
    [StringLength(100, MinimumLength = 3, 
        ErrorMessage = "Le nom doit contenir entre 3 et 100 caractères.")]
    string Name,
    
    [Range(0.01, 10000, 
        ErrorMessage = "Le prix doit être compris entre 0.01 et 10000.")]
    decimal Price
);
```

Quand ASP.NET Core reçoit une requête pour un endpoint qui prend un `CreateProductRequest` en paramètre, il va *
*automatiquement** exécuter ces validations. Si une règle n'est pas respectée, il rejette la requête avec une erreur
`400 Bad Request` et un corps de réponse détaillé. C'est magique !

### Approche 2 : FluentValidation - La voie de la puissance

Les Data Annotations sont pratiques pour des validations simples, mais elles ont des limites :

* Elles "polluent" vos DTOs avec de la logique de validation.
* Elles ne permettent pas de créer des règles complexes facilement (ex: "le champ B est obligatoire seulement si le
  champ A a une certaine valeur").
* La testabilité est moyenne.

**FluentValidation** est une bibliothèque .NET extrêmement populaire qui résout ces problèmes en séparant la validation
du modèle.

<procedure title="Intégrer FluentValidation dans le CatalogService">

1. **Ajoutez les paquets NuGet**
   Dans le terminal du `CatalogService`, installez le paquet principal et celui pour l'intégration ASP.NET Core :

   ```bash
   dotnet add package FluentValidation
   dotnet add package FluentValidation.AspNetCore
   ```

2. **Créez une classe de validateur**
   Créez un dossier `Validators` dans le `CatalogService`, puis un fichier `CreateProductRequestValidator.cs`.

   ```c#
   // src/CatalogService/Validators/CreateProductRequestValidator.cs
   using FluentValidation;

   // Assurez-vous d'avoir un DTO, par exemple dans un dossier Dtos
   // public record CreateProductRequest(string Name, decimal Price);
   
   public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
   {
       public CreateProductRequestValidator()
       {
           RuleFor(x => x.Name)
               .NotEmpty().WithMessage("Le nom du produit est obligatoire.")
               .Length(3, 100).WithMessage("Le nom doit contenir entre 3 et 100 caractères.");

           RuleFor(x => x.Price)
               .GreaterThan(0).WithMessage("Le prix doit être supérieur à 0.");
       }
   }
   ```
   La syntaxe est "fluide" et très lisible. Chaque `RuleFor` cible une propriété du DTO.

3. **Enregistrez FluentValidation dans `Program.cs`**
   Il faut dire à l'application de trouver et d'utiliser nos validateurs.

   ```c#
   // src/CatalogService/Program.cs
   using FluentValidation;
   using FluentValidation.AspNetCore;

   var builder = WebApplication.CreateBuilder(args);

   // ... autres services

   // --- DEBUT AJOUT FLUENTVALIDATION ---
   // Ajoute les services de FluentValidation
   builder.Services.AddValidatorsFromAssemblyContaining<Program>();
   // --- FIN AJOUT FLUENTVALIDATION ---
   
   var app = builder.Build();
   
   // ...
   ```
   `AddValidatorsFromAssemblyContaining<Program>()` va scanner tout le projet à la recherche de classes qui héritent de
   `AbstractValidator` et les enregistrer automatiquement.

</procedure>

C'est tout ! L'intégration `FluentValidation.AspNetCore` fait en sorte que ces règles soient exécutées automatiquement,
de la même manière que les Data Annotations.

<tip>
**Pourquoi préférer FluentValidation ?** Pour les microservices, où les contrats d'API sont primordiaux et peuvent devenir complexes, FluentValidation est presque toujours le meilleur choix. Il garde vos DTOs propres, centralise la logique de validation et est beaucoup plus puissant et testable.
</tip>

### Exercice 7 : Valider la création d'un produit

**Votre tâche :**
Dans votre `CatalogService`, vous allez implémenter la validation pour la création d'un produit.

1. Créez un DTO `CreateProductRequest.cs` qui contiendra uniquement `string Name` et `decimal Price`.
2. Modifiez votre endpoint de création de produit (`POST /products`) pour qu'il accepte ce DTO au lieu du modèle
   `Product` complet.
3. Installez `FluentValidation` et `FluentValidation.AspNetCore`.
4. Créez un validateur `CreateProductRequestValidator`.
5. Implémentez les règles de validation suivantes pour le `CreateProductRequest`:
    * Le `Name` ne doit pas être vide.
    * Le `Name` doit avoir une longueur maximale de 150 caractères.
    * Le `Price` doit être strictement supérieur à zéro.
6. Enregistrez FluentValidation dans `Program.cs`.
7. Testez votre validation avec Postman ou avec l'interface Swagger UI. Essayez d'envoyer une requête valide, puis une
   requête avec un nom vide, et enfin une avec un prix de `-10`. Observez les réponses d'erreur `400`.

#### Correction exercice 7 {collapsible="true"}

1. **Fichier `Dtos/CreateProductRequest.cs`**

   ```c#
   namespace CatalogService.Dtos;

   public record CreateProductRequest(string Name, decimal Price);
   ```

2. **Modification de l'endpoint (exemple avec Controller)**

   ```c#
   // Dans ProductsController.cs
   using CatalogService.Dtos;

   // ...
   [HttpPost]
   public ActionResult<Product> CreateProduct(CreateProductRequest request)
   {
       // On "mappe" le DTO vers notre entité interne
       var newProduct = new Product(
           _products.Count + 1, 
           request.Name, 
           request.Price
       );
       _products.Add(newProduct);

       return CreatedAtAction(nameof(GetProductById), 
           new { id = newProduct.Id }, newProduct);
   }
   ```

3. **Installation des paquets** (via le terminal)
   ```bash
   dotnet add package FluentValidation
   dotnet add package FluentValidation.AspNetCore
   ```

4. **Fichier `Validators/CreateProductRequestValidator.cs`**

   ```c#
   using CatalogService.Dtos;
   using FluentValidation;

   namespace CatalogService.Validators;

   public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
   {
       public CreateProductRequestValidator()
       {
           RuleFor(x => x.Name)
               .NotEmpty()
               .MaximumLength(150);
           
           RuleFor(x => x.Price)
               .GreaterThan(0);
       }
   }
   ```

5. **Enregistrement dans `Program.cs`**

   ```c#
   // ...
   using FluentValidation;

   builder.Services.AddValidatorsFromAssemblyContaining<Program>();
   
   // ...
   ```

6. **Test**
   En utilisant Swagger UI, si vous essayez de poster `{"name": "", "price": 10}`, vous devriez recevoir une réponse
   `400 Bad Request` avec un corps de réponse similaire à :
   ```json
   {
     "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
     "title": "One or more validation errors occurred.",
     "status": 400,
     "errors": {
       "Name": [
         "'Name' must not be empty."
       ]
     }
   }
   ```
   De même pour un prix négatif.

### Conclusion de ce chapitre

Vos APIs sont désormais bien plus qu'une simple porte d'entrée ; ce sont des gardiens intelligents. Vous avez appris à
définir des contrats clairs avec les DTOs et à les faire respecter rigoureusement grâce à la validation. En utilisant
FluentValidation, vous avez adopté une approche propre, puissante et maintenable qui protégera la logique de vos
services des données invalides.

Nos services évolueront avec le temps. De nouvelles fonctionnalités apparaîtront, des modèles de données changeront.
Comment gérer cette évolution sans casser les applications qui dépendent de nos APIs ? C'est le défi du versioning, que
nous aborderons dans le dernier chapitre de ce module.