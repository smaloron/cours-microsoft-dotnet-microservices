# Gestion de la Configuration Distribuée

Dans les modules précédents, nous avons configuré nos services en utilisant les fichiers `appsettings.json` et des
variables d'environnement dans notre `docker-compose.yml`. C'est une approche parfaite pour le développement local. Mais
imaginez maintenant que nous passions en production. Nous n'aurons pas une seule instance de notre `CatalogService`,
mais peut-être 5, 10, voire 50 instances réparties sur plusieurs serveurs.

**Le problème :** Un jour, l'URL d'une API externe que vous appelez change. Ou vous décidez d'ajuster le niveau de log
de `Information` à `Warning` pour réduire le bruit. Allez-vous mettre à jour le fichier de configuration et redéployer
50 conteneurs ? C'est lent, risqué et ingérable.

### L'analogie de la chaîne de restaurants

Imaginez que vous êtes le propriétaire d'une chaîne de 100 fast-foods. Chaque restaurant a besoin de connaître le "
message du jour" à afficher sur ses écrans.

* **L'approche `appsettings.json` :** C'est comme si vous deviez appeler personnellement chacun des 100 managers de
  restaurant tous les matins pour leur dicter le message du jour. S'il y a une faute de frappe, vous devez tous les
  rappeler. C'est inefficace et source d'erreurs.
* **L'approche de la configuration distribuée :** Vous mettez en place un **siège social** (
  `service de configuration centralisé`). Le message du jour est défini **une seule fois** au siège social. Chaque
  matin, l'ordinateur de chaque restaurant se connecte automatiquement au siège social pour télécharger le message du
  jour.
    * **Centralisation :** Vous mettez à jour la configuration en un seul endroit.
    * **Cohérence :** Tous les restaurants affichent le même message.
    * **Mise à jour dynamique :** Si vous changez le message à midi, les ordinateurs des restaurants peuvent être
      configurés pour vérifier les mises à jour toutes les heures et s'actualiser automatiquement, **sans avoir besoin
      de redémarrer**.

### Qu'est-ce que la Gestion de la Configuration Distribuée ?

C'est une approche qui consiste à **externaliser la configuration** de vos applications de leurs fichiers locaux vers un
**service centralisé et hautement disponible**.

Au lieu que la configuration soit embarquée avec l'application, l'application, à son démarrage, va interroger ce service
externe pour récupérer ses paramètres.

### Les Acteurs Principaux

Il existe de nombreuses solutions pour mettre en place ce pattern. Voici quelques-unes des plus populaires :

* **Azure App Configuration :** Un service managé sur Azure, parfaitement intégré à l'écosystème .NET. Il offre des
  fonctionnalités avancées comme les "feature flags" (bascules de fonctionnalités) et la gestion des configurations par
  environnement (Dev, Staging, Prod).
* **HashiCorp Consul :** Un outil open-source très puissant qui va au-delà de la configuration (il gère aussi la
  découverte de services, le service mesh, etc.).
* **AWS Systems Manager Parameter Store :** L'équivalent AWS d'Azure App Configuration.
* **Spring Cloud Config Server :** Une solution populaire dans l'écosystème Java, souvent basée sur un dépôt Git comme
  source de vérité pour la configuration.

### Comment ça marche en ASP.NET Core ?

Le système de configuration d'ASP.NET Core est incroyablement flexible et extensible. Il est conçu comme une pile de "
fournisseurs" (providers). Par défaut, il lit les `appsettings.json`, puis les variables d'environnement, puis les
arguments de ligne de commande, chaque fournisseur pouvant surcharger les valeurs du précédent.

Pour utiliser un service de configuration centralisé, il suffit d'ajouter un **nouveau fournisseur** au tout début de
cette pile.

<procedure title="Intégration d'Azure App Configuration (Exemple conceptuel)">

1. **Installez le paquet NuGet**
   ```bash
   dotnet add package Microsoft.Extensions.Configuration.AzureAppConfiguration
   ```

2. **Configurez le nouveau fournisseur dans `Program.cs`**
   La configuration se fait très tôt, lors de la construction du `WebApplicationBuilder`, en modifiant la source de
   configuration.

   ```c#
   // Dans Program.cs
   var builder = WebApplication.CreateBuilder(args);

   // --- DEBUT CONFIGURATION EXTERNALISEE ---
   var connectionString = builder.Configuration.GetConnectionString("AppConfig");
   
   // Ajoute Azure App Configuration comme source de configuration
   builder.Configuration.AddAzureAppConfiguration(options =>
   {
       options.Connect(connectionString)
              // Permet de rafraîchir la configuration dynamiquement
              .ConfigureRefresh(refresh =>
              {
                  refresh.Register("SentinelKey", refreshAll: true)
                         .SetCacheExpiration(TimeSpan.FromMinutes(5));
              });
   });
   
   // On ajoute le service de middleware pour le rafraîchissement
   builder.Services.AddAzureAppConfiguration();
   // --- FIN CONFIGURATION EXTERNALISEE ---
   
   // ... Le reste de votre configuration (services.AddControllers, etc.)
   // va maintenant lire les valeurs depuis Azure App Configuration !

   var app = builder.Build();

   // ...
   // Ajoute le middleware qui va vérifier les mises à jour
   app.UseAzureAppConfiguration(); 
   // ...
   ```

3. **Utilisez la configuration comme d'habitude**
   Pour le reste de votre code, **rien ne change**. Que vous fassiez `_configuration["MySetting"]` ou que vous utilisiez
   le pattern "Options" (`IOptions<T>`), le système de configuration de .NET ira chercher la valeur de manière
   transparente auprès du fournisseur que vous avez ajouté.

</procedure>

```plantuml
@startuml
skinparam monochrome true
title "Flux de Configuration Distribuée"

cloud "Service de Configuration Centralisé\n(ex: Azure App Configuration)" as CentralConfig {
  [Clé: 'LogLevel', Valeur: 'Information']
  [Clé: 'Feature:NewUI', Valeur: 'true']
}

package "Microservices" {
    [Instance 1] as S1
    [Instance 2] as S2
    [Instance 3] as S3
}

' Phase 1
S1 --u--> CentralConfig : 1. Récupère la configuration au démarrage
S2 --u--> CentralConfig : 1. Récupère la configuration
S3 --u--> CentralConfig : 1. Récupère la configuration

' Phase 2
actor Admin
Admin -down-> CentralConfig : 2. Met à jour 'LogLevel' à 'Warning'

' Phase 3
S1 .up.> CentralConfig : 3. Détecte la mise à jour (Polling/Push)
S2 .up.> CentralConfig : 3. Détecte la mise à jour
S3 .up.> CentralConfig : 3. Détecte la mise à jour

note bottom of S3
  Les services appliquent la nouvelle
  configuration sans redémarrer.
end note
@enduml
```

![config-flux.svg](config-flux.svg)


### Avantages de la Configuration Distribuée

* **Gestion centralisée :** Un seul endroit pour gérer la configuration de tous vos services et environnements.
* **Mises à jour dynamiques :** Possibilité de changer le comportement de vos applications en production sans
  redéploiement (très puissant pour les "feature flags" ou les ajustements d'urgence).
* **Audit et historisation :** La plupart des outils gardent un historique des changements de configuration, vous
  permettant de savoir qui a changé quoi et quand.
* **Séparation des préoccupations :** Le code de l'application est découplé de la configuration de l'environnement sur
  lequel il tourne.

### Exercice : Conception d'une stratégie de configuration

Vous avez trois environnements : `Développement`, `Staging` et `Production`. Votre `OrderService` a besoin d'une chaîne
de connexion à sa base de données et de l'URL du `CatalogService`. Ces valeurs sont différentes pour chaque
environnement.

**Votre tâche :**
Décrivez comment vous utiliseriez un service de configuration centralisé (comme Azure App Configuration) pour gérer
cette situation. Comment les clés de configuration pourraient-elles être nommées pour différencier les environnements ?

#### Correction exercice {collapsible="true"}

1. **Stockage dans le service centralisé :**
   On stockerait toutes les configurations dans le service central. On utiliserait une convention de nommage ou les
   fonctionnalités de "labels" (étiquettes) du service pour gérer les environnements.

    * **Approche par préfixe de clé :**
        * `OrderService:Staging:DatabaseConnectionString` = "..."
        * `OrderService:Staging:CatalogServiceUrl` = "http://cat-staging.api"
        * `OrderService:Production:DatabaseConnectionString` = "..."
        * `OrderService:Production:CatalogServiceUrl` = "http://cat-prod.api"

    * **Approche par "Labels" (préférée dans Azure App Configuration) :**
      On crée des "labels" pour chaque environnement (`Development`, `Staging`, `Production`).
        * Clé: `OrderService:DatabaseConnectionString`, Label: `Staging`, Valeur: "..."
        * Clé: `OrderService:DatabaseConnectionString`, Label: `Production`, Valeur: "..."
        * Clé: `OrderService:CatalogServiceUrl`, Label: `Staging`, Valeur: "..."
        * Clé: `OrderService:CatalogServiceUrl`, Label: `Production`, Valeur: "..."

2. **Configuration du microservice :**
    * Au démarrage, le `OrderService` aurait besoin de savoir dans quel environnement il s'exécute. Cette information
      est généralement fournie par une variable d'environnement unique, `ASPNETCORE_ENVIRONMENT`.
    * Le code de démarrage lirait cette variable (ex: "Production").
    * Il se connecterait ensuite au service de configuration centralisé en lui demandant de charger toutes les clés *
      *sans label** (pour les valeurs communes) ET toutes les clés avec le **label "Production"**.
    * Le système de configuration de .NET fusionnerait ces valeurs, celles avec le label de l'environnement surchargeant
      les valeurs communes.

De cette manière, le même artefact de déploiement (la même image Docker) peut être déployé sur n'importe quel
environnement, et il adoptera la bonne configuration dynamiquement au démarrage.

### Conclusion de ce chapitre

La gestion de la configuration est un problème qui devient rapidement complexe avec la multiplication des services et
des environnements. En externalisant votre configuration vers un service centralisé, vous adoptez une solution robuste,
scalable et flexible qui simplifiera considérablement vos opérations de déploiement et de maintenance. C'est une
pratique essentielle pour une gestion professionnelle d'une architecture microservices.