# Module 4 : Conclusion

Félicitations pour avoir terminé ce module intense et crucial ! Vous avez fait un pas de géant : vos services ne sont
plus des îles isolées, ils sont désormais capables de dialoguer, et surtout, de le faire de manière intelligente et
résiliente. Vous avez appris à anticiper l'échec, ce qui est la marque d'un développeur de systèmes distribués aguerri.

### Ce que vous avez accompli

Reprenons notre analogie de l'aire de restauration. Vos stands savent maintenant communiquer entre eux.

* Vous avez mis en place une **ligne téléphonique directe et efficace** entre les stands (`HttpClientFactory` et clients
  typés), en vous assurant de gérer la flotte de "camions de livraison" de manière optimale.
* Plus important encore, vous avez appris à vos employés à ne pas paniquer en cas de problème. Ils savent maintenant :
    * **Rappeler si la ligne est occupée** (`Retry`), donnant une chance au stand distant de se libérer.
    * **Arrêter d'appeler un stand manifestement fermé** (`Circuit Breaker`), pour ne pas perdre de temps et lui
      permettre de rouvrir en paix.
    * **Ne pas attendre indéfiniment au téléphone** (`Timeout`), pour ne pas bloquer toute la file de clients.

Vous avez transformé une simple communication en une conversation robuste, capable de résister aux aléas du quotidien.
C'est la différence entre un système qui s'effondre à la moindre anicroche et un système qui continue de fonctionner,
même dans des conditions dégradées.

### Auto-évaluation

Prenez un moment pour évaluer votre compréhension des concepts de résilience. Ces notions sont fondamentales pour la
suite.

**Questions à choix multiples**

1. Pourquoi est-il déconseillé d'utiliser `new HttpClient()` pour chaque appel API ?
    * a) Parce que `HttpClient` est une classe obsolète.
    * b) Pour éviter le risque d'épuisement des sockets ("socket exhaustion") sous forte charge.
    * c) Parce que cela ne permet pas de faire des appels asynchrones.
    * d) Parce que ce n'est pas compatible avec Polly.

2. Quel est le rôle principal de `IHttpClientFactory` ?
    * a) Gérer la journalisation (logging) des appels HTTP.
    * b) Gérer la compression des requêtes HTTP.
    * c) Gérer le cycle de vie et le pooling des `HttpClientMessageHandler` pour une utilisation efficace et robuste des
      `HttpClient`.
    * d) Chiffrer automatiquement toutes les communications HTTP.

3. Dans quel cas le pattern **Retry** est-il le plus approprié ?
    * a) Pour gérer une erreur de validation `400 Bad Request` renvoyée par un service.
    * b) Pour gérer une panne de service qui va durer plusieurs minutes.
    * c) Pour gérer une erreur réseau transitoire ou un service temporairement surchargé qui renvoie un
      `503 Service Unavailable`.
    * d) Pour gérer une erreur `404 Not Found`.

4. Quel est le principal objectif du pattern **Circuit Breaker** ?
    * a) Réessayer une opération qui a échoué.
    * b) Empêcher une application de faire des appels répétés à un service qui est probablement défaillant, afin de
      protéger les deux services.
    * c) Mettre fin à une opération qui prend trop de temps.
    * d) Authentifier les appels entre services.

5. Lors de la configuration de plusieurs politiques Polly avec `.AddPolicyHandler()`, dans quel ordre sont-elles
   exécutées ?
    * a) Du plus simple au plus complexe.
    * b) Dans l'ordre alphabétique de leur nom.
    * c) De la première ajoutée à la dernière ajoutée ("de gauche à droite").
    * d) De la dernière ajoutée à la première ajoutée ("de droite à gauche").

**Questions ouvertes**

6. Décrivez avec vos propres mots l'état "Half-Open" (semi-ouvert) d'un Circuit Breaker. Quel est son rôle ?
7. Votre service doit appeler une API externe connue pour être parfois très lente. Quel pattern Polly serait le plus
   important à mettre en place pour protéger votre propre service, et pourquoi ?
8. Qu'est-ce qu'un "client typé" (`Typed Client`) dans le contexte de `IHttpClientFactory`, et quel avantage principal
   apporte-t-il par rapport à l'utilisation directe de `_httpClientFactory.CreateClient()` ?

### Pour aller plus loin

La résilience est un domaine profond. Voici quelques pistes pour creuser davantage :

* **Le Pattern Fallback :** Polly permet aussi de définir une action de repli. Si un appel échoue après toutes les
  tentatives, au lieu de lancer une exception, vous pouvez exécuter un autre morceau de code (ex: retourner des données
  depuis un cache local).
* **Le Pattern Bulkhead (Cloisonnement) :** Imaginez les cloisons étanches d'un navire. Ce pattern vise à isoler les
  ressources (threads, connexions) utilisées pour appeler différents services, afin que la défaillance d'un service
  distant ne consomme pas toutes les ressources et ne fasse pas tomber votre propre service.
* **Chaos Engineering :** C'est la pratique d'injecter délibérément des pannes en production (de manière contrôlée !)
  pour vérifier que vos politiques de résilience fonctionnent comme prévu. Netflix est le pionnier de cette approche
  avec son outil "Chaos Monkey".

### Suggestions de projets pour pratiquer

* **Niveau Débutant :**
    * **Projet :** Ajouter une politique de Timeout à la configuration Polly existante.
    * **Piste technique :** Utilisez `.AddPolicyHandler(Policy.TimeoutAsync<HttpResponseMessage>(5))` pour ajouter un
      timeout de 5 secondes. Pour le tester, ajoutez un `await Task.Delay(10000);` dans un des endpoints du
      `CatalogService` pour simuler une réponse lente, et observez l'exception `TimeoutRejectedException` levée dans le
      `OrderService`.

* **Niveau Intermédiaire :**
    * **Projet :** Implémenter un Fallback simple.
    * **Piste technique :** Créez une nouvelle politique Polly de type `Fallback`. Si l'appel au `CatalogService`
      échoue, au lieu de retourner une erreur, faites en sorte que le `CatalogServiceClient` retourne un `ProductDto`
      par défaut, potentiellement lu depuis un cache en mémoire simple (un `Dictionary` statique).

* **Niveau Avancé :**
    * **Projet :** Centraliser la configuration Polly.
    * **Piste technique :** Si plusieurs services doivent appeler d'autres services, la configuration Polly va se
      répéter. Créez une bibliothèque de classes partagée (`SharedKernel` ou `Common`) qui contient des méthodes
      d'extension pour `IHttpClientBuilder` (ex: `.AddDefaultResiliencePolicies()`). Ainsi, tous vos services pourront
      partager et réutiliser la même configuration de résilience standardisée.

Nos services savent maintenant discuter de manière robuste. Mais la communication synchrone crée un couplage temporel :
les deux services doivent être disponibles en même temps. Dans le prochain module, nous allons explorer une nouvelle
dimension de la communication, plus flexible et plus scalable : la communication asynchrone par événements.