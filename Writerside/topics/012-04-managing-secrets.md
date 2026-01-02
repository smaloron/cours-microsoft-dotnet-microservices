# Gestion des Secrets

Dans le chapitre précédent, nous avons vu comment centraliser notre configuration. Cependant, toutes les configurations
ne sont pas égales. Une valeur indiquant le niveau de log n'a pas la même sensibilité qu'une **chaîne de connexion à la
base de données**, une **clé d'API pour un service de paiement**, ou le **secret utilisé pour signer nos jetons JWT**.

Ces informations sont des **secrets**. S'ils tombent entre de mauvaises mains, ils peuvent compromettre l'intégralité de
votre système. Les traiter comme de simples valeurs de configuration est l'une des erreurs de sécurité les plus
courantes et les plus graves.

### L'analogie de la clé de votre maison

Imaginez la configuration de votre vie quotidienne.

* **Configuration non sensible :** Votre adresse postale, votre liste de courses, le nom de votre FAI. Si quelqu'un
  trouve cette liste, c'est ennuyeux, mais pas catastrophique. C'est votre `appsettings.json`.
* **Secret :** La **clé de votre porte d'entrée**.

Comment gérez-vous cette clé ?

* **Approche non sécurisée (hardcoding) :** Vous l'accrochez autour de votre cou avec une étiquette "Clé de la maison".
  C'est l'équivalent de mettre un mot de passe en clair dans votre code source.
* **Approche un peu meilleure (fichier de config) :** Vous la laissez sous le paillasson. C'est l'équivalent de la
  mettre en clair dans un `appsettings.json`. C'est facile à trouver pour quiconque a accès à votre "maison" (le
  serveur, le dépôt de code).
* **Approche sécurisée (Secret Manager) :** Vous ne la gardez pas sur vous. Vous la déposez dans un **coffre-fort à la
  banque** (`un Secret Vault`). Pour l'utiliser, vous devez vous rendre à la banque, prouver votre identité de manière
  très stricte (carte d'identité, signature), et la banque vous remet la clé temporairement. Vous ne la laissez jamais
  traîner.

La **gestion des secrets** consiste à traiter vos secrets applicatifs avec le même niveau de rigueur que la clé de votre
maison, en utilisant un "coffre-fort" numérique.

### Pourquoi les secrets ne doivent JAMAIS être dans le code ou la configuration

1. **Exposition dans le code source :** Si vous commitez un secret dans votre dépôt Git, il est là **pour toujours**.
   Même si vous le supprimez dans un commit ultérieur, il reste dans l'historique de Git, accessible à quiconque a accès
   au dépôt.
2. **Exposition dans les artefacts de déploiement :** Si un secret est dans `appsettings.json`, il se retrouve en clair
   dans votre image Docker. Toute personne pouvant accéder à l'image peut extraire le secret.
3. **Manque de contrôle d'accès :** Tous les développeurs qui ont accès au code peuvent voir tous les secrets de
   production. Ce n'est pas souhaitable (principe du moindre privilège).
4. **Difficulté de rotation :** Si une clé d'API est compromise, vous devez la "roter" (la changer). Si elle est
   hardcodée, cela implique de modifier le code, de recompiler, de retester et de redéployer toute l'application. C'est
   un processus lourd et lent.

### La Solution : Le Coffre-Fort de Secrets (Secret Vault)

La bonne pratique est d'utiliser un service spécialisé dans le stockage et la gestion des secrets. Ces outils offrent :

* **Stockage chiffré :** Les secrets sont toujours chiffrés au repos.
* **Contrôle d'accès fin (IAM) :** Vous pouvez définir des politiques très précises : "Seulement le microservice
  `PaymentService` en production a le droit de lire la clé d'API de Stripe".
* **Audit :** Chaque accès à un secret est journalisé. Vous savez qui a accédé à quoi et quand.
* **Rotation facilitée :** Vous pouvez mettre à jour un secret dans le coffre-fort, et les applications le récupéreront
  à leur prochain redémarrage (ou dynamiquement).

**Les outils les plus courants :**

* **Développement Local :** .NET fournit un outil appelé **"User Secrets"** qui stocke les secrets dans un fichier JSON
  sur votre machine, en dehors du dossier de votre projet, pour ne jamais les commiter par erreur.
* **Production :**
    * **Azure Key Vault**
    * **AWS Secrets Manager**
    * **Google Cloud Secret Manager**
    * **HashiCorp Vault** (solution open-source très populaire, peut être auto-hébergée).

### Le Flux d'Utilisation en Production

Le flux est très similaire à celui de la configuration distribuée, mais avec une étape d'authentification de l'
application elle-même.

1. **Identité Managée :** Dans un environnement cloud, on assigne une **identité** à l'application elle-même (ex: "
   Managed Identity" sur Azure, "IAM Role" sur AWS). L'application n'a pas de mot de passe ; le cloud sait qui elle est.
2. **Accès au Vault :** On donne à cette identité managée la permission de lire certains secrets dans le Key Vault.
3. **Démarrage de l'application :** Au démarrage, l'application s'authentifie auprès du service de secrets en utilisant
   son identité managée.
4. **Récupération des secrets :** Si l'authentification réussit, elle récupère les secrets dont elle a besoin.
5. **Utilisation :** Les secrets sont chargés en mémoire et injectés dans l'application via le système de configuration
   de .NET, exactement comme les autres configurations. Ils ne sont jamais écrits sur le disque.

```plantuml
@startuml
skinparam monochrome true
title "Flux de Récupération de Secrets"

' Dans un diagramme de séquence, on utilise "box" pour regrouper les éléments du Cloud
box "Cloud Provider (ex: Azure)" #F9F9F9
    participant "Microservice App" as App
    participant "Managed Identity" as MI
    database "Secret Vault\n(Key Vault)" as Vault
end box

== Phase d'Authentification ==

App -> MI : 1. "Qui suis-je ?"
activate MI
MI --> App : 2. "Tu es l'identité XYZ"
deactivate MI

== Phase de Récupération (Démarrage) ==

App -> Vault : 3. "Je suis XYZ, donne-moi 'DbPassword'"
activate Vault
note right of Vault : Vérifie les permissions\nconfigurées par l'admin

Vault --> App : 4. Retourne le secret
deactivate Vault

App -> App : 5. Utilise le secret en mémoire
@enduml
```

### Mise en pratique avec les "User Secrets" en Développement

<procedure title="Utiliser les User Secrets pour notre clé JWT">
Dans notre `ApiGateway`, nous avons mis le secret JWT dans `appsettings.json`. C'est une mauvaise pratique, même en développement. Déplaçons-le.

1. **Initialisez les User Secrets pour le projet**
   Ouvrez un terminal dans le répertoire `src/ApiGateway` et exécutez :
   ```bash
   dotnet user-secrets init
   ```
   Cela va ajouter un élément `<UserSecretsId>` dans votre fichier `.csproj`.

2. **Stockez le secret**
   Exécutez la commande suivante pour stocker notre clé JWT dans le gestionnaire de secrets local :
   ```bash
   dotnet user-secrets set "Jwt:Key" "CeciEstUnSecretPartageEntreLIdentiteEtLaGatewayTresLong"
   ```

3. **Vérifiez le code de `Program.cs`**
   Par défaut, le `WebApplication.CreateBuilder(args)` **charge automatiquement** les "User Secrets" en environnement de
   développement. Vous n'avez donc **aucun code à changer**. `builder.Configuration["Jwt:Key"]` va maintenant lire la
   valeur depuis le gestionnaire de secrets.

4. **Nettoyez `appsettings.json`**
   Vous pouvez maintenant supprimer en toute sécurité la section `Jwt` de votre fichier `appsettings.json`. Votre secret
   n'est plus dans votre dépôt de code !

</procedure>

### Exercice : Externaliser la chaîne de connexion

Votre `CatalogService` a sa chaîne de connexion SQLite dans son `appsettings.json`. C'est une information sensible qui
ne devrait pas être commitée.

**Votre tâche :**
En utilisant la même procédure que ci-dessus, déplacez la chaîne de connexion du `CatalogService` de son
`appsettings.json` vers les **User Secrets**. Vérifiez que l'application continue de fonctionner correctement après le
changement.

#### Correction exercice {collapsible="true"}

1. **Dans le terminal (répertoire `src/CatalogService`) :**
   ```bash
   # Étape 1 : Initialiser les secrets pour ce projet (si pas déjà fait)
   dotnet user-secrets init

   # Étape 2 : Définir le secret
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Data Source=catalog.db"
   ```
2. **Dans le fichier `src/CatalogService/appsettings.json` :**
    * Supprimez complètement la section `ConnectionStrings`.

3. **Test :**
    * Lancez le `CatalogService`. Il devrait démarrer sans erreur et être capable de se connecter à sa base de données,
      car le système de configuration de .NET a lu la valeur de manière transparente depuis le gestionnaire de secrets
      local.

### Conclusion de ce chapitre

La gestion des secrets est un pilier non négociable de la sécurité applicative. Vous avez appris pourquoi les secrets ne
doivent jamais être mélangés avec le code ou la configuration ordinaire. Vous comprenez le principe d'un "coffre-fort"
de secrets et comment vos applications peuvent s'y authentifier de manière sécurisée pour récupérer les informations
sensibles dont elles ont besoin. En maîtrisant l'utilisation des **User Secrets** en développement et en comprenant le
concept des **Vaults** en production, vous avez fait un pas de géant vers la construction d'applications réellement
sécurisées.