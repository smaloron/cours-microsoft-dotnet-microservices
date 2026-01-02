# Tests Unitaires (xUnit)

Nous voilà à la base de notre pyramide des tests. C'est ici que tout commence. Les tests unitaires sont les plus
nombreux, les plus rapides à exécuter et ceux qui vous donneront le feedback le plus immédiat lorsque vous écrivez ou
modifiez du code. Ils sont le filet de sécurité qui vous permet de refactoriser en toute confiance.

### L'analogie de l'horloger

Imaginez un horloger qui assemble une montre de luxe. Avant de monter la montre entière, il teste chaque minuscule
composant **en isolation**.

* Il prend un engrenage et vérifie qu'il tourne parfaitement sur son axe, sans friction.
* Il prend un ressort et mesure précisément sa tension.
* Il prend une aiguille et s'assure qu'elle est parfaitement équilibrée.

Il ne teste pas l'engrenage *avec* le ressort, ni l'aiguille *sur* le cadran. Il teste chaque **unité** seule. S'il
découvre plus tard que la montre ne fonctionne pas, il sait que le problème ne vient pas d'un composant défectueux, mais
de la manière dont ils sont assemblés.

Un **test unitaire**, c'est exactement ça : tester la plus petite pièce de code possible (une méthode, une classe) en *
*totale isolation** de ses dépendances (la base de données, le réseau, le système de fichiers, les autres classes...).

### Les Outils de l'Horloger : xUnit et Moq

Pour écrire nos tests unitaires en .NET, nous allons utiliser deux outils principaux :

1. **xUnit :** C'est notre **framework de test**. Il fournit les outils pour définir ce qu'est un test (`[Fact]`,
   `[Theory]`), exécuter les tests, et faire des assertions pour vérifier les résultats (`Assert.Equal`, `Assert.True`,
   etc.).
2. **Moq :** C'est notre **framework de mocking**. "To mock" signifie "simuler". Moq nous permet de créer de faux
   objets (des "mocks") qui se font passer pour les dépendances réelles de notre classe. Si notre `OrderService` a
   besoin d'un `IProductRepository` pour fonctionner, en test unitaire, nous ne lui donnerons pas un vrai repository qui
   parle à une base de données. Nous lui donnerons un **mock** de `IProductRepository` que nous contrôlerons
   entièrement.

### Le Pattern Arrange-Act-Assert (AAA)

Un bon test unitaire suit toujours une structure simple et lisible en trois étapes :

* **Arrange (Arranger) :** Préparez tout ce dont vous avez besoin pour le test. Créez vos objets, configurez vos mocks
  pour qu'ils se comportent comme vous le souhaitez.
* **Act (Agir) :** Exécutez la méthode que vous voulez tester. C'est généralement une seule ligne de code.
* **Assert (Affirmer) :** Vérifiez que le résultat obtenu est bien celui que vous attendiez.

### Mise en Pratique : Tester une Logique de Calcul de Remise

Imaginons que dans notre `CatalogService`, nous ayons une nouvelle logique pour calculer une remise sur un produit.
Cette logique dépend du statut du client (est-il un client "VIP" ?). Pour connaître ce statut, notre service dépendra
d'une autre interface, `ICustomerStatusService`.

<procedure title="Écriture de notre premier test unitaire">

1. **Créez un projet de test**
   Dans votre solution, créez un nouveau projet de type "xUnit Test Project". Nommez-le `CatalogService.Tests`.
   Assurez-vous qu'il référence le projet `CatalogService`.

2. **Installez les paquets NuGet nécessaires**
   Dans le projet `CatalogService.Tests` :
   ```bash
   dotnet add package Moq
   ```

3. **Créez le code à tester dans `CatalogService`**
    * Créez une interface `ICustomerStatusService.cs` :
      ```c#
      // src/CatalogService/Services/ICustomerStatusService.cs
      public interface ICustomerStatusService
      {
          Task<bool> IsVipCustomerAsync(Guid customerId);
      }
      ```
    * Créez le service `DiscountService.cs` qui utilise cette interface :
      ```c#
      // src/CatalogService/Services/DiscountService.cs
      public class DiscountService
      {
          private readonly ICustomerStatusService _customerStatusService;

          public DiscountService(ICustomerStatusService customerStatusService)
          {
              _customerStatusService = customerStatusService;
          }

          public async Task<decimal> CalculateDiscountAsync(decimal price, Guid customerId)
          {
              if (await _customerStatusService.IsVipCustomerAsync(customerId))
              {
                  // Les clients VIP ont 20% de remise
                  return price * 0.20m;
              }
              
              // Les autres clients ont 5%
              return price * 0.05m;
          }
      }
      ```

4. **Écrivez la classe de test dans `CatalogService.Tests`**
   Créez un fichier `DiscountServiceTests.cs`.

   ```c#
   using CatalogService.Services;
   using Moq;
   using Xunit;

   namespace CatalogService.Tests;

   public class DiscountServiceTests
   {
       [Fact]
       public async Task CalculateDiscount_ShouldReturn20Percent_ForVipCustomer()
       {
           // --- ARRANGE ---
           var customerId = Guid.NewGuid();
           var productPrice = 100m;
           var expectedDiscount = 20m;

           // Crée un mock de notre dépendance
           var mockCustomerStatusService = new Mock<ICustomerStatusService>();

           // Configure le mock : quand la méthode IsVipCustomerAsync est appelée
           // avec n'importe quel GUID, elle doit retourner "true".
           mockCustomerStatusService
               .Setup(s => s.IsVipCustomerAsync(It.IsAny<Guid>()))
               .ReturnsAsync(true);

           // Crée l'instance de notre service, en lui injectant le mock
           var discountService = new DiscountService(mockCustomerStatusService.Object);

           // --- ACT ---
           var actualDiscount = await discountService.CalculateDiscountAsync(productPrice, customerId);

           // --- ASSERT ---
           Assert.Equal(expectedDiscount, actualDiscount);
       }

       [Theory]
       [InlineData(100, 5)]   // Prix de 100, remise attendue de 5
       [InlineData(200, 10)]  // Prix de 200, remise attendue de 10
       public async Task CalculateDiscount_ShouldReturn5Percent_ForRegularCustomer(decimal price, decimal expectedDiscount)
       {
           // --- ARRANGE ---
           var mockCustomerStatusService = new Mock<ICustomerStatusService>();
           
           // On configure le mock pour simuler un client non-VIP
           mockCustomerStatusService
               .Setup(s => s.IsVipCustomerAsync(It.IsAny<Guid>()))
               .ReturnsAsync(false);
           
           var discountService = new DiscountService(mockCustomerStatusService.Object);

           // --- ACT ---
           var actualDiscount = await discountService.CalculateDiscountAsync(price, Guid.NewGuid());

           // --- ASSERT ---
           Assert.Equal(expectedDiscount, actualDiscount);
       }
   }
   ```

</procedure>

En lançant les tests depuis votre IDE ou avec `dotnet test`, vous verrez que les deux tests passent. Ils se sont
exécutés en quelques millisecondes car ils n'ont fait aucun appel réseau ou base de données. Nous avons testé la logique
de `DiscountService` en **totale isolation**.

```plantuml
@startuml
skinparam monochrome true

class "DiscountServiceTests" as Tests
class "DiscountService" as SUT
interface "ICustomerStatusService" as Dep
class "Mock<ICustomerStatusService>" as MockDep

Tests ..> SUT : "teste"
SUT ..> Dep : "dépend de"
Tests ..> MockDep : "crée et configure"
MockDep ..|> Dep : "implémente"
SUT o-- Dep : "injecte"
@enduml
```

### Exercice 21 (nouvelle numérotation pour ce module)

Vous devez créer une classe `ProductCreationValidator` dans le `CatalogService`. Son rôle est de valider si un nouveau
produit peut être créé. Une des règles est qu'un produit ne peut pas être créé si un autre produit avec le même nom
existe déjà. Pour vérifier cela, le validateur dépend d'une interface `IProductRepository`.

1. **Créez l'interface `IProductRepository`** avec une seule méthode :
   `Task<bool> DoesProductExistWithNameAsync(string name);`.
2. **Créez la classe `ProductCreationValidator`** qui prend `IProductRepository` dans son constructeur. Elle aura une
   méthode `Task<bool> IsValidAsync(string productName);` qui retourne `true` si le nom est valide (n'existe pas déjà),
   et `false` sinon.
3. **Créez une classe de test `ProductCreationValidatorTests`**.
4. **Écrivez un test unitaire** pour le cas où le nom du produit n'existe pas encore. Le test doit vérifier que
   `IsValidAsync` retourne `true`.
5. **Écrivez un test unitaire** pour le cas où le nom du produit existe déjà. Le test doit vérifier que `IsValidAsync`
   retourne `false`.

#### Correction exercice 21 {collapsible="true"}

1. **Interface `IProductRepository` (dans `CatalogService`)**
   ```c#
   public interface IProductRepository
   {
       Task<bool> DoesProductExistWithNameAsync(string name);
   }
   ```

2. **Classe `ProductCreationValidator` (dans `CatalogService`)**
   ```c#
   public class ProductCreationValidator
   {
       private readonly IProductRepository _repository;

       public ProductCreationValidator(IProductRepository repository)
       {
           _repository = repository;
       }

       public async Task<bool> IsValidAsync(string productName)
       {
           if (string.IsNullOrWhiteSpace(productName))
           {
               return false;
           }
           
           // Le nom est valide s'il n'existe PAS déjà
           return !await _repository.DoesProductExistWithNameAsync(productName);
       }
   }
   ```

3. **Classe de test `ProductCreationValidatorTests` (dans `CatalogService.Tests`)**
   ```c#
   using Moq;
   using Xunit;

   public class ProductCreationValidatorTests
   {
       private readonly Mock<IProductRepository> _mockRepository;
       private readonly ProductCreationValidator _validator;

       // Le constructeur du test est exécuté avant chaque test,
       // c'est un bon endroit pour initialiser des objets partagés.
       public ProductCreationValidatorTests()
       {
           _mockRepository = new Mock<IProductRepository>();
           _validator = new ProductCreationValidator(_mockRepository.Object);
       }

       [Fact]
       public async Task IsValidAsync_ShouldReturnTrue_WhenProductNameIsUnique()
       {
           // Arrange
           var uniqueProductName = "Un super produit unique";
           // Configure le mock pour simuler que le nom n'existe pas
           _mockRepository
               .Setup(r => r.DoesProductExistWithNameAsync(uniqueProductName))
               .ReturnsAsync(false);

           // Act
           var isValid = await _validator.IsValidAsync(uniqueProductName);

           // Assert
           Assert.True(isValid);
       }

       [Fact]
       public async Task IsValidAsync_ShouldReturnFalse_WhenProductNameAlreadyExists()
       {
           // Arrange
           var existingProductName = "Un produit qui existe déjà";
           // Configure le mock pour simuler que le nom existe
           _mockRepository
               .Setup(r => r.DoesProductExistWithNameAsync(existingProductName))
               .ReturnsAsync(true);
           
           // Act
           var isValid = await _validator.IsValidAsync(existingProductName);
           
           // Assert
           Assert.False(isValid);
       }
   }
   ```

### Conclusion de ce chapitre

Les tests unitaires sont votre première et plus importante ligne de défense contre les régressions. Vous savez
maintenant comment écrire des tests rapides, ciblés et isolés en utilisant xUnit et Moq. Cette pratique vous donne une
confiance immense pour modifier et refactoriser votre code, et elle encourage naturellement une meilleure conception
logicielle (dépendances sur des abstractions, classes avec une seule responsabilité).

Cependant, l'horloger sait que même si tous ses engrenages sont parfaits, il doit quand même tester si le mécanisme
complet fonctionne une fois assemblé. C'est le rôle des tests d'intégration, que nous aborderons dans le chapitre
suivant.