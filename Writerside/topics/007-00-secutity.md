# Module 7 : Sécurité des Microservices

Jusqu'à présent, nos services communiquent dans un monde idéal où tout le monde est gentil et a le droit de tout faire.
N'importe qui peut appeler notre API pour créer une commande ou supprimer un produit. En production, c'est une porte
ouverte à tous les abus. Il est temps de mettre en place des gardes à l'entrée de nos services pour contrôler qui entre
et ce qu'il a le droit de faire.

Ce module est consacré à la sécurisation de nos APIs et des communications inter-services.

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Différencier** les concepts d'authentification et d'autorisation.
* **Comprendre** le rôle des standards OAuth2 et OpenID Connect (OIDC) pour déléguer l'authentification.
* **Valider** et utiliser des JSON Web Tokens (JWT) dans vos APIs ASP.NET Core pour sécuriser vos endpoints.
* **Mettre en place** une API Gateway (avec YARP) pour centraliser la sécurité et simplifier l'architecture.

### Pourquoi ce module est-il important pour vous ?

Imaginez que notre aire de restauration est située dans un grand parc d'attractions.

1. **L'Authentification (Qui êtes-vous ?) :** Pour entrer dans le parc, vous devez présenter un **ticket d'entrée** ou
   un **pass annuel** à un guichet. L'agent de sécurité vérifie que votre ticket est valide et vous laisse entrer. Il ne
   sait pas (et n'a pas besoin de savoir) ce que vous allez faire à l'intérieur, il vérifie juste votre **identité**.
   C'est l'**authentification**. Le guichet central est notre **Serveur d'Identité** (Identity Provider).

2. **L'Autorisation (Qu'avez-vous le droit de faire ?) :** Votre ticket d'entrée est un pass standard. Il vous donne le
   droit de vous promener dans le parc et d'accéder aux attractions de base. Mais il y a aussi une attraction "VIP" avec
   une file d'attente séparée. Pour y accéder, vous devez avoir un **bracelet spécial** que l'opérateur de l'attraction
   va vérifier. Ce bracelet contient vos **droits** (ou "claims"). C'est l'**autorisation**. Chaque service est comme
   une attraction qui vérifie si vous avez les bons droits pour accéder à ses fonctionnalités.

3. **Le Jeton (JWT) :** Comment matérialiser ce ticket et ce bracelet ? Imaginez un pass unique, infalsifiable, qui
   contient toutes ces informations :
    * Qui vous êtes (votre nom, votre ID de visiteur).
    * Les droits que vous avez ("Accès VIP", "Accès standard").
    * Une date d'expiration ("Valide uniquement aujourd'hui").
    * Une signature numérique qui prouve que c'est bien le parc qui a émis ce pass.
      C'est exactement ce qu'est un **JSON Web Token (JWT)**.

4. **Le Point d'Entrée Unique (API Gateway) :** Au lieu d'avoir un contrôle de sécurité à l'entrée de chaque
   attraction (ce qui serait inefficace), il y a un **grand portail d'entrée** au parc. C'est ici que votre pass est
   scanné une bonne fois pour toutes. Une fois à l'intérieur, les opérateurs des attractions peuvent faire confiance au
   fait que vous avez déjà été validé à l'entrée. Une **API Gateway** joue ce rôle : c'est le point d'entrée unique de
   votre système qui peut centraliser la validation des jetons JWT.

Dans ce module, vous apprendrez à mettre en place ce guichet, à émettre et à valider ces pass (JWT), et à configurer les
gardes à l'entrée de vos "attractions" (vos services) pour qu'ils ne laissent passer que les personnes autorisées.

```plantuml
@startuml
skinparam monochrome true

actor "Utilisateur" as User
participant "Application Client\n(ex: SPA, Mobile)" as App
participant "Serveur d'Identité\n(ex: Duende IS, Auth0)" as IDP
participant "API Gateway\n(YARP)" as GW
participant "OrderService" as OS

User -> App : 1. Se connecte (login/mdp)
App -> IDP : 2. Demande un jeton
IDP --> App : 3. Retourne un Jeton JWT

App -> GW : 4. Appel API avec le Jeton JWT\n(Header: "Authorization: Bearer ...")
activate GW
GW -> GW : 5. Valide la signature et\nl'expiration du jeton
GW -> OS : 6. Transmet la requête\n(avec les infos utilisateur)
activate OS
OS -> OS : 7. Vérifie les droits (claims)\npour cette action
OS --> GW : 8. Réponse
deactivate OS
GW --> App : 9. Réponse
deactivate GW

@enduml
```