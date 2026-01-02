# Sécurité Approfondie (au-delà de JWT)

Nous avons mis en place une sécurité solide à la périphérie de notre système avec une API Gateway qui valide les jetons
JWT. C'est un excellent point de départ, le strict minimum pour une application moderne. Cependant, la sécurité n'est
pas une forteresse avec un seul grand mur d'enceinte. C'est un château avec de multiples lignes de défense : des douves,
des remparts, des gardes sur les tours, des portes verrouillées à l'intérieur du donjon... C'est ce qu'on appelle la **"
défense en profondeur"**.

Ce chapitre explore quelques-unes de ces lignes de défense intérieures, des sujets essentiels pour faire passer votre
application de "sécurisée" à "fortifiée".

### L'analogie de la sécurité aéroportuaire

Pensez à la sécurité dans un aéroport.

* **Le contrôle des passeports à la frontière (`API Gateway` + `JWT`) :** C'est la première grande vérification. On
  s'assure que vous êtes bien qui vous prétendez être et que vous avez le droit d'entrer dans le pays. C'est ce que nous
  avons fait jusqu'à présent.

Mais la sécurité d'un aéroport ne s'arrête pas là :

* **La liste des menaces connues (`OWASP Top 10`) :** Les services de sécurité ont une liste des techniques d'attaque
  les plus courantes et entraînent leur personnel à les détecter.
* **Les badges du personnel (`Authentification inter-service`) :** Un pilote qui se déplace dans une zone sécurisée doit
  présenter un badge spécifique. Le personnel au sol ne fait pas aveuglément confiance à quiconque porte un uniforme ;
  il vérifie le badge.
* **Les couloirs sécurisés (`HTTPS partout`) :** Les déplacements du personnel et des bagages se font dans des tunnels
  et des couloirs sécurisés, à l'abri des regards du public. On ne transporte pas l'argent de la zone duty-free à
  travers le hall principal.
* **Le contrôle du fret (`Gestion des dépendances`) :** On ne se contente pas de contrôler les passagers. On scanne
  aussi toutes les marchandises et les valises qui entrent dans l'aéroport, car une menace pourrait être cachée à
  l'intérieur d'un colis importé.

Explorons comment ces concepts s'appliquent à nos microservices.

---

### 1. OWASP Top 10 pour les APIs

L'**OWASP (Open Web Application Security Project)** est une fondation à but non lucratif qui travaille à améliorer la
sécurité des logiciels. Elle publie régulièrement des listes des risques de sécurité les plus critiques. La liste *
*OWASP API Security Top 10** est une lecture obligatoire pour tout développeur d'API. Elle met en évidence des
vulnérabilités qui vont au-delà de la simple authentification. En voici quelques-unes :

* **API1:2023 - Broken Object Level Authorization (BOLA) :** C'est la faille la plus courante. Un utilisateur peut-il
  accéder aux données d'un autre utilisateur en changeant simplement un ID dans l'URL ?
    * *Exemple :* L'API `GET /orders/{orderId}` vérifie que l'utilisateur est authentifié, mais pas qu'il est bien le *
      *propriétaire** de la commande `{orderId}`. Un attaquant peut alors boucler sur tous les IDs pour voler les
      données de toutes les commandes.
    * *Solution :* Toujours vérifier la propriété de la ressource dans votre logique d'autorisation.
* **API2:2023 - Broken Authentication :** Faiblesses dans le processus d'authentification lui-même (mots de passe
  faibles, pas de rate limiting sur le login, jetons qui n'expirent jamais...).
* **API5:2023 - Broken Function Level Authorization :** Un utilisateur standard peut-il appeler un endpoint réservé aux
  administrateurs (ex: `POST /products/{id}/delete`) ?
    * *Solution :* Utiliser l'autorisation basée sur les rôles ou les claims, comme nous l'avons vu.

---

### 2. Authentification Inter-Service (M2M)

Dans notre architecture, l'API Gateway valide le jeton de l'utilisateur final. Mais que se passe-t-il si un service
malveillant parvient à s'introduire dans notre réseau interne ? Il pourrait appeler directement le `OrderService` en
contournant la Gateway. Comment le `OrderService` peut-il s'assurer que l'appel qu'il reçoit provient bien d'un autre
service de confiance (comme un `ReportingService`) et non d'un imposteur ?

Il faut mettre en place une **authentification de machine à machine (M2M)**.

* **OAuth2 Client Credentials Flow :** C'est la solution la plus robuste. Chaque service qui a besoin d'appeler un autre
  service est déclaré comme un "client" dans le serveur d'identité. Il utilise son propre `ClientId` et `ClientSecret`
  pour obtenir un Access Token, qui ne contient pas d'informations sur un utilisateur final, mais sur le service
  lui-même (ex: un claim `sub: "ReportingService"`). Le service appelé valide ce jeton.
* **Mutual TLS (mTLS) :** Une approche de plus bas niveau où non seulement le client vérifie le certificat du serveur (
  le "S" de HTTPS), mais le serveur vérifie aussi un certificat présenté par le client. C'est une authentification
  mutuelle au niveau de la couche de transport. C'est très sécurisé mais plus complexe à mettre en place sans un "
  Service Mesh".

---

### 3. HTTPS Partout : Le principe du "Zero Trust Network"

Une erreur courante est de penser : "La communication entre mes microservices se fait à l'intérieur de mon réseau privé,
je n'ai pas besoin de la chiffrer". C'est une hypothèse dangereuse. Si un attaquant parvient à pénétrer votre réseau, il
pourra "écouter" (`sniff`) tout le trafic en clair entre vos services, capturant des données potentiellement sensibles.

Le principe moderne est le **"Zero Trust Network"** : **ne jamais faire confiance à votre réseau, même interne**.

* **Solution :** Toutes les communications, sans exception, doivent se faire via **HTTPS** (ou gRPC avec TLS).
* **Implémentation :** Configurez Kestrel dans vos services pour qu'il écoute sur un port HTTPS, et assurez-vous que
  tous les `HttpClient` appellent les autres services en utilisant `https://`. La gestion des certificats TLS dans un
  environnement distribué est un défi, souvent simplifié par les orchestrateurs ou les Service Meshes.

---

### 4. Gestion des Vulnérabilités dans les Dépendances

Votre application n'est pas seulement constituée du code que vous écrivez. Elle est aussi constituée de centaines de
paquets NuGet tiers sur lesquels vous vous appuyez. Votre application est aussi sécurisée que son maillon le plus
faible. Si vous utilisez une vieille version de `Newtonsoft.Json` qui contient une faille de sécurité connue, votre
application est vulnérable.

* **Le problème :** Suivre manuellement les vulnérabilités de toutes vos dépendances est impossible.
* **La solution :** Utiliser des **outils d'analyse de composition logicielle (SCA - Software Composition Analysis)**
  qui scannent vos dépendances et vous alertent des vulnérabilités connues.
    * **GitHub Dependabot :** Intégré à GitHub, il scanne votre dépôt, vous alerte des vulnérabilités et peut même créer
      automatiquement des Pull Requests pour mettre à jour les paquets concernés.
    * **Snyk :** Un outil commercial très populaire avec une offre gratuite, qui s'intègre dans votre IDE et vos
      pipelines de CI/CD.
    * **Commande `dotnet` :** La CLI .NET intègre un outil de base. Exécutez `dotnet list package --vulnerable` à la
      racine de votre projet pour voir si vous utilisez des paquets avec des vulnérabilités connues.

### Exercice : Audit de Sécurité

Vous êtes un consultant en sécurité et vous auditez l'architecture microservices que nous avons construite. Vous faites
les observations suivantes. Pour chacune, identifiez le principe de sécurité approfondie qui est violé et suggérez une
mesure corrective.

1. Un développeur a copié la chaîne de connexion de la base de données de production et l'a collée dans le
   `docker-compose.yml` qui est commitée sur Git.
2. Le `OrderService` communique avec le `CatalogService` en appelant `http://catalog-service:8080`.
3. Un utilisateur peut voir les détails de n'importe quelle commande en changeant l'ID dans l'URL `GET /orders/{id}`,
   même si la commande ne lui appartient pas.

#### Correction exercice {collapsible="true"}

1. **Violation :** Gestion des Secrets.
    * **Problème :** Un secret critique (la chaîne de connexion) est exposé dans le code source.
    * **Mesure corrective :** Le secret doit être retiré du fichier et stocké dans un coffre-fort de secrets (comme
      Azure Key Vault). L'application en production doit être configurée pour s'authentifier auprès du Vault via une
      identité managée pour récupérer le secret au démarrage.

2. **Violation :** HTTPS Partout / Zero Trust Network.
    * **Problème :** La communication interne entre les services se fait en clair (HTTP), la rendant vulnérable à
      l'écoute sur le réseau.
    * **Mesure corrective :** Configurer les deux services pour communiquer en HTTPS. Le `CatalogService` doit exposer
      un port HTTPS (ex: 8081) et le `HttpClient` du `OrderService` doit être configuré pour appeler
      `https://catalog-service:8081`.

3. **Violation :** OWASP API1:2023 - Broken Object Level Authorization (BOLA).
    * **Problème :** Le système vérifie l'authentification (l'utilisateur est connecté) mais pas l'autorisation au
      niveau de l'objet (l'utilisateur est-il le propriétaire de cet objet spécifique ?).
    * **Mesure corrective :** Dans le handler de la requête `GET /orders/{id}`, après avoir récupéré la commande de la
      base de données, il faut ajouter une vérification :
      `if (order.CustomerId != currentUser.Id) { return Forbid(); }`.

### Conclusion de ce chapitre

La sécurité est un processus continu, pas un état final. En allant au-delà des bases de l'authentification JWT à la
périphérie, vous adoptez une posture de "défense en profondeur" qui rend votre système beaucoup plus résilient face à
une variété d'attaques. Penser à l'OWASP Top 10, sécuriser la communication M2M, chiffrer tout le trafic et scanner vos
dépendances sont des pratiques qui devraient faire partie de la routine de toute équipe de développement sérieuse.