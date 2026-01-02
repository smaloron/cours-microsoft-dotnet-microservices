# Module 4 : Communication Inter-Services et Résilience

Félicitations ! Vous avez des services qui sont des champions de l'autonomie. Ils sont bien découpés, ont leur propre
base de données et sont parfaitement documentés. Mais l'autonomie ne signifie pas l'isolement. Pour que l'application d'
e-commerce fonctionne, le `OrderService` doit pouvoir demander au `CatalogService` si un produit est en stock.

Ce module est entièrement consacré à la manière dont nos services interagissent, en se concentrant sur la communication
synchrone (HTTP) et, plus important encore, sur la **résilience** de ces échanges.

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Maîtriser** la communication synchrone en utilisant `HttpClientFactory` dans ASP.NET Core.
* **Comprendre** les défis inhérents aux appels réseau (latence, pannes temporaires, dépendances).
* **Implémenter** des politiques de résilience (Retry, Circuit Breaker, Timeout) en utilisant la bibliothèque Polly.
* **Intégrer** ces politiques à `HttpClientFactory` pour rendre vos appels inter-services robustes.

### Pourquoi ce module est-il important pour vous ?

Imaginez que vous passiez une commande dans notre aire de restauration. Le responsable des commandes (`OrderService`)
doit appeler le stand à pizzas (`CatalogService`) pour vérifier si la pizza est disponible.

**L'analogie de l'appel téléphonique**

1. **L'appel simple (HttpClient) :** Vous décrochez le téléphone et vous appelez. Si la ligne est occupée ou si personne
   ne répond, vous raccrochez et vous n'aurez pas votre pizza. C'est le comportement par défaut d'un appel HTTP simple :
   si ça échoue, ça échoue.

2. **L'appel résilient (Polly) :**
    * **Le Rappel (Retry) :** Vous appelez le stand, la ligne est occupée (panne temporaire du service). Au lieu
      d'abandonner, vous raccrochez et **rappelez après 5 secondes**. C'est le pattern **Retry**.
    * **L'Interrupteur (Circuit Breaker) :** Si vous appelez le stand 10 fois de suite et que la ligne est toujours
      occupée, vous finissez par penser que le stand est définitivement fermé. Au lieu de gaspiller votre temps à
      rappeler toutes les 5 secondes, vous décidez de ne pas les rappeler pendant la prochaine heure. Vous avez **ouvert
      le circuit**. C'est le pattern **Circuit Breaker**. Il permet à votre service de ne pas surcharger inutilement un
      service défaillant, lui donnant le temps de se rétablir.
    * **La Montre (Timeout) :** Vous appelez, mais le cuisinier vous répond et vous met en attente pour 5 minutes. Au
      lieu d'attendre indéfiniment, vous raccrochez après 30 secondes, considérant que le service est trop lent. C'est
      le pattern **Timeout**.

Dans un environnement microservices, la défaillance réseau est la norme, pas l'exception. Un service peut être en
redémarrage, la latence peut monter en flèche, ou une base de données peut subir une micro-interruption. Apprendre à
gérer ces défaillances avec élégance, c'est ce qui distingue un système fragile d'un système réellement **résilient**.

Nous allons commencer par structurer nos appels réseau avec le bon outil en ASP.NET Core : `HttpClientFactory`.

```plantuml
@startuml
skinparam monochrome true
title "Appel Synchrone Résilient"

participant "OrderService" as OS
participant "HttpClientFactory" as HCF
participant "Polly Policy" as P
participant "CatalogService" as CS

OS -> HCF : Requête GET Produit
activate OS
activate HCF

HCF -> P : Applique les politiques (Retry, CB)
activate P

P -> CS : Appel HTTP
activate CS
CS -[#red]x CS : Panne temporaire
CS --x P : Échec
deactivate CS

P -> P : 1. Retry
P -> CS : Appel HTTP (tentative 2)
activate CS
CS --> P : Succès (200 OK)
deactivate CS

P -> HCF : Retourne résultat
deactivate P

HCF --> OS :
deactivate HCF
deactivate OS

note right of CS
  La panne a été absorbée
  par la politique Retry.
end note
@enduml
```