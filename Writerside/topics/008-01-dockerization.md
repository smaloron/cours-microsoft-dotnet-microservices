# Dockerisation de Chaque Service

Avant de pouvoir orchestrer nos services, nous devons les "empaqueter" dans un format standardisé, portable et isolé.
C'est le rôle de Docker. Nous allons apprendre à créer une **image Docker** pour chacun de nos microservices ASP.NET
Core.

### Docker : Un bref rappel des concepts

* **Image Docker :** C'est un **plan de construction**, un modèle en lecture seule qui contient tout ce dont une
  application a besoin pour s'exécuter : le code de l'application, les dépendances (comme le runtime .NET), les
  bibliothèques système, les variables d'environnement, etc. Une image est construite en suivant les instructions d'un
  fichier spécial appelé `Dockerfile`.
* **Conteneur Docker :** C'est une **instance exécutable** d'une image. C'est un processus léger et isolé qui tourne sur
  la machine hôte. Vous pouvez lancer des dizaines de conteneurs à partir de la même image.

**L'analogie de la recette de gâteau**

* Le `Dockerfile` est la **recette** que vous écrivez.
* L'image Docker est le **moule à gâteau pré-rempli** avec toutes les couches de pâte, de crème, etc., prêtes à être
  cuites. C'est portable, vous pouvez en donner une copie à vos amis.
* Le conteneur Docker est le **gâteau cuit et prêt à être mangé**. C'est le résultat final, vivant et consommable.

### Le `Dockerfile` : La recette de notre service

Un `Dockerfile` est un simple fichier texte qui contient une série d'instructions, exécutées séquentiellement, pour
construire une image Docker. Pour une application ASP.NET Core, un `Dockerfile` moderne utilise une technique très
importante : les **"multi-stage builds"** (constructions multi-étapes).

**Pourquoi les "multi-stage builds" ?**
Pour compiler notre application .NET, nous avons besoin du **SDK .NET**, qui est très volumineux (plusieurs centaines de
Mo). Mais pour simplement *exécuter* l'application compilée, nous n'avons besoin que du **Runtime .NET**, qui est
beaucoup plus petit (quelques dizaines de Mo).

Un "multi-stage build" nous permet d'utiliser une grosse image avec le SDK pour compiler notre code, puis de copier
uniquement les fichiers compilés (les DLLs) dans une nouvelle image, toute petite, basée sur le runtime. Le résultat est
une image de production finale qui est légère, plus sécurisée (car elle ne contient pas d'outils de compilation) et plus
rapide à télécharger.

### Création d'un `Dockerfile` optimisé

Créons un `Dockerfile` pour notre `CatalogService`. Le même fichier pourra être adapté pour tous nos autres services.

<procedure title="Création du Dockerfile pour CatalogService">

1. **Créez le fichier `Dockerfile`**
   À la **racine** du projet `CatalogService` (`src/CatalogService`), créez un fichier nommé `Dockerfile` (sans
   extension).

2. **Remplissez le `Dockerfile` avec les instructions**
   ```docker
   # --- Etape 1 : Build ---
   # Utilise l'image officielle du SDK .NET 8 comme base.
   # L'alias "build" nous permettra de nous y référer plus tard.
   FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
   WORKDIR /src

   # Copie les fichiers .csproj et restaure les dépendances NuGet.
   # On fait cela en premier pour profiter du cache Docker.
   # Tant que les .csproj ne changent pas, cette couche ne sera pas reconstruite.
   COPY ["CatalogService.csproj", "."]
   RUN dotnet restore "./CatalogService.csproj"

   # Copie le reste du code source
   COPY . .
   WORKDIR "/src/."

   # Compile l'application en mode Release. Les DLLs seront dans /app/build.
   RUN dotnet build "CatalogService.csproj" -c Release -o /app/build

   # --- Etape 2 : Publish ---
   # Publie l'application, ce qui inclut toutes ses dépendances.
   FROM build AS publish
   RUN dotnet publish "CatalogService.csproj" -c Release -o /app/publish /p:UseAppHost=false

   # --- Etape 3 : Final ---
   # Utilise l'image beaucoup plus légère du runtime ASP.NET.
   FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
   WORKDIR /app
   
   # Copie uniquement les fichiers publiés de l'étape "publish".
   COPY --from=publish /app/publish .
   
   # Le port que le conteneur exposera.
   EXPOSE 8080
   
   # La commande à exécuter au démarrage du conteneur.
   ENTRYPOINT ["dotnet", "CatalogService.dll"]
   ```

   <note>
   Nous utilisons `EXPOSE 8080`. C'est une convention pour les applications conteneurées. Nous mapperons ce port interne au port externe de notre choix (ex: 5001) plus tard avec Docker Compose.
   </note>

3. **Créez un fichier `.dockerignore`**
   Pour éviter de copier des fichiers inutiles (comme `bin` et `obj`) dans notre image, créez un fichier `.dockerignore`
   à côté de votre `Dockerfile`.
   ```
   **/bin/
   **/obj/
   ```

</procedure>

### Construire et Lancer le Conteneur

Maintenant que nous avons la recette, construisons l'image et lançons le conteneur.

<procedure title="Build et Run de l'image Docker">

1. **Construisez l'image Docker**
   Ouvrez un terminal à la racine du projet `CatalogService` (là où se trouve le `Dockerfile`) et exécutez :
   ```bash
   docker build -t catalog-service .
   ```
    * `docker build` : la commande pour construire une image.
    * `-t catalog-service` : "tag" (nomme) notre image `catalog-service`.
    * `.` : indique que le contexte de build (les fichiers à utiliser) est le dossier actuel.

2. **Lancez un conteneur à partir de l'image**
   Une fois le build terminé, exécutez :
   ```bash
   docker run -d -p 5001:8080 --name catalog-api catalog-service
   ```
    * `docker run` : la commande pour lancer un conteneur.
    * `-d` : mode "detached" (le conteneur tourne en arrière-plan).
    * `-p 5001:8080` : **mappe** le port `5001` de votre machine hôte au port `8080` exposé par le conteneur.
    * `--name catalog-api` : donne un nom à notre conteneur en cours d'exécution.
    * `catalog-service` : le nom de l'image à utiliser.

3. **Testez !**
   Ouvrez votre navigateur ou Postman et allez sur `http://localhost:5001/api/products` (ou `/swagger`). Votre service
   répond, mais cette fois, il ne s'exécute pas directement sur votre machine, mais dans un **conteneur Docker isolé** !

</procedure>

### Exercice 25 : Dockeriser le `OrderService`

**Votre tâche :**

1. Créez un `Dockerfile` et un fichier `.dockerignore` pour le projet `OrderService`.
    * **Indice :** Le `Dockerfile` sera presque identique à celui du `CatalogService`. Vous n'aurez qu'à remplacer les
      occurrences de `CatalogService.csproj` par `OrderService.csproj` et `CatalogService.dll` par `OrderService.dll`.
2. Construisez l'image Docker pour le `OrderService`. Nommez-la `order-service`.
3. Lancez un conteneur à partir de cette image. Assurez-vous de le mapper sur un port différent, par exemple `5002`.
    * **Défi :** Comment le `OrderService` (qui tourne dans un conteneur) peut-il maintenant appeler le
      `CatalogService` (qui tourne dans un autre conteneur) ? L'adresse `localhost` ne fonctionnera plus de la même
      manière. C'est un problème que Docker Compose résoudra pour nous. Pour l'instant, contentez-vous de lancer le
      conteneur.

#### Correction exercice 25 {collapsible="true"}

1. **`Dockerfile` pour `OrderService`**
   Le fichier est une copie de celui du `CatalogService`, avec les noms de projet et de DLL changés :
2. 
   ```docker
   # ... (les mêmes étapes)
   COPY ["OrderService.csproj", "."]
   RUN dotnet restore "./OrderService.csproj"
   # ...
   RUN dotnet build "OrderService.csproj" -c Release -o /app/build
   # ...
   RUN dotnet publish "OrderService.csproj" -c Release -o /app/publish /p:UseAppHost=false
   # ...
   ENTRYPOINT ["dotnet", "OrderService.dll"]
   ```

2. **Commande de build**
   (Dans le dossier `src/OrderService`)
   ```bash
   docker build -t order-service .
   ```

3. **Commande de lancement**
   ```bash
   docker run -d -p 5002:8080 --name orders-api order-service
   ```
   Vous pouvez vérifier que le service est en vie en accédant à l'un de ses endpoints qui ne dépend pas d'un autre
   service (par exemple, `/health/live`). L'appel au `CatalogService` échouera, car depuis l'intérieur du conteneur
   `orders-api`, `localhost` fait référence au conteneur lui-même, pas à la machine hôte où le conteneur `catalog-api`
   est en cours d'exécution.

### Conclusion de ce chapitre

Vous savez maintenant comment prendre n'importe laquelle de vos applications ASP.NET Core et l'empaqueter dans une image
Docker légère et optimisée. C'est la première étape, et la plus importante, vers un déploiement moderne et
reproductible.

Vous avez aussi touché du doigt le prochain défi : comment faire en sorte que tous ces conteneurs, y compris ceux de
notre infrastructure comme RabbitMQ, puissent démarrer, se trouver et communiquer facilement ? C'est le rôle de Docker
Compose, que nous allons explorer dans le chapitre suivant.