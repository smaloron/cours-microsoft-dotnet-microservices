# Module 2 : Conclusion

Excellent travail ! Vous avez franchi une étape majeure en passant de services "vides" à de véritables APIs
fonctionnelles, robustes et professionnelles. Ce que vous avez appris dans ce module est le pain quotidien du
développeur d'API.

### Ce que vous avez accompli

Reprenons notre analogie de l'aire de restauration. Vous n'avez plus seulement un stand vide, vous avez maintenant :

* Un **comptoir de service fonctionnel** (`API Endpoints`) où les clients peuvent passer des commandes. Vous savez même
  comment l'organiser, que ce soit en mode "food truck" agile (`Minimal APIs`) ou en mode "restaurant structuré" (
  `Controllers`).
* Un **menu clair et détaillé** (`Swagger/OpenAPI`) que n'importe quel client peut lire pour savoir exactement quoi et
  comment commander. Et ce menu se met à jour automatiquement à chaque changement !
* Un **personnel de comptoir bien formé** (`Validation avec FluentValidation`) qui vérifie chaque commande et refuse
  poliment celles qui sont incorrectes, protégeant ainsi la cuisine (votre logique métier) du chaos.
* Un **plan pour l'avenir** (`Versioning`) qui vous permettra d'introduire de nouvelles recettes ou de changer le menu
  sans mettre à la porte vos clients fidèles.

Vous avez construit la "façade" de votre service. Cette façade est primordiale, car c'est la seule chose que le reste du
monde (les autres services, les applications front-end) verra de votre travail. Une façade solide, claire et fiable
inspire confiance et facilite la collaboration.

### Auto-évaluation

Prenez un instant pour consolider vos connaissances. Ces questions vous aideront à vérifier votre compréhension des
concepts clés de ce module.

**Questions à choix multiples**

1. Quel est le principal avantage des Controllers par rapport aux Minimal APIs ?
    * a) Ils sont plus performants.
    * b) Ils offrent une meilleure structure et organisation pour les APIs complexes.
    * c) Ils sont plus faciles à documenter avec Swagger.
    * d) Ils sont la seule façon de créer des endpoints `POST`.

2. À quoi sert la bibliothèque Swashbuckle.AspNetCore ?
    * a) À valider les données des requêtes entrantes.
    * b) À gérer le versioning des APIs.
    * c) À générer automatiquement une spécification OpenAPI et une interface utilisateur interactive (Swagger UI) à
      partir du code de l'API.
    * d) À optimiser les appels à la base de données.

3. Pourquoi est-il préférable d'utiliser FluentValidation plutôt que les Data Annotations pour un projet de
   microservices complexe ?
    * a) Parce que c'est la seule option compatible avec .NET 8.
    * b) Parce que FluentValidation est plus performant.
    * c) Parce que FluentValidation sépare la logique de validation des DTOs, ce qui les rend plus propres, et offre une
      syntaxe plus puissante et testable.
    * d) Parce que les Data Annotations ne fonctionnent pas avec les Minimal APIs.

4. Quelle stratégie de versioning d'API implique de modifier l'URL, par exemple `/api/v1/products` ?
    * a) Versioning par Header.
    * b) Versioning par Query String.
    * c) Versioning par Média Type.
    * d) Versioning par URI (ou URL Path).

5. Qu'est-ce qu'un DTO (Data Transfer Object) ?
    * a) Un objet qui contient de la logique métier complexe.
    * b) Une classe spécifiquement conçue pour se connecter à la base de données.
    * c) Une classe simple dont le but est de transporter des données entre les couches, notamment pour définir le
      contrat d'une API.
    * d) Un objet utilisé exclusivement pour la journalisation (logging).

**Questions ouvertes**

6. Vous devez créer un microservice très simple avec seulement deux endpoints : un `GET /health` qui renvoie "OK" et un
   `POST /event` qui reçoit un événement simple. Quelle approche choisiriez-vous (Minimal APIs ou Controllers) et
   pourquoi ?
7. Votre collègue a ajouté un nouveau champ obligatoire dans le DTO utilisé par un endpoint. Est-ce un "breaking
   change" ? Pourquoi ? Quelle stratégie devriez-vous utiliser pour déployer ce changement en toute sécurité ?
8. Expliquez en une phrase le rôle de chacune de ces lignes de code dans `Program.cs` :
   `builder.Services.AddEndpointsApiExplorer()`, `builder.Services.AddSwaggerGen()` et `app.UseSwaggerUI()`.

### Pour aller plus loin

Vous maîtrisez les bases de la création d'API. Pour approfondir, vous pouvez explorer :

* **HATEOAS (Hypermedia as the Engine of Application State) :** Un principe REST avancé qui consiste à inclure des liens
  vers des actions possibles dans les réponses de l'API, la rendant ainsi auto-découvrable. La bibliothèque
  `Microsoft.AspNetCore.OData` peut aider à implémenter cela.
* **Filtrage, tri et pagination :** Pour les endpoints qui retournent des listes, il est essentiel de permettre aux
  clients de ne récupérer que les données dont ils ont besoin (ex: `GET /products?page=2&pageSize=10&sortBy=price`).
* **GraphQL :** Une alternative à REST où le client peut spécifier exactement les données qu'il souhaite recevoir dans
  une seule requête, évitant ainsi les problèmes de "sur-récupération" (over-fetching) ou de "sous-récupération" (
  under-fetching). La bibliothèque `HotChocolate` est une excellente implémentation pour .NET.

### Suggestions de projets pour pratiquer

* **Niveau Débutant :**
    * **Projet :** Compléter le CRUD de l'API `CatalogService`.
    * **Piste technique :** Ajoutez les endpoints `PUT` (mise à jour) et `DELETE` (suppression) à votre
      `ProductsController`. Créez un DTO `UpdateProductRequest` et son validateur avec FluentValidation. Documentez le
      tout avec Swagger.

* **Niveau Intermédiaire :**
    * **Projet :** Créer l'API pour le `OrderService`.
    * **Piste technique :** Créez un `OrdersController`. Définissez un modèle `Order` (avec un ID, une date, un
      `CustomerId` et une liste d'`OrderItem`). Créez un DTO `CreateOrderRequest` qui contiendrait juste le `CustomerId`
      et une liste d'articles (ID du produit et quantité). Mettez en place la documentation Swagger et la validation
      FluentValidation pour ce DTO.

* **Niveau Avancé :**
    * **Projet :** Implémenter la pagination sur l'endpoint `GET /products`.
    * **Piste technique :** Modifiez la méthode `GetProducts` pour qu'elle accepte deux paramètres optionnels `page` et
      `pageSize`. Utilisez `Skip()` et `Take()` de LINQ sur votre liste en mémoire pour ne retourner que la bonne "
      tranche" de données. Retournez également des informations sur le nombre total de pages dans l'en-tête de la
      réponse ou dans le corps.

Le prochain module est très attendu : nous allons enfin brancher nos services à une véritable base de données. Fini les
listes en mémoire qui se vident à chaque redémarrage ! Nous allons rendre nos données persistantes.