# Module bonus 9 : Tests dans une Architecture Microservices

Félicitations ! Vous avez une application microservices complète qui tourne dans Docker Compose. C'est un
accomplissement majeur. Mais comment être sûr que la nouvelle fonctionnalité que vous ajouterez demain au
`CatalogService` ne cassera pas le `OrderService` ? Comment refactoriser votre code en toute confiance, sans craindre
des régressions inattendues ? La réponse est une stratégie de test robuste et automatisée.

Ce module est entièrement consacré à l'art et la science de tester une application distribuée.

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Écrire** des tests unitaires rapides et isolés pour valider la logique métier de vos services en utilisant xUnit.
* **Mettre en œuvre** des tests d'intégration puissants avec `WebApplicationFactory` pour valider un microservice et ses
  dépendances internes (comme la base de données).
* **Comprendre** le concept des tests de contrat ("Consumer-Driven Contracts") pour garantir que les services peuvent
  évoluer indépendamment sans briser leurs intégrations.

### Pourquoi ce module est-il important pour vous ?

Imaginez que vous ne construisez plus une aire de restauration, mais une voiture complexe. Votre application est la
voiture finie, et chaque microservice est un composant majeur : le moteur (`CatalogService`), la transmission (
`OrderService`), le système de freinage (`PaymentService`), etc.

* **Sans tests :** Vous assemblez la voiture avec des pièces que vous espérez fonctionnelles. Vous mettez la clé dans le
  contact et... la voiture n'explose pas. Succès ? Vous ne le saurez vraiment qu'en conduisant sur l'autoroute à 130
  km/h. C'est une approche stressante et dangereuse.
* **Avec une stratégie de test :** Vous mettez en place un département de contrôle qualité rigoureux.
    1. **Le Test Unitaire (Unit Test) :** Avant même d'assembler le moteur, les ingénieurs testent chaque composant
       isolément. Ils vérifient qu'une bougie produit bien une étincelle, qu'un piston a la bonne taille. Ces tests sont
       **ultra-rapides** et **très ciblés**.
    2. **Le Test d'Intégration (Integration Test) :** Une fois les composants validés, on assemble le **moteur complet
       **. On le met sur un banc d'essai, on le connecte à une arrivée d'essence et à un système d'échappement (ses
       dépendances directes, comme une base de données), et on le fait tourner. On vérifie que tous les pistons, bougies
       et valves fonctionnent en **harmonie**. C'est le test d'un microservice dans son ensemble.
    3. **Le Test de Contrat (Contract Test) :** L'équipe qui fabrique le moteur et l'équipe qui fabrique le châssis
       doivent se mettre d'accord sur un **"contrat"** : "Le moteur aura 4 points de fixation, à ces coordonnées
       exactes, avec des boulons de M12". L'équipe du moteur n'a pas besoin du châssis entier pour vérifier. Elle
       utilise un gabarit qui simule les points de fixation. L'équipe du châssis fait de même avec un bloc moteur aux
       bonnes dimensions. Ils garantissent la compatibilité **sans avoir à assembler la voiture entière**. C'est ce qui
       permet à des services de s'assurer qu'ils respectent leurs promesses d'API mutuelles.

Mettre en place des tests automatisés, ce n'est pas "perdre du temps", c'est **investir dans la vitesse et la confiance
à long terme**. C'est ce qui vous permettra de livrer de nouvelles fonctionnalités rapidement, sans avoir peur de tout
casser.

```plantuml
@startuml
skinparam monochrome true
title "La Pyramide des Tests en Microservices"

scale 1.5

' Define the layers of the pyramid
@startgantt
[Test Unitaire] lasts 20 days
[Test d'Intégration] lasts 15 days
[Test de Contrat] lasts 10 days
[Test End-to-End (E2E)] lasts 5 days
@endgantt

' Add descriptions
note right of [Test Unitaire]
  **Rapides, nombreux, isolés**
  Teste une seule classe/méthode.
  (ex: xUnit + Moq)
end note

note right of [Test d'Intégration]
  **Plus lents, moins nombreux**
  Teste un service complet avec ses dépendances réelles (DB in-memory).
  (ex: WebApplicationFactory)
end note

note right of [Test de Contrat]
  **Garantit la compatibilité entre services**
  Vérifie que le "consommateur" et le "producteur"
  d'une API respectent le même contrat.
  (ex: Pact)
end note

note right of [Test End-to-End (E2E)]
  **Très lents, fragiles, peu nombreux**
  Teste un parcours utilisateur complet sur le système déployé.
  **À utiliser avec parcimonie !**
end note
@enduml
```

Commençons par la base de la pyramide : les tests unitaires.