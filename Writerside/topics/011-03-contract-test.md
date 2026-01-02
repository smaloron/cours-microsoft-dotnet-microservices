# Tests Contractuels (Pact, Consumer-Driven Contracts)

Nous avons des tests unitaires qui valident nos classes en isolation. Nous avons des tests d'intégration qui valident
chaque service de manière autonome. C'est excellent. Mais que se passe-t-il à la frontière entre nos services ?

Le `OrderService` (le **Consommateur**) dépend de l'API du `CatalogService` (le **Producteur**).

* **Le problème :** L'équipe du `CatalogService` décide de faire une modification. Ils renomment le champ `Stock` en
  `StockLevel` dans le DTO retourné par leur API. Leurs propres tests d'intégration continuent de passer. Ils déploient
  leur nouvelle version.
* **La conséquence :** Catastrophe ! L'`OrderService`, qui s'attendait à recevoir un champ `Stock`, ne parvient plus à
  désérialiser la réponse. La création de commandes est cassée en production.

Comment aurions-nous pu détecter ce problème **avant** le déploiement ?

* **L'approche naïve : les tests End-to-End.** On pourrait déployer les deux services dans un environnement de test
  partagé et lancer des tests qui simulent un flux complet.
    * **Inconvénients :** Ces tests sont **lents** (dépendent du réseau), **fragiles** (peuvent échouer si
      l'environnement est instable), **complexes à maintenir** et créent une **dépendance au déploiement** (on ne peut
      pas tester le consommateur sans une version déployée du producteur).

* **L'approche moderne : les Tests de Contrat.** On se concentre sur l'essentiel : est-ce que les deux services
  respectent le **contrat d'API** qui les lie ?

### Consumer-Driven Contracts (CDC) : Le Consommateur dicte ses besoins

Le principe des "contrats dirigés par le consommateur" (CDC) est une approche puissante pour les tests contractuels.

**L'analogie de la commande de prise électrique**

Imaginez que vous êtes un fabricant de lampes (**Consommateur**) et que vous avez besoin de vous approvisionner en
prises électriques auprès d'un fournisseur (**Producteur**).

1. **Le Consommateur définit ses attentes :** Vous, le fabricant de lampes, écrivez un cahier des charges très précis (
   le **Contrat**) : "J'ai besoin d'une prise avec deux broches rondes, espacées de 19mm, supportant 230V. Je me fiche
   de la couleur ou du matériau, tant que ces spécifications sont respectées."
2. **Le Consommateur teste ses attentes :** Vous créez une **maquette** (un **mock**) de la prise qui correspond
   exactement à ce contrat, et vous testez que vos lampes s'y branchent correctement.
3. **Le Contrat est partagé :** Vous envoyez ce cahier des charges (le contrat) au fournisseur de prises.
4. **Le Producteur vérifie qu'il respecte le contrat :** Le fournisseur, de son côté, prend votre cahier des charges et
   le compare à sa prise réelle. Il vérifie que sa prise a bien deux broches rondes, espacées de 19mm et supportant
   230V.
5. **Le résultat :** Tant que les tests des deux côtés passent, vous êtes assurés que la prise s'adaptera à la lampe, *
   *sans jamais avoir eu besoin de vous envoyer une vraie prise ou une vraie lampe**. Vous pouvez évoluer
   indépendamment. Si le fournisseur décide de passer à des broches carrées, ses tests contre votre contrat échoueront,
   et il saura qu'il va casser votre intégration **avant** de vous livrer.

### Pact : L'outil de choix pour les CDC

**Pact** est un framework open-source qui implémente cette philosophie. Il permet de générer un fichier de contrat (un
simple JSON) qui formalise les attentes du consommateur.

**Le flux de travail avec Pact :**

**Côté Consommateur (`OrderService`)**

1. Dans un test, le consommateur définit les interactions qu'il attend du producteur. "Quand je fais un
   `GET /api/products/1`, je m'attends à recevoir une réponse `200 OK` avec un corps JSON qui a un `id` (nombre) et un
   `stock` (nombre)."
2. Pact lance un **serveur mock** qui est configuré pour répondre exactement comme défini dans le test.
3. Le test du consommateur exécute son `CatalogServiceClient` contre ce serveur mock. Le test vérifie que le client peut
   bien parser la réponse du mock.
4. Si le test passe, Pact génère un **fichier de contrat (`pact.json`)**. Ce fichier est la "vérité" du point de vue du
   consommateur.

**Partage du Contrat**

* Ce fichier `pact.json` est ensuite partagé avec le producteur. La meilleure façon de le faire est d'utiliser un **Pact
  Broker**, un service centralisé qui stocke et versionne les contrats.

**Côté Producteur (`CatalogService`)**

1. Dans un test d'intégration spécial, le producteur récupère le contrat depuis le Pact Broker.
2. Pact va alors faire quelque chose d'intelligent : il va "rejouer" les requêtes définies dans le contrat contre une *
   *instance réelle** du `CatalogService` (lancée avec `WebApplicationFactory`).
3. Il compare la **réponse réelle** du service à la réponse attendue dans le contrat.
4. Si la réponse réelle correspond à ce que le contrat attend (les bons champs, les bons types), le test de vérification
   passe. Sinon, il échoue, signalant une rupture de contrat.

```plantuml
@startuml
skinparam monochrome true
title "Flux de Test de Contrat avec Pact"

box "Côté Consommateur (OrderService)"
    participant "Test du Consommateur" as CT
    participant "Client API" as C_API
    participant "Mock Server (Pact)" as MS
end box

box "Partage"
    database "Pact Broker" as PB
end box

box "Côté Producteur (CatalogService)"
    participant "Test de Vérification" as PVT
    participant "API Réelle" as P_API
end box

CT -> C_API : Fait un appel
C_API -> MS : Requête HTTP
MS --> C_API : Réponse mockée
C_API --> CT : OK
CT -> PB : **1. Publie le contrat**

... Pipeline CI/CD du Producteur ...

PVT -> PB : **2. Récupère le contrat**
PVT -> P_API : **3. Rejoue la requête du contrat**
P_API --> PVT : Réponse réelle
PVT -> PVT : **4. Compare la réponse\nréelle au contrat**
PVT -> PB : **5. Publie le résultat\nde la vérification**
@enduml
```

### Un aperçu du code (conceptuel)

L'implémentation de Pact en .NET (`PactNet`) est un peu verbeuse, mais voici l'idée.

**Test du Consommateur (`OrderService.Tests`)**

```c#
// Utilise PactNet
var pact = Pact.V3("OrderService", "CatalogService", config);

_pactBuilder
    .UponReceiving("a request for a product")
        .WithRequest(HttpMethod.Get, "/api/products/1")
    .WillRespond()
        .WithStatus(HttpStatusCode.OK)
        .WithJsonBody(new
        {
            id = Match.Integer(1),
            name = Match.Type("Example Product"),
            stock = Match.Integer(10) // <-- L'attente cruciale !
        });

await _pactBuilder.VerifyAsync(async ctx =>
{
    // On exécute notre vrai client contre le serveur mock de Pact
    var client = new CatalogServiceClient(new HttpClient { BaseAddress = ctx.MockServerUri });
    var product = await client.GetProductByIdAsync(1);
    Assert.NotNull(product);
}); // Si ça passe, un fichier de contrat est généré.
```

**Test de Vérification du Producteur (`CatalogService.Tests`)**

```c#
// Ce test est plus complexe à configurer.
// En substance, il fait :
var verifier = new PactVerifier();

// 1. Lance le CatalogService en mémoire avec WebApplicationFactory
var factory = new CustomWebApplicationFactory();
var client = factory.CreateClient();

// 2. Dit au vérificateur où trouver le contrat (ex: Pact Broker)
// et où trouver l'API à tester
verifier
    .ServiceProvider("CatalogService", client)
    .HonoursPactWith("OrderService")
    .PactUri("url_vers_le_pact_broker/pact.json")
    .Verify(); // <-- Exécute la vérification
```

### Exercice 23 (nouvelle numérotation)

L'équipe du `CatalogService` veut ajouter un champ `lastUpdated` (une date) à la réponse de son API
`GET /api/products/{id}`. L'`OrderService` n'a pas besoin de ce champ et ne l'utilise pas.

**Votre tâche :**

1. Si cette modification est déployée, est-ce que le test de contrat (tel que défini ci-dessus) côté **Producteur** va
   échouer ? Pourquoi ?
2. Est-ce que l'application en production sera cassée ? Pourquoi ?
3. C'est ce qu'on appelle un **"changement non-cassant" (non-breaking change)**. Comment Pact gère-t-il ce genre de
   situation ?

#### Correction exercice 23 {collapsible="true"}

1. **Non, le test de contrat côté Producteur ne va pas échouer.**
    * **Pourquoi ?** Le contrat, défini par le consommateur, stipule seulement que la réponse **doit contenir** les
      champs `id`, `name`, et `stock`. Il ne dit rien sur les autres champs. Pact vérifie que la réponse réelle est un *
      *sur-ensemble** de la réponse attendue dans le contrat. Tant que les champs attendus sont présents et ont le bon
      type, l'ajout de nouveaux champs ne casse pas le contrat.

2. **Non, l'application en production ne sera pas cassée.**
    * **Pourquoi ?** La plupart des désérialiseurs JSON (y compris celui de .NET) ignorent par défaut les champs
      inconnus. L'`OrderService` recevra le nouveau champ `lastUpdated`, ne saura pas quoi en faire, et l'ignorera
      simplement. Le reste de la désérialisation des champs qu'il connaît (`id`, `name`, `stock`) fonctionnera
      parfaitement.

3. **La gestion par Pact :** C'est l'un des grands avantages des tests de contrat. Ils permettent et valident les *
   *évolutions additives** (non-cassantes) d'une API. Le producteur est libre d'ajouter de nouvelles fonctionnalités (de
   nouveaux champs) tant qu'il continue de respecter les attentes minimales de ses consommateurs existants. Cela permet
   une évolution indépendante et sûre des services.

### Conclusion de ce chapitre et du module

Tester les intégrations entre microservices est un défi majeur. Les tests de contrat, et en particulier l'approche "
Consumer-Driven Contracts" mise en œuvre par Pact, offrent une solution élégante qui évite les écueils des tests
end-to-end traditionnels. Ils créent un feedback rapide et fiable dans vos pipelines de CI/CD, garantissant que les
services peuvent évoluer de manière indépendante sans se casser mutuellement.

Vous avez maintenant une vision complète de la pyramide des tests pour les microservices :

* **Tests unitaires** pour la logique interne.
* **Tests d'intégration** pour la validation de chaque service.
* **Tests de contrat** pour la compatibilité entre les services.

Avec cette stratégie, vous êtes armé pour construire des systèmes distribués de haute qualité, maintenables et
évolutifs. Le TP suivant vous permettra de mettre en pratique les tests d'intégration pour notre `CatalogService`.