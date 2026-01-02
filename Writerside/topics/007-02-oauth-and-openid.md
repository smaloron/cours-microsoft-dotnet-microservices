# OAuth2 et OpenID Connect (OIDC)

Nos services ont besoin d'un moyen standardisé de gérer l'authentification déléguée. Il serait insensé de réinventer la
roue pour chaque projet. Heureusement, des standards ouverts et matures existent pour cela : **OAuth2** et **OpenID
Connect (OIDC)**. Il est crucial de comprendre la différence entre les deux.

### OAuth2 : Le protocole de la Délégation d'Autorisation

**L'analogie du valet de parking**

Imaginez que vous arriviez à un hôtel de luxe.

* Vous pourriez donner la clé de votre voiture au valet. Avec cette clé, il peut tout faire : conduire la voiture,
  ouvrir la boîte à gants, ouvrir le coffre. C'est risqué.
* Ou alors, votre voiture de luxe a une **clé spéciale "Valet"**. Cette clé permet uniquement de démarrer le moteur et
  de conduire la voiture. Elle ne permet pas d'ouvrir le coffre ou la boîte à gants.

Vous n'avez pas donné votre **identité** au valet. Vous lui avez **délégué une permission limitée** ("le droit de
conduire ma voiture pour la garer").

**OAuth2 est ce protocole de délégation d'autorisation.** Il ne s'occupe PAS de savoir qui vous êtes. Il s'occupe de
permettre à une application tierce (l'application "cliente") d'accéder à des ressources protégées (vos APIs) au nom d'un
utilisateur, sans que l'application cliente n'ait jamais à connaître le mot de passe de l'utilisateur.

**Les acteurs d'OAuth2 :**

* **Resource Owner (Propriétaire de la ressource) :** C'est l'utilisateur final (vous).
* **Client :** L'application qui veut accéder aux ressources (ex: votre application front-end React, une application
  mobile).
* **Authorization Server (Serveur d'autorisation) :** Le service qui sait comment authentifier le Resource Owner et qui
  émet les jetons d'accès (notre futur Serveur d'Identité).
* **Resource Server (Serveur de ressources) :** L'API qui protège les ressources (vos microservices).

Le résultat d'un flux OAuth2 réussi est un **Access Token (Jeton d'accès)**. Ce jeton est comme la clé "Valet" : il
représente un ensemble de permissions (appelées **"scopes"**) pour accéder à certaines ressources, pour une durée
limitée.

### Le problème d'OAuth2 : Il ne gère pas l'identité

L'Access Token dit **ce que le client a le droit de faire**, mais il ne dit pas de manière standardisée **qui est
l'utilisateur** derrière. C'est un problème. Comment afficher "Bonjour, Alice" dans l'application si le jeton ne
contient pas le nom d'Alice de manière fiable ? Les applications ont commencé à utiliser des endpoints non standards (
comme un `/userinfo`) pour récupérer ces informations, ce qui n'était pas idéal.

### OpenID Connect (OIDC) : La couche d'identité sur OAuth2

**L'analogie du badge d'employé**

Revenons à notre hôtel. En plus de la clé "Valet", imaginez que l'hôtel vous donne un badge d'invité qui contient votre
photo, votre nom et votre numéro de chambre. Ce badge prouve votre **identité** au sein de l'hôtel.

**OpenID Connect (OIDC) est cette couche d'identité.** C'est un standard construit **au-dessus d'OAuth2**. Il ne
remplace pas OAuth2, il l'étend.

* Il utilise le flux OAuth2 pour l'autorisation.
* Mais il ajoute un deuxième type de jeton : l'**ID Token (Jeton d'identité)**.

L'**ID Token** est un jeton spécial (au format JWT) qui contient des informations standardisées sur l'utilisateur
authentifié (son identifiant unique `sub`, son nom `name`, son email `email`, etc.). Il est destiné **uniquement au
Client** (l'application front-end) pour qu'il puisse gérer la session de l'utilisateur et personnaliser l'interface.

**L'Access Token**, lui, reste destiné aux **Resource Servers** (vos APIs) pour l'autorisation.

```plantuml
@startuml
skinparam monochrome true
title "OAuth2 vs. OpenID Connect"

' --- SECTION OAUTH2 ---
box "Flux OAuth2" #FFF
  actor User
  participant Client
  participant "Authorization Server" as AS_OAuth
  participant "Resource Server\n(API)" as RS_OAuth
end box

User -> Client : Action
Client -> AS_OAuth : Demande d'autorisation
AS_OAuth -> User : Demande de consentement
User -> AS_OAuth : Consentement (login/mdp)
AS_OAuth -> Client : Retourne un **Access Token**
Client -> RS_OAuth : Appel API avec Access Token
RS_OAuth -> RS_OAuth : Valide le token et les scopes
RS_OAuth --> Client : Données protégées

== Séparation des concepts ==

' --- SECTION OIDC ---
box "Flux OpenID Connect" #F9F9F9
  actor User2 as "User"
  participant Client2 as "Client"
  participant "Authorization Server" as AS_OIDC
  participant "Resource Server\n(API)" as RS_OIDC
end box

User2 -> Client2 : Action
Client2 -> AS_OIDC : Demande d'autorisation\n(avec le scope "openid")
AS_OIDC -> User2 : Demande de consentement
User2 -> AS_OIDC : Consentement (login/mdp)
AS_OIDC -> Client2 : Retourne **Access Token ET ID Token**
Client2 -> Client2 : Utilise l'**ID Token**\npour authentifier l'utilisateur\net gérer la session.
Client2 -> RS_OIDC : Appel API avec **Access Token**

@enduml
```

![oauth.svg](oauth.svg)



<tip>
**En résumé :**
*   Vous utilisez **OAuth2** quand vous voulez autoriser une application à accéder à une API.
*   Vous utilisez **OpenID Connect** quand vous voulez **authentifier un utilisateur** ET autoriser une application à accéder à une API.
Dans 99% des cas de microservices avec une interface utilisateur, vous utiliserez **OpenID Connect**.
</tip>

### Les "Flows" OAuth2/OIDC

Le standard définit plusieurs "flux" (flows) ou "grant types" selon le type d'application cliente. Les deux plus
importants pour nous sont :

1. **Authorization Code Flow (with PKCE)**
    * **Pour qui ?** Les applications web traditionnelles et les applications "Single-Page Application" (SPA) comme
      React, Angular, Vue, ainsi que les applications mobiles.
    * **Comment ça marche ?** C'est le flux le plus sécurisé pour les applications avec un utilisateur. Il implique
      plusieurs redirections entre le client et le serveur d'autorisation. Le client reçoit un "code d'autorisation"
      temporaire, qu'il échange ensuite contre les jetons (Access et ID Token) via un canal "back-channel" plus
      sécurisé.
2. **Client Credentials Flow**
    * **Pour qui ?** Pour la communication **machine-à-machine** (M2M). Par exemple, quand notre `ReportingService` (un
      service backend) veut appeler le `OrderService`. Il n'y a pas d'utilisateur impliqué.
    * **Comment ça marche ?** Le service client s'authentifie directement auprès du serveur d'autorisation avec son
      propre `ClientId` et son `ClientSecret` et obtient un Access Token pour appeler une autre API.

### Exercice 22 : Quel flux pour quel usage ?

Pour chacun des scénarios suivants, indiquez quel flux OAuth2/OIDC vous utiliseriez (`Authorization Code` ou
`Client Credentials`).

1. Un utilisateur se connecte à une application mobile pour consulter son historique de commandes.
2. Un service `BatchProcessingService`, qui tourne toutes les nuits, doit appeler le `CatalogService` pour mettre à jour
   les stocks.
3. Un utilisateur se connecte sur votre site web (développé en React) pour modifier son profil.
4. Votre `OrderService` doit appeler un service de paiement externe (comme Stripe) pour traiter une transaction.

#### Correction exercice 22 {collapsible="true"}

1. **Authorization Code Flow :** Il y a un utilisateur humain qui interagit avec une application cliente (mobile). C'est
   le cas d'usage standard pour ce flux.

2. **Client Credentials Flow :** Il n'y a pas d'utilisateur. C'est une communication purement "backend". Le
   `BatchProcessingService` est un client machine qui a sa propre identité.

3. **Authorization Code Flow :** C'est une application de type SPA avec un utilisateur. C'est le cas d'usage parfait
   pour le flux "Authorization Code with PKCE".

4. **Client Credentials Flow :** Du point de vue de Stripe, votre `OrderService` est un client machine. Il
   s'authentifiera avec une clé d'API (qui est une forme de `ClientId`/`ClientSecret`) pour obtenir les droits
   d'effectuer des paiements.

### Conclusion de ce chapitre

Les concepts d'OAuth2 et d'OpenID Connect ne sont plus mystérieux pour vous. Vous comprenez qu'OAuth2 est le fondement
de l'**autorisation déléguée** et qu'OIDC est la surcouche qui ajoute l'**authentification de l'utilisateur**. Vous
savez également choisir le bon flux en fonction du type de client.

Ces flux aboutissent à la génération d'un artefact crucial : le jeton. Dans le prochain chapitre, nous allons disséquer
le format de jeton le plus populaire aujourd'hui : le JSON Web Token (JWT).