# Module bonus 10 : Patterns Avancés et Sujets Complémentaires

Félicitations ! Vous avez parcouru un chemin immense et construit une application microservices robuste, de la
conception au déploiement local, en passant par la sécurité et les tests. Vous maîtrisez maintenant l'essentiel de ce
qu'il faut pour être un développeur efficace dans un écosystème de microservices.

Ce dernier module est différent. Il n'y a pas de TP. Son objectif est de vous donner un aperçu des patterns et des défis
que vous rencontrerez lorsque vous passerez à des systèmes encore plus grands et plus complexes. Considérez-le comme une
carte vers les prochaines étapes de votre apprentissage, une introduction aux conversations que vous aurez avec des
architectes logiciels seniors.

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Décrire** le pattern CQRS et identifier les cas où il est pertinent.
* **Comprendre** le rôle du pattern Anti-Corruption Layer (ACL) pour l'intégration avec des systèmes externes.
* **Identifier** les défis de la gestion de la configuration et des secrets dans un environnement distribué et connaître
  les solutions courantes.
* **Reconnaître** l'importance des tests de performance et de la sécurité approfondie.

### Pourquoi ce module est-il important pour vous ?

Imaginez que votre aire de restauration connaît un succès phénoménal. Elle devient une chaîne internationale. Les défis
changent de nature.

* Le petit menu affiché sur une ardoise ne suffit plus. Vous avez besoin d'un **système de caisse ultra-performant pour
  prendre les commandes** (les **Écritures**) et d'un **immense panneau d'affichage numérique pour afficher le menu** (
  les **Lectures**). Vous réalisez que ces deux besoins sont très différents et qu'il serait plus efficace de les
  séparer. C'est le pattern **CQRS**.
* Vous décidez de vous associer à un vieux fournisseur de boissons qui utilise encore un Minitel pour passer les
  commandes. Au lieu de forcer tout votre personnel à apprendre à utiliser le Minitel, vous embauchez un **traducteur**
  qui prend vos commandes modernes et les convertit pour le vieux système. Ce traducteur est votre **Anti-Corruption
  Layer (ACL)**.
* Chaque restaurant de votre chaîne a des prix et des promotions différentes. Mettre à jour les menus manuellement dans
  chaque restaurant est un cauchemar. Vous avez besoin d'un **siège social qui centralise toutes les informations sur
  les prix** et les diffuse à tous les restaurants. C'est la **gestion de la configuration distribuée**.

Ce module vous prépare à ces défis d'échelle. Il vous donne les noms et les concepts des solutions que les architectes
utilisent pour résoudre ces problèmes complexes, afin que vous puissiez participer activement à ces discussions et
continuer à approfondir vos connaissances.

---

## 1. CQRS (Command Query Responsibility Segregation)

**Le problème :** Dans la plupart des applications, les modèles de données que nous utilisons pour **écrire** des
informations (par exemple, un formulaire de création de produit complexe avec de nombreuses règles de validation) sont
différents des modèles dont nous avons besoin pour **lire** des informations (par exemple, une simple liste de noms de
produits pour un affichage rapide). Utiliser le même modèle pour les deux peut devenir un compromis boiteux, complexe à
maintenir et peu performant.

**La solution (CQRS) :** "Command Query Responsibility Segregation" signifie littéralement "Ségrégation de la
Responsabilité de Commande et de Requête". Le principe est simple :

* On sépare complètement le modèle d'**écriture** (les **Commandes**) du modèle de **lecture** (les **Queries**).
* Une **Commande** est un objet qui exprime l'intention de **changer l'état** du système (ex: `CreateProductCommand`,
  `ChangeProductPriceCommand`). Elle ne retourne aucune donnée.
* Une **Requête** est un objet qui demande des données mais ne modifie **jamais** l'état du système.

**À un niveau plus avancé**, on peut même avoir deux bases de données distinctes :

* Une base de données d'**écriture** optimisée pour les transactions (souvent relationnelle, normalisée).
* Une base de données de **lecture** optimisée pour les requêtes rapides (souvent dénormalisée, NoSQL, ou avec des index
  spécifiques). Les données sont synchronisées de la base d'écriture vers la base de lecture (souvent via des
  événements).

```plantuml
@startuml
skinparam monochrome true

actor User
participant "API"
participant "Command Stack\n(Écriture)" as C_Stack
database "Write DB" as W_DB
participant "Event Bus" as Bus
participant "Query Stack\n(Lecture)" as Q_Stack
database "Read DB" as R_DB

User -> API : 1. Envoie une Commande\n(ex: CreateProduct)
API -> C_Stack : Traite la commande
C_Stack -> W_DB : Modifie l'état
W_DB -> Bus : Publie un événement\n(ex: ProductCreated)

Bus -> Q_Stack : Met à jour le modèle de lecture
Q_Stack -> R_DB : Met à jour la base dénormalisée

... plus tard ...

User -> API : 2. Envoie une Requête\n(ex: GetProductList)
API -> Q_Stack : Exécute la requête
Q_Stack -> R_DB : Lit les données optimisées
R_DB --> Q_Stack
Q_Stack --> API
API --> User
@enduml
```

**Quand l'utiliser ?** Dans des domaines métier complexes où les logiques de lecture et d'écriture sont très
différentes, ou lorsque les performances de lecture sont critiques. **Ne l'utilisez pas partout**, c'est un pattern qui
ajoute de la complexité.

---

## 2. Anti-Corruption Layer (ACL)

**Le problème :** Votre système de microservices moderne et bien conçu doit s'intégrer avec un système externe, souvent
un vieux système "legacy" ou un service partenaire dont vous ne contrôlez pas le modèle de données. Le modèle de ce
système externe est peut-être mal conçu ou utilise des concepts différents des vôtres. Si vous laissez ce modèle "
polluer" votre propre domaine, vous perdrez tous les bénéfices de votre conception soignée.

**La solution (ACL) :** On crée une couche de "traduction" entre les deux systèmes. L'**Anti-Corruption Layer** est un
composant (souvent une classe ou un petit service) dont le seul rôle est de :

1. Recevoir les données dans le format du système externe.
2. Les traduire dans le format et les concepts de votre propre modèle de domaine.
3. Et vice-versa pour les communications sortantes.

L'ACL agit comme un **adaptateur** ou un **traducteur**, protégeant la pureté de votre domaine.

---

## 3. Gestion de la Configuration Distribuée

**Le problème :** Dans notre projet, nous avons mis la configuration dans chaque `appsettings.json`. En production, vous
aurez des dizaines d'instances de chaque service. Si vous devez changer une chaîne de connexion ou une URL, allez-vous
vous connecter à chaque machine pour modifier le fichier ? C'est ingérable.

**La solution :** On utilise un **service de configuration centralisé**.

* Toutes vos configurations sont stockées en un seul endroit (ex: **Azure App Configuration**, **HashiCorp Consul**, *
  *AWS Parameter Store**).
* Au démarrage, vos microservices se connectent à ce service central pour récupérer leur configuration.
* Avantage supplémentaire : la plupart de ces outils permettent de mettre à jour la configuration **à chaud**, sans
  avoir à redémarrer les services.

---

## 4. Gestion des Secrets

**Le problème :** C'est un sous-ensemble du problème précédent, mais pour les données sensibles (clés d'API, chaînes de
connexion, certificats...). Les mettre dans `appsettings.json`, même dans un service de configuration centralisé, n'est
pas sécurisé car elles sont souvent stockées en clair.

**La solution :** On utilise un "coffre-fort" de secrets, un **Secret Manager**.

* Des outils comme **Azure Key Vault**, **HashiCorp Vault**, ou **AWS Secrets Manager** sont conçus pour stocker des
  secrets de manière hautement sécurisée (chiffrement, politiques d'accès fines, rotation des clés...).
* Vos applications s'authentifient auprès du coffre-fort (souvent via une identité managée dans le cloud) pour récupérer
  les secrets dont elles ont besoin au démarrage. **Les secrets ne sont jamais stockés dans le code ou dans des fichiers
  de configuration.**

---

## 5. Tests de Performance/Charge

**Le problème :** Nos tests unitaires et d'intégration valident que notre application est **correcte**
fonctionnellement. Mais est-elle **rapide** et **scalable** ? Comment se comportera-t-elle avec 1000 utilisateurs
simultanés ? Est-ce que le `CatalogService` va s'effondrer sous la charge ?

**La solution :** Les **tests de performance** (ou tests de charge).

* On utilise des outils spécialisés (comme **k6**, **JMeter**, **Gatling**, **Locust**) pour simuler un grand nombre
  d'utilisateurs virtuels qui bombardent nos APIs.
* Pendant le test, on surveille nos métriques (Prometheus), nos traces (Jaeger) et l'utilisation des ressources (CPU,
  mémoire) pour :
    * Identifier les goulots d'étranglement.
    * Déterminer la capacité maximale de notre système.
    * Valider que nos politiques de résilience (comme le Circuit Breaker) se déclenchent correctement sous pression.

---
