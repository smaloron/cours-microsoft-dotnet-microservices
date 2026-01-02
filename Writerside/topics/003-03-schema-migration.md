# Gestion des Migrations de Schéma (EF Core)

Nous avons choisi EF Core pour sa productivité. L'un de ses super-pouvoirs est sa capacité à gérer l'évolution du schéma
de notre base de données. Qu'est-ce que ça veut dire ? Votre application va changer. Le métier vous demandera d'ajouter
un champ "Date de Naissance" à l'utilisateur, de renommer le champ "Nom" en "NomComplet", ou de supprimer une table qui
n'est plus utilisée. Comment s'assurer que votre base de données en production reflète bien ces changements de manière
sûre et reproductible ?

### L'analogie du plan de construction

Imaginez que vous construisiez une maison. Le **plan de l'architecte** est votre **modèle de données** en C# (vos
classes d'entités). La **maison réelle** est votre **base de données**.

Au début, tout correspond. Mais un jour, vous décidez d'ajouter une fenêtre dans le salon.

* **Approche manuelle (sans migrations) :** Vous allez directement percer un trou dans le mur de la maison. Le
  problème ? Votre plan d'architecte n'est plus à jour. Si un nouvel entrepreneur arrive, il ne saura pas que cette
  fenêtre a été ajoutée. Pire, si vous devez reconstruire la maison ailleurs, vous risquez d'oublier la fenêtre. C'est
  le chaos assuré.
* **Approche avec migrations :** Vous demandez à l'architecte de mettre à jour le plan. L'architecte crée une **"note
  d'avenant"** (une migration) qui décrit précisément le changement : "Ajouter une fenêtre de 120x80cm à 1m du sol sur
  le mur Est du salon". Ensuite, les ouvriers suivent cette instruction pour modifier la maison. Le plan est toujours la
  source de vérité, et chaque changement est tracé, daté et descriptif.

Les **migrations EF Core** sont ces "notes d'avenant". Elles sont la source de vérité pour la structure de votre base de
données.

### Le workflow des migrations EF Core

Le processus se déroule en trois étapes principales :

1. **Vous modifiez votre modèle C# :** Vous ajoutez une propriété à une classe, vous créez une nouvelle classe d'entité,
   etc.
2. **Vous créez une migration :** Vous utilisez les outils en ligne de commande d'EF Core pour lui demander de comparer
   votre modèle C# actuel à l'état de la dernière migration. Il va détecter la différence et générer un nouveau fichier
   de migration. Ce fichier contient du code C# qui décrit comment appliquer (`Up`) et annuler (`Down`) le changement.
3. **Vous appliquez la migration :** Vous exécutez une autre commande qui va lire le fichier de migration et générer
   puis exécuter le SQL nécessaire pour mettre à jour la base de données.

```plantuml
@startuml
skinparam monochrome true
title "Workflow des Migrations EF Core"

actor "Développeur" as Dev

package "Code Source" {
  [Modèles C#] as Models
  folder "Migrations" {
    [Migration 1]
    [Migration 2]
  }
}

database "Base de Données" as DB {
  [Table __EFMigrationsHistory] as HistoryTable
}

Dev -> Models : 1. Modifie le code
Dev -> "dotnet ef" : 2. Crée une migration
"dotnet ef" -> Models : Compare
"dotnet ef" -> "Migration 2" : Génère le code\nde la migration
Dev -> "dotnet ef" : 3. Applique la migration
"dotnet ef" -> DB : Exécute le SQL
"dotnet ef" -> HistoryTable : Enregistre que la\nmigration 2 a été appliquée
@enduml
```

<note>
EF Core utilise une table spéciale dans votre base de données, nommée `__EFMigrationsHistory`, pour savoir quelles migrations ont déjà été appliquées et ne pas les rejouer.
</note>

### Mise en pratique dans le `CatalogService`

Mettons en place EF Core et créons notre première migration pour la table `Products`.

<procedure title="Configuration d'EF Core et première migration">

1. **Installez les paquets NuGet**
   Nous avons besoin du "provider" EF Core pour la base de données de notre choix (nous utiliserons SQLite pour sa
   simplicité en développement local) et des outils de design.

   ```bash
   # Dans le répertoire src/CatalogService
   dotnet add package Microsoft.EntityFrameworkCore.Sqlite
   dotnet add package Microsoft.EntityFrameworkCore.Design
   ```

   Il nous faut aussi l'outil en ligne de commande `dotnet-ef`. Il s'installe globalement ou localement. Pour une
   installation locale au projet :

   ```bash
   dotnet new tool-manifest # Si c'est la première fois
   dotnet tool install dotnet-ef
   ```

2. **Créez le `DbContext`**
   Le `DbContext` est le cœur d'EF Core. C'est la session avec la base de données qui vous permet de requêter et de
   sauvegarder des données. Créez un dossier `Data` et un fichier `CatalogDbContext.cs`.

   ```c#
   // src/CatalogService/Data/CatalogDbContext.cs
   using CatalogService.Models;
   using Microsoft.EntityFrameworkCore;

   namespace CatalogService.Data;

   public class CatalogDbContext : DbContext
   {
       public CatalogDbContext(DbContextOptions<CatalogDbContext> options) 
           : base(options)
       {
       }

       // Définit une table "Products" basée sur notre modèle Product
       public DbSet<Product> Products { get; set; }
   }
   ```

3. **Configurez le `DbContext` dans `Program.cs`**
   Nous devons dire à notre application comment se connecter à la base de données.

   ```c#
   // src/CatalogService/Program.cs
   using CatalogService.Data;
   using Microsoft.EntityFrameworkCore;

   // ...
   var builder = WebApplication.CreateBuilder(args);
   
   // --- DEBUT CONFIGURATION EF CORE ---
   var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");
   builder.Services.AddDbContext<CatalogDbContext>(options =>
       options.UseSqlite(connectionString));
   // --- FIN CONFIGURATION EF CORE ---

   // ...
   ```

4. **Ajoutez la chaîne de connexion dans `appsettings.json`**

   ```json
   // src/CatalogService/appsettings.json
   {
     // ...,
     "ConnectionStrings": {
       "DefaultConnection": "Data Source=catalog.db"
     }
   }
   ```
   Cela va créer un fichier de base de données SQLite nommé `catalog.db` à la racine du projet.

5. **Créez votre première migration**
   Ouvrez un terminal à la racine du projet `CatalogService` (`src/CatalogService`) et exécutez :

   ```bash
   dotnet ef migrations add InitialCreate
   ```
   `InitialCreate` est le nom que nous donnons à cette migration. Un dossier `Migrations` sera créé avec un fichier
   décrivant comment créer la table `Products`.

6. **Appliquez la migration**
   Pour créer la base de données et la table, exécutez :

   ```bash
   dotnet ef database update
   ```
   Et voilà ! Un fichier `catalog.db` est apparu, contenant une table `Products` prête à l'emploi.

</procedure>

### Stratégies de déploiement des migrations

Comment appliquer les migrations en production ?

* **Au démarrage de l'application (déconseillé en prod) :** On peut ajouter `context.Database.Migrate()` dans le
  `Program.cs`. C'est simple pour le développement, mais risqué en production. Si vous avez plusieurs instances de votre
  service qui démarrent en même temps, elles pourraient toutes essayer d'appliquer la migration simultanément.
* **Via des scripts SQL :** Vous pouvez générer des scripts SQL à partir de vos migrations (
  `dotnet ef migrations script`) et les donner à un administrateur de base de données (DBA) pour qu'il les exécute.
  C'est une approche sûre dans les environnements contrôlés.
* **Via un pipeline de déploiement CI/CD :** C'est l'approche la plus courante. Une étape de votre pipeline de
  déploiement se charge d'exécuter la commande `dotnet ef database update` contre la base de données de production juste
  avant de déployer la nouvelle version de l'application.

### Exercice 11 : Faire évoluer le modèle `Product`

Le métier vous demande d'ajouter une nouvelle information pour chaque produit : une date de création.

**Votre tâche :**

1. Ajoutez une nouvelle propriété `DateTime CreatedDate { get; set; }` à votre classe `Models/Product.cs`.
2. Créez une nouvelle migration nommée `AddCreatedDateToProduct`.
3. Examinez le fichier de migration généré. Vous devriez y voir une méthode `Up` avec un
   `migrationBuilder.AddColumn(...)`.
4. Appliquez cette nouvelle migration à votre base de données.
5. (Optionnel) Utilisez un outil de visualisation de base de données pour SQLite pour vérifier que la nouvelle colonne a
   bien été ajoutée à votre table `Products`.

#### Correction exercice 11 {collapsible="true"}

1. **Modification du modèle `Product.cs`**
   ```c#
   // src/CatalogService/Models/Product.cs
   public class Product
   {
       public int Id { get; set; }
       public string Name { get; set; }
       public string? Description { get; set; }
       public decimal Price { get; set; }
       public int Stock { get; set; }
       public DateTime CreatedDate { get; set; } // Nouvelle propriété
   }
   ```

2. **Création de la migration**
   Dans le terminal (à la racine de `CatalogService`) :
   ```bash
   dotnet ef migrations add AddCreatedDateToProduct
   ```

3. **Examen du fichier de migration**
   Un nouveau fichier `..._AddCreatedDateToProduct.cs` est apparu dans le dossier `Migrations`. Son contenu ressemble à
   ceci :
   ```c#
   protected override void Up(MigrationBuilder migrationBuilder)
   {
       migrationBuilder.AddColumn<DateTime>(
           name: "CreatedDate",
           table: "Products",
           type: "TEXT", // Type de données pour SQLite
           nullable: false,
           defaultValue: new DateTime(1, 1, 1, 0, 0, 0, 0, DateTimeKind.Unspecified));
   }

   protected override void Down(MigrationBuilder migrationBuilder)
   {
       migrationBuilder.DropColumn(
           name: "CreatedDate",
           table: "Products");
   }
   ```

4. **Application de la migration**
   ```bash
   dotnet ef database update
   ```
   La commande applique uniquement la nouvelle migration, car elle sait que `InitialCreate` a déjà été appliquée.

5. **Vérification**
   Avec un outil comme "DB Browser for SQLite", en ouvrant le fichier `catalog.db`, vous pouvez voir que la table
   `Products` a maintenant une colonne `CreatedDate`.

### Conclusion de ce chapitre

La gestion des migrations n'a plus de secrets pour vous. Vous savez comment faire évoluer la structure de votre base de
données de manière fiable, reproductible et versionnée, main dans la main avec votre code C#. C'est une compétence
absolument essentielle pour la maintenance à long terme de n'importe quelle application.

Maintenant que nos services peuvent stocker des données et faire évoluer leur structure, il nous reste un dernier grand
défi conceptuel à aborder dans ce module : comment maintenir la cohérence de nos données à travers plusieurs services ?