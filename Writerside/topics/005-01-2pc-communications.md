# Pourquoi Éviter les Transactions Distribuées (2PC)

Dans notre monolithe, garantir la cohérence était simple. Si la création d'une commande impliquait de modifier la table
`Orders` et la table `Stock`, nous pouvions envelopper ces deux opérations dans une seule transaction de base de
données. C'était **atomique** : soit les deux opérations réussissaient, soit les deux échouaient. Le système n'était
jamais laissé dans un état incohérent (une commande créée mais le stock non décrémenté).

Avec l'architecture microservices, `Orders` est dans la base de données du `OrderService` et `Stock` est dans celle du
`CatalogService`. Comment garantir cette atomicité à travers deux bases de données distinctes, potentiellement sur deux
machines différentes ?

### La "solution" classique : le protocole 2PC

Pendant longtemps, la réponse théorique à ce problème a été le protocole de **validation en deux phases (Two-Phase
Commit, ou 2PC)**.

**L'analogie du contrat de mariage**

Imaginez que deux personnes, Alice (`OrderService`) et Bob (`CatalogService`), doivent signer un contrat important. Pour
que le contrat soit valide, les deux signatures sont obligatoires. S'il n'y en a qu'une, le contrat est nul. Un
notaire (`Transaction Coordinator`) est chargé de superviser la signature.

1. **Phase 1 : La phase de préparation ("Prepare")**
    * Le notaire demande à Alice : "Es-tu prête à signer et absolument certaine de pouvoir le faire ?" Alice vérifie son
      stylo, relit le contrat, et si tout est bon, elle **bloque sa décision** (elle ne peut plus changer d'avis) et
      répond "Oui, je suis prête".
    * Le notaire fait de même avec Bob. Bob vérifie tout, **bloque sa décision** et répond "Oui, je suis prêt".

2. **Phase 2 : La phase de validation ("Commit")**
    * Si le notaire a reçu un "Oui" de tout le monde, il annonce : "Très bien, signez tous les deux maintenant !". Alice
      et Bob apposent leur signature. C'est le **commit**.
    * Si le notaire reçoit ne serait-ce qu'un seul "Non" (ou pas de réponse) pendant la phase 1, il annonce : "L'accord
      est annulé, personne ne signe !". C'est le **rollback**.

Sur le papier, cela semble garantir l'atomicité.

### Pourquoi le 2PC est un anti-pattern dans les microservices

Malgré son élégance théorique, le 2PC est presque universellement considéré comme une **mauvaise pratique** dans les
architectures de microservices modernes. Voici pourquoi :

1. **Couplage Temporel et Blocage**
   Pendant toute la durée de la transaction (de la phase 1 jusqu'à la décision finale du coordinateur), les ressources
   des services participants sont **verrouillées**. Le `CatalogService` doit verrouiller la ligne du produit dans sa
   table de stock, en attendant la décision du `OrderService`. Si la transaction est longue, ces verrous peuvent
   s'accumuler et paralyser les services, anéantissant leur performance et leur scalabilité.

2. **Le Coordinateur est un SPOF (Single Point of Failure)**
   Le "notaire" (`Transaction Coordinator`) est un élément central. S'il tombe en panne au milieu de la phase 2, après
   avoir dit "Commit" à Alice mais avant d'avoir pu le dire à Bob, le système se retrouve dans un état **incohérent et
   indéterminé**. Alice a signé, mais Bob ne sait pas ce qu'il doit faire. Rétablir la cohérence d'un système après la
   panne d'un coordinateur est un cauchemar opérationnel.

3. **Violation de l'autonomie des services**
   Le 2PC oblige les services à abandonner une partie de leur autonomie à un coordinateur externe. Le `CatalogService`
   ne peut plus décider seul quand valider ses propres transactions ; il doit attendre une autorisation extérieure. Cela
   va à l'encontre de la philosophie même des microservices.

```plantuml
@startuml
skinparam monochrome true
title "Le protocole 2PC - Complexe et Fragile"

participant "Transaction\nCoordinator" as TC
participant "OrderService" as OS
participant "CatalogService" as CS

activate TC
TC -> OS : 1. Prepare
activate OS
OS -> OS : Verrouille la ressource\n(ex: ligne de commande)
OS --> TC : 2. OK
deactivate OS

TC -> CS : 3. Prepare
activate CS
CS -> CS : Verrouille la ressource\n(ex: ligne de stock)
CS --> TC : 4. OK
deactivate CS

alt Tous ont répondu "OK"
    TC -> OS : 5a. Commit
    activate OS
    OS -> OS : Valide la transaction
    OS --> TC : 6a. ACK
    deactivate OS
    
    TC -> CS : 5b. Commit
    activate CS
    CS -> CS : Valide la transaction
    CS --> TC : 6b. ACK
    deactivate CS
else Au moins un a échoué
    TC -> OS : Rollback
    TC -> CS : Rollback
end

note right of CS
  Pendant toute cette durée,
  les ressources dans les
  bases de données sont
  verrouillées, ce qui
  impacte la performance
  et la disponibilité.
end note

@enduml
```

<warning>
**La Loi de CAP**

Le théorème de CAP (aussi appelé théorème de Brewer) stipule qu'un système distribué ne peut garantir simultanément que
deux des trois propriétés suivantes :

* **C**onsistency (Cohérence forte)
* **A**vailability (Disponibilité)
* **P**artition Tolerance (Tolérance au partitionnement réseau)

Dans une architecture microservices, les pannes réseau sont une réalité. La **Tolérance au Partitionnement (P) est donc
non négociable**. Nous devons donc choisir entre la Cohérence forte (C) et la Disponibilité (A).
Le protocole 2PC choisit la **Cohérence (C)** au détriment de la **Disponibilité (A)**.
Les architectures modernes basées sur la cohérence éventuelle choisissent la **Disponibilité (A)** au détriment de la
Cohérence forte (C).
</warning>

### Conclusion : Favoriser la Cohérence Éventuelle

Le message à retenir est simple : dans le monde des microservices, nous devons **abandonner l'idée de cohérence forte et
immédiate** pour les opérations qui traversent les frontières des services.

Nous devons concevoir nos processus métier différemment, en acceptant des périodes de transition et en utilisant des
mécanismes compensatoires. C'est un changement de mentalité majeur par rapport au développement monolithique, mais c'est
la clé pour construire des systèmes qui sont à la fois scalables, disponibles et résilients.

Maintenant que nous savons ce qu'il faut éviter, nous allons explorer en détail le "comment" dans le chapitre suivant,
en plongeant dans le pattern qui rend tout cela possible : l'architecture événementielle.