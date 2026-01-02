# Module 6 : Conclusion

Félicitations ! Vous avez traversé l'un des aspects les plus critiques et les plus complexes de la gestion des
microservices. Vos services ne sont plus des entités isolées et opaques ; ils sont devenus des systèmes transparents,
communicants et compréhensibles. Vous avez appris à écouter ce que vos services ont à dire, ce qui est une compétence
inestimable pour tout développeur travaillant sur des systèmes distribués.

### Ce que vous avez accompli

En reprenant notre analogie de l'usine, vous n'êtes plus un directeur enfermé dans son bureau. Vous avez construit une *
*salle de contrôle de pointe**.

* Vous avez installé des **voyants d'état lumineux** sur chaque machine (`Health Checks`), vous informant d'un simple
  coup d'œil si tout fonctionne, s'il y a un problème ou si une machine est en panne.
* Vous avez équipé chaque machine d'un **journal de bord détaillé et structuré** (`Logging Structuré avec Serilog`),
  vous permettant de savoir précisément ce qui s'est passé à chaque étape de la production.
* Vous avez mis en place un **système de suivi par code-barres** (`Traçage Distribué avec OpenTelemetry/Jaeger`), vous
  permettant de retracer le parcours exact de n'importe quelle pièce à travers toute l'usine pour identifier
  instantanément les goulots d'étranglement.
* Enfin, vous avez installé des **capteurs de performance** sur tout l'équipement (`Métriques avec Prometheus`),
  affichant sur des écrans des graphiques en temps réel qui vous permettent de surveiller la santé globale de l'usine et
  d'anticiper les pannes.

Mettre en place l'observabilité n'est pas une réflexion après coup ; c'est une partie intégrante de la conception d'un
système microservices. Sans elle, vous naviguez à l'aveugle. Avec elle, vous avez la capacité de diagnostiquer,
d'optimiser et de maintenir votre système en toute confiance, même lorsqu'il devient de plus en plus complexe.

### Auto-évaluation

Prenez un moment pour vérifier votre compréhension des piliers de l'observabilité.

**Questions à choix multiples**

1. Quelle est la différence fondamentale entre une sonde de Liveness et une sonde de Readiness ?
    * a) Liveness vérifie la base de données, Readiness vérifie la mémoire.
    * b) Liveness vérifie si le processus est en cours d'exécution et non bloqué (doit être redémarré en cas d'échec),
      tandis que Readiness vérifie si le service est prêt à accepter du trafic (doit être retiré du load balancer en cas
      d'échec).
    * c) Liveness est pour l'environnement de développement, Readiness pour la production.
    * d) Il n'y a pas de différence, ce sont deux noms pour la même chose.

2. Quel est le principal avantage du logging structuré par rapport au logging textuel classique ?
    * a) Les logs sont plus courts et prennent moins de place sur le disque.
    * b) Il est plus facile à lire pour un humain dans une console.
    * c) Il transforme les logs en données riches (clé-valeur) qui peuvent être facilement interrogées, filtrées et
      analysées par des machines.
    * d) Il est nativement chiffré.

3. Dans le contexte du traçage distribué, qu'est-ce qu'une "Trace" ?
    * a) Un enregistrement de log unique.
    * b) Une collection de "Spans" qui représentent le parcours complet d'une requête à travers un ou plusieurs
      services.
    * c) Une mesure de la latence d'un seul appel HTTP.
    * d) Une erreur qui s'est produite dans un service.

4. Comment Prometheus collecte-t-il principalement les métriques de vos applications ?
    * a) Les applications "poussent" (push) leurs métriques vers Prometheus via des événements.
    * b) Prometheus lit directement les fichiers de log des applications.
    * c) Prometheus interroge ("scrape") un endpoint HTTP `/metrics` exposé par chaque application à intervalles
      réguliers (modèle "pull").
    * d) Il se connecte directement aux bases de données des applications.

5. Quel est le rôle principal d'OpenTelemetry (OTel) ?
    * a) C'est un outil de visualisation de traces, concurrent de Jaeger.
    * b) C'est un système de centralisation de logs.
    * c) C'est un standard et un ensemble de bibliothèques pour instrumenter le code afin de générer et d'exporter des
      données de télémétrie (traces, métriques, logs) de manière agnostique au backend.
    * d) C'est une bibliothèque de logging structuré, concurrente de Serilog.

**Questions ouvertes**

6. Vous constatez dans Jaeger qu'une requête prend 2 secondes au total. Le span du `OrderService` dure 1.9 seconde, et à
   l'intérieur, le span de l'appel au `CatalogService` ne dure que 100 millisecondes. Quelle conclusion pouvez-vous
   tirer sur l'origine du ralentissement ?
7. Vous voulez être alerté si plus de 5% des réponses de votre `PaymentService` sont des erreurs `500` sur une période
   de 5 minutes. Quel pilier de l'observabilité (Logs, Traces ou Métriques) est le plus adapté pour mettre en place
   cette alerte, et pourquoi ?
8. Qu'est-ce qu'un "Correlation ID" (ou `TraceId`) et pourquoi est-il si important dans une architecture microservices ?

### Pour aller plus loin

L'observabilité est un domaine en constante évolution.

* **Visualisation unifiée avec Grafana :** Prometheus est excellent pour la collecte de données et les alertes, mais
  pour la visualisation, il est souvent associé à **Grafana**. Grafana est un outil de création de tableaux de bord
  open-source qui peut se connecter à de multiples sources de données (Prometheus, Jaeger, des bases de données SQL,
  etc.) pour créer des dashboards unifiés qui corrèlent vos métriques, traces et logs.
* **Logging avec Seq :** Pour une expérience de centralisation et d'analyse de logs structurés simple et puissante en
  .NET, **Seq** est une alternative fantastique à la stack ELK. Il est très facile à mettre en place avec Serilog.
* **eBPF et l'observabilité sans instrumentation :** Des technologies plus récentes comme eBPF (Extended Berkeley Packet
  Filter) permettent d'obtenir un niveau d'observabilité profond au niveau du noyau du système d'exploitation, parfois
  sans même avoir à modifier le code de l'application. C'est un domaine de pointe à surveiller.

### Suggestions de projets pour pratiquer

* **Niveau Débutant :**
    * **Projet :** Ajouter des bilans de santé pour les dépendances restantes.
    * **Piste technique :** Si votre `OrderService` dépend de RabbitMQ, ajoutez le paquet
      `AspNetCore.HealthChecks.Rabbitmq` et configurez un bilan de santé qui vérifie la connexion au broker.

* **Niveau Intermédiaire :**
    * **Projet :** Mettre en place Seq pour centraliser les logs.
    * **Piste technique :** Lancez Seq via Docker. Ajoutez le "sink" Serilog `Serilog.Sinks.Seq` à vos deux projets.
      Configurez-le dans `appsettings.json` pour envoyer les logs à votre instance Seq locale. Faites des requêtes et
      explorez l'interface de Seq pour voir comment le filtrage par propriétés structurées devient incroyablement
      simple.

* **Niveau Avancé :**
    * **Projet :** Mettre en place Grafana.
    * **Piste technique :** Lancez Grafana via Docker. Configurez une source de données ("Data Source") pour qu'elle
      pointe vers votre instance Prometheus. Créez un nouveau tableau de bord et ajoutez des panneaux pour visualiser
      des métriques clés comme le nombre de requêtes par seconde, la latence moyenne, et le taux d'erreur, en utilisant
      le langage PromQL.

Nos services sont maintenant des systèmes ouverts et compréhensibles. Il nous reste cependant un point crucial à aborder
pour une mise en production : comment sécuriser les communications et s'assurer que seuls les utilisateurs et services
autorisés peuvent accéder à nos APIs ? C'est le sujet du prochain module.