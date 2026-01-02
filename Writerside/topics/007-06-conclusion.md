# Module 7 : Conclusion

Un immense bravo pour avoir terminé ce module sur la sécurité ! C'est souvent considéré comme l'un des aspects les plus
complexes, mais vous l'avez abordé de manière structurée et méthodique. Vos services ne sont plus des portes ouvertes ;
ils sont maintenant gardés par un système de contrôle d'accès robuste, moderne et standardisé.

### Ce que vous avez accompli

En reprenant notre analogie du parc d'attractions, vous êtes devenu un véritable directeur de la sécurité.

* Vous avez mis en place un **guichet central** (`Serveur d'Identité`) qui est le seul responsable de la vérification de
  l'identité des visiteurs.
* Vous avez conçu des **pass infalsifiables** (`JSON Web Tokens`) qui contiennent non seulement l'identité du visiteur,
  mais aussi ses droits spécifiques ("Accès VIP", "Accès Standard").
* Vous savez maintenant faire la différence entre **vérifier le billet à l'entrée** (`Authentification`) et **vérifier
  le bracelet VIP à l'entrée d'une attraction** (`Autorisation`).
* Plus important encore, vous avez construit un **grand portail d'entrée unique** (`API Gateway avec YARP`) qui
  centralise les contrôles de sécurité. Cela simplifie la vie des visiteurs (les applications clientes) et des
  opérateurs d'attractions (vos microservices).

Vous avez appris à protéger votre système à la fois à ses frontières (avec la Gateway) et à l'intérieur de chaque
service (avec l'autorisation basée sur les claims). C'est une approche de "défense en profondeur" qui est essentielle
pour construire des systèmes fiables et sécurisés.

### Auto-évaluation

Prenez un instant pour consolider vos connaissances sur ces concepts de sécurité critiques.

**Questions à choix multiples**

1. Quelle est la principale fonction d'OAuth2 ?
    * a) Authentifier un utilisateur en vérifiant son mot de passe.
    * b) Standardiser la manière de représenter l'identité d'un utilisateur dans un jeton.
    * c) Fournir un framework pour la délégation d'autorisation, permettant à une application d'accéder à des ressources
      au nom d'un utilisateur.
    * d) Chiffrer la communication entre les microservices.

2. Quelle information cruciale OpenID Connect (OIDC) ajoute-t-il par-dessus OAuth2 ?
    * a) Un "Access Token".
    * b) Un "Refresh Token".
    * c) Un "ID Token" contenant des informations standardisées sur l'utilisateur authentifié.
    * d) Des "scopes" pour définir les permissions.

3. Quelle partie d'un JSON Web Token (JWT) garantit qu'il n'a pas été modifié ?
    * a) Le Header.
    * b) Le Payload.
    * c) La Signature.
    * d) L'algorithme d'encodage Base64Url.

4. Quel est l'un des rôles principaux d'une API Gateway dans une architecture microservices ?
    * a) Stocker les données des utilisateurs.
    * b) Exécuter la logique métier principale de l'application.
    * c) Agir comme un point d'entrée unique, centralisant des préoccupations transversales comme le routage et la
      validation des jetons.
    * d) Gérer les migrations de base de données pour les services en aval.

5. Un utilisateur authentifié avec un jeton valide essaie d'accéder à une ressource pour laquelle il n'a pas les
   permissions. Quel code de statut HTTP devrait-il recevoir ?
    * a) `200 OK`
    * b) `401 Unauthorized` (Non autorisé - problème d'identité)
    * c) `403 Forbidden` (Interdit - problème de droits)
    * d) `404 Not Found` (Non trouvé)

**Questions ouvertes**

6. Expliquez pourquoi il est dangereux de mettre des informations sensibles (comme un numéro de sécurité sociale) dans
   le payload d'un JWT.
7. Quel flux OAuth2 ("grant type") utiliseriez-vous pour une communication de service à service (machine-à-machine) où
   aucun utilisateur n'est impliqué ? Justifiez brièvement.
8. Vous avez une API Gateway qui valide les jetons JWT. Décrivez l'avantage principal de cette approche pour les
   microservices qui se trouvent derrière la Gateway.

### Pour aller plus loin

La sécurité est un domaine sans fin. Voici quelques pistes pour approfondir vos connaissances :

* **Serveurs d'Identité complets :** Explorez la mise en place d'un véritable serveur d'identité avec des solutions
  comme **Duende IdentityServer**, **Keycloak** (open-source), ou des services cloud comme **Auth0** ou **Azure Active
  Directory B2C**. Vous y découvrirez la gestion des utilisateurs, le consentement, la fédération d'identités, etc.
* **Gestion des Secrets :** Nous avons mis nos secrets dans `appsettings.json`, ce qui est inacceptable en production.
  Renseignez-vous sur les solutions de gestion de secrets comme **Azure Key Vault**, **HashiCorp Vault**, ou les "
  secrets" de votre orchestrateur.
* **Sécurité des communications inter-services :** Nous avons sécurisé la périphérie (la Gateway). Mais comment les
  services communiquent-ils de manière sécurisée entre eux à l'intérieur de votre réseau ? Des concepts comme le *
  *mTLS (mutual TLS)** ou l'utilisation de **Service Mesh** (comme Istio ou Linkerd) répondent à ce besoin.

### Suggestions de projets pour pratiquer

* **Niveau Débutant :**
    * **Projet :** Mettre en place l'autorisation basée sur les rôles.
    * **Piste technique :** Dans votre `IdentityService`, générez des jetons pour des utilisateurs ayant différents
      rôles (`"admin"`, `"customer"`). Dans l'`ApiGateway`, créez une politique d'autorisation qui requiert le rôle "
      admin". Protégez une route YARP avec cette politique et vérifiez qu'elle ne laisse passer que les utilisateurs
      avec le bon jeton.

* **Niveau Intermédiaire :**
    * **Projet :** Remplacer le `IdentityService` minimaliste par une solution plus réaliste.
    * **Piste technique :** Suivez un tutoriel pour mettre en place un projet de base avec **Duende IdentityServer**.
      Configurez-le pour gérer des utilisateurs en mémoire et pour servir de l'authentification à votre application
      cliente (même si c'est juste Postman) et à votre API Gateway.

* **Niveau Avancé :**
    * **Projet :** Implémenter le flux "Client Credentials" pour la communication service-à-service.
    * **Piste technique :** Créez un nouveau service `ReportingService`. Configurez-le dans votre serveur d'identité
      comme un client "machine". Modifiez le `ReportingService` pour qu'il s'authentifie auprès du serveur d'identité
      avec son `ClientId` et son `ClientSecret` pour obtenir un jeton. Utilisez ensuite ce jeton pour appeler une API
      protégée du `OrderService` (par exemple, un endpoint `/api/orders/all` réservé aux services internes).

Vos services sont maintenant bien conçus, résilients, observables et sécurisés. Il ne reste plus qu'une étape : comment
les empaqueter et les faire fonctionner ensemble de manière simple et reproductible ? C'est le monde de la
conteneurisation avec Docker, que nous explorerons dans le prochain module.