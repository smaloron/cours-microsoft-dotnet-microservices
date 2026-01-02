# Module 3 : Persistance et Gestion des Données

Bravo pour avoir construit des APIs robustes et bien documentées dans le module précédent ! Nos services peuvent
maintenant communiquer avec le monde extérieur. Cependant, il y a un problème majeur : à chaque fois que nous
redémarrons notre `CatalogService`, tous les produits que nous avons créés disparaissent. Nos données sont éphémères,
stockées dans une simple liste en mémoire. Il est temps de donner une mémoire permanente à nos services.

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Expliquer et appliquer** le principe fondamental "une base de données par service" et ses implications.
* **Choisir** la technologie de persistance adaptée à vos besoins, en comparant les approches d'Entity Framework Core et
  de Dapper.
* **Gérer** l'évolution du schéma de votre base de données de manière contrôlée en utilisant les migrations EF Core.
* **Comprendre** le concept de cohérence éventuelle, une notion clé pour la gestion des données dans un système
  distribué.

### Pourquoi ce module est-il important pour vous ?

Nos stands dans l'aire de restauration sont prêts à prendre des commandes, mais où stockent-ils leurs ingrédients ?
Actuellement, c'est comme s'ils avaient un petit frigo de comptoir qui se vide tous les soirs. Pour fonctionner
réellement, ils ont besoin d'un véritable entrepôt.

**L'analogie du garde-manger individuel**

Imaginez que le propriétaire de l'aire de restauration propose deux solutions pour le stockage :

1. **Un immense garde-manger partagé** au centre du complexe, où tous les stands stockent leurs ingrédients pêle-mêle.
2. **Un garde-manger privé et verrouillé** pour chaque stand.

La première solution semble simple au début, mais c'est une recette pour le désastre. Le chef du stand à sushis pourrait
accidentellement prendre la mozzarella du stand à pizzas. Si le système de réfrigération tombe en panne, tous les stands
sont paralysés. C'est l'anti-pattern de la **base de données partagée** que nous avons déjà évoqué.

La deuxième solution, c'est le principe **"Database per Service"**. Chaque stand est responsable de son propre stock.

* **Autonomie :** Le chef pizzaiolo gère son inventaire de farine et de tomates comme il l'entend, sans demander la
  permission à personne. Il peut réorganiser ses étagères (modifier son schéma de base de données) sans impacter les
  autres.
* **Spécialisation :** Le stand à glaces a besoin d'un congélateur performant (une base de données NoSQL optimisée pour
  la lecture rapide, par exemple), tandis que le stand à burgers a besoin d'un système de gestion de stock précis (une
  base de données relationnelle transactionnelle). Chaque service peut choisir l'outil de stockage le mieux adapté à ses
  besoins.
* **Résilience :** Si le stand à sushis a un problème d'approvisionnement en poisson, cela n'empêche pas le stand à
  pizzas de fonctionner.

Mais cette autonomie soulève une nouvelle question fascinante : si un client commande un menu "pizza + boisson", comment
s'assurer qu'une pizza est bien déduite du stock du stand à pizzas ET qu'une boisson est déduite du stock du stand à
boissons, de manière fiable ? C'est ici que nous effleurerons le concept de **cohérence éventuelle**.

Dans ce module, vous apprendrez à construire et à gérer ces "garde-manger" individuels, à choisir les bonnes étagères (
technologies de persistance) et à comprendre les nouvelles règles de coordination que ce modèle impose.

```plantuml
@startuml
skinparam monochrome true
skinparam packageStyle rectangle
title "Principe : Une Base de Données par Service"

package "CatalogService" {
  [API Catalogue]
  database "Catalogue DB (ex: SQL Server)" as CatalogDB
  [API Catalogue] --> CatalogDB
}

package "OrderService" {
  [API Commandes]
  database "Commandes DB (ex: PostgreSQL)" as OrderDB
  [API Commandes] --> OrderDB
}

package "PaymentService" {
  [API Paiements]
  database "Paiements DB (ex: MongoDB)" as PaymentDB
  [API Paiements] --> PaymentDB
}

note right of PaymentService
  Chaque service est maître de ses données.
  Les technologies peuvent être différentes.
  La communication se fait uniquement par API,
  jamais par accès direct à la base de données d'un autre service.
end note

@enduml
```

Préparez-vous à donner une mémoire solide et fiable à vos services 