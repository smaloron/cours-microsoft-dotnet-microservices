# Module 6 : Résilience et Observabilité

Félicitations pour avoir maîtrisé les différents modes de communication ! Vos services peuvent maintenant collaborer de
manière synchrone et asynchrone. Mais votre système est devenu une "boîte noire distribuée". Quand un client se plaint
que sa commande a échoué, comment pouvez-vous retracer son parcours à travers `OrderService`, `CatalogService` et
`PaymentService` pour trouver la cause racine du problème ? Comment savoir si un de vos services est sur le point de
tomber en panne à cause d'une surcharge ?

Ce module est consacré à l'art d'éclairer l'intérieur de cette boîte noire. C'est le domaine de l'**observabilité**.

### Objectifs pédagogiques

À la fin de ce module, vous serez capable de :

* **Implémenter** des "Health Checks" pour exposer l'état de santé de vos microservices.
* **Mettre en place** un logging structuré avec Serilog pour capturer des logs riches et exploitables.
* **Intégrer** le traçage distribué avec OpenTelemetry pour suivre une requête de bout en bout.
* **Comprendre** l'importance des métriques pour la surveillance de la performance et de la santé (avec Prometheus).

### Pourquoi ce module est-il important pour vous ?

Imaginez que vous êtes le directeur d'une grande usine de fabrication. Votre usine est composée de plusieurs chaînes de
montage autonomes (vos microservices).

* **Sans observabilité :** Vous êtes assis dans votre bureau. Vous ne savez ce qui se passe que lorsque le contremaître
  de la chaîne d'emballage (`PaymentService`) défonce votre porte en criant : "Tout est arrêté, nous n'avons plus de
  cartons !". Il est trop tard, la production est bloquée.
* **Avec observabilité :** Vous êtes dans une salle de contrôle remplie d'écrans. C'est l'équivalent de nos outils
  d'observabilité.
    1. **Les Voyants d'État (Health Checks) :** Sur chaque machine, il y a un voyant vert, orange ou rouge. D'un seul
       coup d'œil, vous savez si une machine est en parfaite santé, si elle a un problème mineur, ou si elle est en
       panne.
    2. **Les Journaux de Bord (Logging Structuré) :** Chaque machine enregistre en détail tout ce qu'elle fait : "10:05:
       23 - Pièce #A5 reçue. 10:05:24 - Perçage effectué. 10:05:25 - Pièce #A5 envoyée à la machine suivante." Si une
       pièce est défectueuse, vous pouvez lire ces journaux pour savoir exactement où et quand le problème est survenu.
    3. **Le Suivi des Pièces (Traçage Distribué) :** Chaque pièce qui entre dans l'usine est marquée d'un code-barres
       unique (`Correlation ID` ou `Trace ID`). À chaque étape, sur chaque machine, ce code est scanné. Si la pièce #A5
       sort défectueuse, vous pouvez scanner son code et instantanément voir tout son parcours : "Machine de découpe ->
       Machine de perçage -> Machine de peinture", avec le temps passé à chaque étape. Vous pouvez identifier le goulot
       d'étranglement ou la machine défaillante en quelques secondes.
    4. **Les Compteurs de Performance (Métriques) :** Des capteurs sur chaque machine mesurent en temps réel la vitesse
       de production, la température, la consommation d'énergie, etc. Vous pouvez afficher ces données sur des
       graphiques (votre tableau de bord Prometheus/Grafana) pour détecter les tendances ("la machine de perçage chauffe
       anormalement depuis 2h") et anticiper les pannes avant qu'elles ne surviennent.

L'observabilité, ce n'est pas juste "avoir des logs". C'est la capacité à poser des questions sur votre système de l'
extérieur — "Où la requête de ce client a-t-elle ralenti ?", "Quel service consomme le plus de mémoire ?" — et d'obtenir
des réponses. Dans un système distribué, c'est indispensable pour le débogage, la maintenance et l'optimisation.

```plantuml
@startuml
skinparam monochrome true
title "Les Piliers de l'Observabilité"

rectangle "Application Microservices" {
    [Service A]
    [Service B]
    [Service C]
}

package "Outils d'Observabilité" {
    folder "Collecte" {
        [Agent OpenTelemetry]
    }
    folder "Stockage & Visualisation" {
        database "Logs (Seq, ELK)" as Logs
        database "Traces (Jaeger, Zipkin)" as Traces
        database "Métriques (Prometheus)" as Metrics
    }
}

[Service A] --> [Agent OpenTelemetry]
[Service B] --> [Agent OpenTelemetry]
[Service C] --> [Agent OpenTelemetry]

[Agent OpenTelemetry] --> Logs
[Agent OpenTelemetry] --> Traces
[Agent OpenTelemetry] --> Metrics

note left of [Service A]
  - **Health Checks** : exposes /health
  - **Logs Structurés** : écrit des événements JSON
  - **Traces Distribuées** : propage un Trace ID
  - **Métriques** : expose /metrics
end note
@endumlum
```