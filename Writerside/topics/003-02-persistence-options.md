# Choix de la Technologie de Persistance

Nous avons décidé que chaque service aurait sa propre base de données. C'est parfait. Mais quel type de base de
données ? Et comment notre code .NET va-t-il interagir avec elle ? Le choix de la technologie de persistance est une
décision d'architecture importante qui aura un impact sur la performance, la productivité des développeurs et la
complexité du service.

### L'analogie de la cuisine

Imaginez que vous êtes un chef et que vous devez préparer un plat. Pour interagir avec vos ingrédients, vous avez
plusieurs options :

1. **Le Robot de Cuisine Multifonction (Entity Framework Core) :** C'est un appareil incroyablement puissant et
   polyvalent. Vous lui donnez des instructions de haut niveau ("hacher les carottes", "mélanger la pâte") et il
   s'occupe de tous les détails (vitesse des lames, temps de mixage). C'est extrêmement rapide pour les tâches courantes
   et vous fait gagner un temps fou. Cependant, pour une tâche très spécifique, comme sculpter une fleur dans une
   carotte, il n'est pas adapté et peut être moins performant qu'un expert avec un couteau.

2. **Le Couteau de Chef de Précision (Dapper) :** C'est un outil simple, léger et ultra-efficace pour une tâche :
   couper. Il ne fait rien d'autre, mais il le fait à la perfection. Il vous donne un contrôle total sur la coupe, mais
   vous devez savoir exactement comment l'utiliser. C'est plus de travail manuel, mais pour les tâches qui exigent de la
   performance et de la précision, c'est l'outil de l'expert.

Entity Framework Core est notre robot de cuisine, et Dapper est notre couteau de chef.

### Option 1 : Entity Framework Core (EF Core) - Le mastodonte productif

EF Core est un **ORM (Object-Relational Mapper)** complet. Son rôle est de "mapper" (faire correspondre) vos objets C# à
des tables dans une base de données relationnelle. Vous interagissez avec vos objets en C#, et EF Core se charge de
générer et d'exécuter les requêtes SQL pour vous.

**Comment ça marche ?**

```c#
// Vous écrivez du code C# avec LINQ...
var expensiveProducts = await _context.Products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .ToListAsync();

// ... et EF Core génère (approximativement) ce SQL pour vous !
/*
SELECT "Id", "Name", "Description", "Price", "Stock"
FROM "Products"
WHERE "Price" > 100
ORDER BY "Name"
*/
```

<tabs>
<tab title="Avantages d'EF Core">
✅ **Productivité immense :** Vous écrivez beaucoup moins de code "boilerplate" (code répétitif) pour les opérations CRUD (Create, Read, Update, Delete). C'est un gain de temps énorme.
✅ **Fortement typé :** Vous travaillez avec des objets C#, ce qui réduit les erreurs liées à des noms de colonnes incorrects ou des types de données incompatibles. Le compilateur est votre ami.
✅ **Gestion des migrations :** EF Core peut gérer l'évolution de votre schéma de base de données (nous verrons cela en détail au prochain chapitre).
✅ **Indépendance de la base de données :** Il est relativement facile de passer d'une base de données (ex: SQLite pour le développement) à une autre (ex: SQL Server pour la production) en changeant simplement un "provider".
</tab>
<tab title="Inconvénients d'EF Core">
❌ **Courbe d'apprentissage :** C'est un outil puissant avec de nombreux concepts à maîtriser (DbContext, Change Tracking, etc.).
❌ **Peut être moins performant :** Pour des requêtes très complexes ou des scénarios de lecture de masse, le SQL généré par EF Core n'est pas toujours aussi optimisé que celui qu'un expert écrirait à la main.
❌ **"Magie" cachée :** Parfois, il peut être difficile de comprendre pourquoi EF Core génère une requête lente ou se comporte d'une certaine manière. Il y a une couche d'abstraction entre vous et la base de données.
</tab>
</tabs>

**Idéal pour :** La plupart des microservices qui effectuent des opérations CRUD standard et où la productivité de
développement est une priorité.

### Option 2 : Dapper - Le micro-ORM performant

Dapper n'est pas un ORM complet. C'est un "micro-ORM" ou plus précisément, un "object mapper". Sa seule et unique tâche
est d'exécuter vos requêtes SQL et de mapper les résultats à vos objets C# de manière extrêmement rapide.

**Comment ça marche ?**

```c#
// Vous écrivez la requête SQL vous-même...
var sql = "SELECT * FROM Products WHERE Price > @MaxPrice ORDER BY Name";

// ... et Dapper s'occupe du mapping vers vos objets C#.
var expensiveProducts = await _connection.QueryAsync<Product>(sql, 
    new { MaxPrice = 100 });
```

<tabs>
<tab title="Avantages de Dapper">
✅ **Performance brute :** Dapper est l'un des "mappers" les plus rapides de l'écosystème .NET. Il est très proche des performances d'une lecture manuelle avec ADO.NET.
✅ **Contrôle total :** Vous écrivez le SQL, donc vous avez un contrôle total sur l'optimisation des requêtes, l'utilisation des index, etc.
✅ **Simplicité :** Il n'y a pas de "magie". Dapper est une simple extension de l'objet `IDbConnection`. Il est très facile à apprendre et à utiliser.
</tab>
<tab title="Inconvénients de Dapper">
❌ **Plus de code à écrire :** Vous devez écrire toutes les requêtes SQL à la main (INSERT, UPDATE, SELECT, etc.), ce qui peut être fastidieux pour des opérations CRUD simples.
❌ **Pas de suivi des modifications :** Dapper ne sait pas si un objet a été modifié. C'est à vous de gérer la logique de mise à jour.
❌ **Pas de gestion des migrations :** Dapper ne s'occupe pas de la structure de votre base de données.
❌ **SQL sous forme de chaînes de caractères :** Vos requêtes SQL ne sont pas vérifiées par le compilateur. Une faute de frappe dans un nom de colonne ne sera détectée qu'à l'exécution.
</tab>
</tabs>

**Idéal pour :** Des microservices où la performance de lecture est critique (ex: un service qui alimente un tableau de
bord), ou lorsque vous devez exécuter des requêtes très complexes ou des procédures stockées.

### Le meilleur des deux mondes ?

Rien ne vous oblige à choisir ! Dans un même microservice, il est tout à fait possible et même courant d'utiliser :

* **EF Core** pour les opérations d'**écriture** (Create, Update, Delete), où sa gestion du suivi des modifications et
  sa productivité sont des atouts majeurs.
* **Dapper** pour les opérations de **lecture** complexes ou critiques en performance, où vous pouvez écrire du SQL
  optimisé à la main.

C'est une approche qui combine le meilleur des deux outils.

### Et le NoSQL ?

Jusqu'à présent, nous avons parlé des bases de données relationnelles. Mais le principe de "Polyglot Persistence" nous
permet aussi de choisir des bases de données **NoSQL**.

* **Bases de données Document (MongoDB, Cosmos DB) :** Idéales pour stocker des données semi-structurées ou des objets
  complexes (comme un catalogue de produits avec des attributs variables).
* **Bases de données Clé-Valeur (Redis, DynamoDB) :** Parfaites pour le cache, les données de session, ou les cas
  d'utilisation nécessitant une latence extrêmement faible.
* **Bases de données Colonne (Cassandra) :** Conçues pour des charges d'écriture massives et des analyses sur de grands
  volumes de données.

Le choix dépend entièrement du **cas d'utilisation spécifique** de votre microservice.

### Exercice 10 : Quel outil pour quelle tâche ?

Pour chaque scénario ci-dessous, indiquez si vous choisiriez en priorité EF Core, Dapper, ou une combinaison des deux.
Justifiez votre réponse.

1. Un `UserService` qui gère l'inscription et la mise à jour des profils utilisateurs. Ces opérations ne sont pas
   extrêmement fréquentes mais doivent être fiables.
2. Un `ReportingService` qui doit générer un rapport complexe en agrégeant des données de 10 tables différentes. La
   performance de cette requête est la priorité numéro un.
3. Un `OrderService` qui doit gérer la création de commandes (écriture) mais aussi fournir un endpoint pour afficher
   l'historique de commandes d'un utilisateur, qui doit être très rapide.

#### Correction exercice 10 {collapsible="true"}

1. **`UserService` : EF Core**
    * **Justification :** Il s'agit d'opérations CRUD assez classiques. La productivité est plus importante que la
      performance brute. EF Core simplifiera grandement le code pour créer, lire et mettre à jour les utilisateurs, et
      son système de suivi des modifications sera très utile.

2. **`ReportingService` : Dapper**
    * **Justification :** La priorité est la performance d'une requête complexe. Écrire le SQL à la main avec Dapper
      nous donnera un contrôle total pour optimiser les jointures, utiliser les bons index et nous assurer que la
      requête est la plus rapide possible. EF Core pourrait générer un SQL sous-optimal pour une requête aussi complexe.

3. **`OrderService` : Une combinaison des deux**
    * **Justification :** C'est le scénario hybride parfait.
        * **Pour la création de commandes (écritures) :** Utiliser **EF Core**. Le processus de création d'une commande
          et de ses lignes de commande peut impliquer plusieurs objets. Le suivi des modifications d'EF Core et la
          facilité de l'opération `Add` et `SaveChangesAsync` seront très productifs.
        * **Pour l'historique des commandes (lectures) :** Utiliser **Dapper**. Cette requête de lecture doit être
          rapide. On peut écrire une requête SQL optimisée à la main qui joint les tables nécessaires et ne récupère que
          les colonnes affichées à l'écran, ce qui sera probablement plus performant qu'une requête LINQ d'EF Core.

### Conclusion de ce chapitre

Vous avez maintenant une vue d'ensemble des principaux outils de persistance dans l'écosystème .NET et des critères pour
les choisir. Il n'y a pas de "meilleure" solution universelle ; le choix dépend toujours du contexte et des besoins
spécifiques de votre microservice. La capacité à choisir le bon outil pour la bonne tâche est une compétence clé pour un
architecte logiciel.

Pour la suite de notre formation, nous allons nous concentrer sur **EF Core**, car c'est un excellent point de départ
qui couvre la majorité des cas d'utilisation et offre une gestion intégrée des changements de schéma, ce que nous allons
explorer dès maintenant.