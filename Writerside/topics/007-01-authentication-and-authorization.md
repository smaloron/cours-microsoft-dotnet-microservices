# Principes d'Authentification et d'Autorisation

Avant de plonger dans les jetons JWT, OAuth2 ou les API Gateways, il est absolument essentiel de maîtriser la différence
entre deux termes que l'on confond souvent : **l'authentification** et **l'autorisation**. Comprendre cette distinction
est la base de toute conception de sécurité robuste.

### L'analogie du concert

Imaginez que vous voulez assister à un grand concert.

1. **L'Authentification : "Prouvez qui vous êtes"**
   Vous arrivez à l'entrée du stade. Un agent de sécurité vous demande votre **billet** et votre **pièce d'identité**.
   Il vérifie que le nom sur le billet correspond à celui de votre pièce d'identité et que le billet est authentique (
   pas une contrefaçon). Une fois cette vérification faite, il vous laisse entrer dans l'enceinte du stade.
   **C'est l'authentification.** C'est le processus qui consiste à **vérifier qu'une personne (ou un service) est bien
   celle qu'elle prétend être**. Le résultat de l'authentification est une **identité** prouvée.

2. **L'Autorisation : "Prouvez ce que vous avez le droit de faire"**
   Vous êtes maintenant à l'intérieur du stade.
    * Votre billet est un billet "pelouse". Vous essayez d'accéder à la zone "carré VIP". Un autre agent de sécurité
      regarde votre billet et vous dit : "Désolé, votre billet ne vous donne pas accès à cette zone."
    * Vous essayez ensuite d'aller dans les coulisses ("backstage"). Un garde du corps vous arrête et vous demande un
      pass "Accès total".
      **C'est l'autorisation.** C'est le processus qui consiste à **vérifier si une identité authentifiée a la
      permission d'effectuer une action spécifique ou d'accéder à une ressource particulière**.

En résumé :

* **Authentification (AuthN) = Qui êtes-vous ?**
* **Autorisation (AuthZ) = Que pouvez-vous faire ?**

L'autorisation ne peut avoir lieu qu'**après** une authentification réussie. On ne peut pas décider des droits de
quelqu'un si on ne sait même pas qui il est.

### Application aux Microservices

Dans notre architecture, ces deux concepts se traduisent ainsi :

* **Authentification :**
    * Un utilisateur se connecte à notre système via une application cliente (web, mobile).
    * Cette application communique avec un service spécialisé, le **Serveur d'Identité (Identity Provider - IdP)**, pour
      vérifier les identifiants de l'utilisateur.
    * Si les identifiants sont corrects, l'IdP émet une "preuve d'identité" : le **jeton JWT**.
    * L'application cliente inclura ce jeton dans chaque appel API ultérieur.
    * Nos microservices (ou l'API Gateway) **authentifieront** chaque requête en vérifiant la validité de ce jeton.

* **Autorisation :**
    * Le jeton JWT ne contient pas seulement l'identité de l'utilisateur, mais aussi des informations sur ses droits,
      appelées des **"claims"** (revendications). Par exemple, un claim pourrait être `role: "admin"` ou
      `permission: "delete_product"`.
    * Lorsqu'une requête authentifiée arrive sur un endpoint spécifique (par exemple `DELETE /api/products/{id}`), le
      `CatalogService` va vérifier les claims présents dans le jeton.
    * Il va appliquer une **politique d'autorisation**, par exemple : "Seuls les utilisateurs ayant le claim
      `role: "admin"` sont autorisés à appeler cet endpoint." Si l'utilisateur n'a pas ce claim, le service lui
      retournera une erreur `403 Forbidden` (Interdit), même si son jeton est parfaitement valide.

```plantuml
@startuml
skinparam monochrome true
title "Flux Authentification vs. Autorisation"

actor User
participant "API Endpoint\n(ex: DELETE /products)" as API
box "Processus de Sécurité"
    participant "1. Middleware\nd'Authentification" as AuthN
    participant "2. Middleware\nd'Autorisation" as AuthZ
end box
participant "Logique du Controller" as Logic

User -> API : Requête avec Jeton JWT
activate API

API -> AuthN : Vérifie le jeton
activate AuthN
alt Jeton invalide ou manquant
    AuthN --x User : 401 Unauthorized
else Jeton valide
    AuthN -> AuthZ : Transmet l'identité\n(ClaimsPrincipal)
    deactivate AuthN
    activate AuthZ
    
    AuthZ -> AuthZ : Vérifie les claims\npar rapport à la politique
    alt Droits insuffisants
        AuthZ --x User : 403 Forbidden
    else Droits suffisants
        AuthZ -> Logic : Exécute l'action
        deactivate AuthZ
        activate Logic
        Logic --> User : 204 No Content
        deactivate Logic
    end
end
@enduml
```

### Le besoin de centraliser l'Authentification

Dans un monolithe, l'authentification était souvent gérée en interne. Dans une architecture microservices, où des
dizaines de services ont besoin de connaître l'identité de l'utilisateur, il est impensable que chaque service ait sa
propre base de données d'utilisateurs et sa propre logique de connexion.

C'est pourquoi on **délègue** cette responsabilité à un service centralisé et spécialisé : le **Serveur d'Identité**.

* **Avantages :**
    * **Single Sign-On (SSO) :** L'utilisateur se connecte une seule fois et peut accéder à tous les services sans avoir
      à se ré-authentifier.
    * **Sécurité renforcée :** La logique complexe et sensible de la gestion des mots de passe, de l'authentification
      multi-facteurs (MFA), etc., est concentrée en un seul endroit, plus facile à sécuriser et à auditer.
    * **Découplage :** Les microservices métier n'ont pas à se soucier de la manière dont les utilisateurs s'
      authentifient (login/mdp, Google, Facebook...). Ils ont juste besoin de savoir comment valider un jeton.

### Exercice 21 : Classer les scénarios

Pour chaque scénario ci-dessous, indiquez s'il s'agit principalement d'un problème d'**Authentification (AuthN)** ou d'*
*Autorisation (AuthZ)**.

1. Un utilisateur essaie d'accéder à son panier mais a oublié son mot de passe.
2. Un utilisateur standard essaie d'accéder au panneau d'administration du site.
3. Un service `ReportingService` essaie d'appeler le `OrderService`, mais sa clé d'API a expiré.
4. Un utilisateur connecté essaie de supprimer la commande d'un autre utilisateur.

#### Correction exercice 21 {collapsible="true"}

1. **Authentification (AuthN) :** Le problème est de prouver son identité. L'utilisateur n'arrive pas à se connecter.

2. **Autorisation (AuthZ) :** L'utilisateur est probablement connecté (authentifié), mais son identité (utilisateur
   standard) ne lui donne pas les droits nécessaires pour accéder à la ressource "panneau d'administration".

3. **Authentification (AuthN) :** La clé d'API est un moyen pour un service de prouver son identité à un autre. Si elle
   a expiré, le `ReportingService` ne peut plus s'authentifier auprès du `OrderService`.

4. **Autorisation (AuthZ) :** L'utilisateur est authentifié. Le système doit avoir une politique d'autorisation qui
   stipule "un utilisateur ne peut accéder qu'aux commandes qui lui appartiennent". L'action est refusée car l'identité
   de l'utilisateur ne correspond pas au propriétaire de la ressource.

### Conclusion de ce chapitre

La distinction entre authentification et autorisation est claire pour vous. Vous comprenez que la première étape est de
prouver son identité, et que la seconde est de vérifier les permissions associées à cette identité. Vous avez également
compris pourquoi, dans un monde de microservices, la gestion de l'identité doit être centralisée.

Maintenant que ces concepts sont en place, nous allons explorer les standards et les technologies qui nous permettent
d'implémenter ce flux de manière sécurisée et interopérable : OAuth2 et OpenID Connect.