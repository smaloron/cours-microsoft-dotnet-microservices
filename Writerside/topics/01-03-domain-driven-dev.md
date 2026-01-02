# Principes de Découpage et Domain-Driven Design (DDD)

Nous avons décidé de délaisser notre monolithe pour une architecture microservices. La grande question qui se pose
maintenant est : **où tracer les frontières ?** Comment décider ce qui va dans le `ServiceA` et ce qui appartient au
`ServiceB` ? Un mauvais découpage peut conduire à un "monolithe distribué", qui combine les inconvénients des deux
mondes.

Pour nous guider, nous allons utiliser une boussole conceptuelle puissante : le **Domain-Driven Design (DDD)**.

### L'analogie des départements d'une entreprise

Imaginez une grande entreprise. Elle est organisée en départements : Ventes, Marketing, Logistique, Support Client,
Comptabilité.

* Le département des **Ventes** parle de "prospects", "opportunités", "taux de conversion". Pour eux, un "Client" est
  une entité à qui vendre plus de choses.
* Le département du **Support Client** parle de "tickets", "SLA" (Service-Level Agreement), "temps de résolution". Pour
  eux, un "Client" est une personne qui a besoin d'aide.
* Le département de la **Logistique** parle de "stock", "entrepôt", "itinéraire de livraison". Pour eux, un "Produit"
  est un objet physique avec un poids et des dimensions.

Chaque département a son propre **langage**, ses propres **processus** et ses propres **modèles mentaux**. Ils
collaborent, mais ils sont largement autonomes. Essayer de forcer tout le monde à utiliser un seul et même système
ultra-détaillé serait un cauchemar. Le DDD nous invite à penser à notre logiciel de la même manière.

### Le Bounded Context : Définir les frontières du royaume

Le concept le plus important du DDD pour les microservices est le **Bounded Context** (Contexte Délimité).

Un Bounded Context est une frontière explicite au sein de laquelle un modèle de domaine (les objets, la logique, le
langage) a une signification unique et cohérente. En d'autres termes, c'est le "royaume" d'un département de notre
entreprise.

* Dans le contexte de la **Vente**, un `Product` a un prix, une description marketing, des images attractives.
* Dans le contexte de la **Logistique**, ce même `Product` a un poids, des dimensions, un numéro de SKU et un
  emplacement dans l'entrepôt.

Ce sont deux représentations différentes du *même concept métier*, chacune étant valide et optimisée pour son propre
contexte. **Un Bounded Context correspond très souvent à un microservice.**

```plantuml
@startuml
skinparam monochrome true
skinparam packageStyle rectangle
title "Le concept 'Produit' dans différents Bounded Contexts"

package "Context: Catalogue/Vente" {
  class Product {
    +ProductId
    +Name
    +Description
    +Price
    +ImageUrl
  }
}

package "Context: Inventaire/Logistique" {
  class Product {
    +Sku
    +Weight
    +Dimensions
    +StockLevel
    +WarehouseLocation
  }
}
@enduml
```

<tip>
**Comment identifier les Bounded Contexts ?**
Parlez aux experts métier ! Écoutez le langage qu'ils utilisent. Lorsque le sens d'un mot change ("client", "produit", "commande"), vous avez probablement franchi la frontière d'un Bounded Context.
</tip>

### Les Agrégats : Les gardiens de la cohérence

Maintenant que nous avons nos frontières, comment gérons-nous les données à l'intérieur ?

**L'analogie de la commande en ligne**

Quand vous passez une commande sur un site e-commerce, vous interagissez avec un "panier" ou une "commande". Vous
ajoutez des produits, vous modifiez les quantités, vous définissez une adresse de livraison. Vous ne manipulez jamais
directement une "ligne de commande" toute seule. La commande dans son ensemble est une unité cohérente. Vous ne pouvez
pas avoir une ligne de commande pour un produit qui n'existe pas, et le prix total doit toujours être la somme des
lignes.

Cette "Commande" est un **Agrégat**.

Un agrégat est un groupe d'objets du domaine qui doivent être traités comme une **unité unique pour les modifications de
données**. Il possède :

* Une **Racine d'Agrégat** (Aggregate Root) : C'est le point d'entrée unique pour toutes les modifications de l'agrégat.
  Dans notre exemple, c'est l'objet `Order`.
* Une **Frontière de consistance** : Les règles de gestion (invariants) sont toujours appliquées à l'intérieur de l'
  agrégat. La transaction de base de données ne doit concerner que la mise à jour d'un seul agrégat à la fois.

Le `OrderService` ne modifiera que l'agrégat `Order`. Le `CatalogService` ne modifiera que l'agrégat `Product`. Cela
garantit que chaque service est vraiment autonome.

```plantuml
@startuml
skinparam monochrome true
title "Exemple de l'Agrégat 'Order'"

rectangle "Aggregate: Order" #line.dashed {
  class Order <<Aggregate Root>> {
    +OrderId
    +CustomerId
    +ShippingAddress
    --
    +AddOrderItem()
    +CalculateTotal()
    +SetShippingAddress()
  }

  class OrderItem {
    +ProductId
    +Quantity
    +Price
  }
  
  class Address <<Value Object>> {
     +Street
     +City
     +ZipCode
  }

  Order "1" *-- "1..*" OrderItem
  Order "1" *-- "1" Address
}

note "Toutes les modifications\ndoivent passer par la classe 'Order'." as N1
Order .. N1
@enduml
```

### Entités et Value Objects : Les briques de construction

À l'intérieur de nos agrégats, nous avons deux types d'objets :

* **Entité (Entity) :** Un objet qui a une identité unique et un cycle de vie. Un `Customer` est une entité. Même si son
  nom ou son adresse change, c'est toujours le même client. On l'identifie par son `Id`.
* **Objet Valeur (Value Object) :** Un objet défini par ses attributs, sans identité propre. Une `Address` (rue, ville,
  code postal) est un objet valeur. Si vous changez la rue, ce n'est plus la même adresse, c'est une nouvelle. Ils sont
  immuables.

```c#
// User est une Entité, car son identité (Id) est primordiale.
public class User
{
    public Guid Id { get; private set; } // Identité unique
    public string Name { get; private set; }

    public void ChangeName(string newName)
    {
        // La logique de validation serait ici.
        this.Name = newName;
    }
}

// Money est un Objet Valeur. 10 EUR est défini par "10" et "EUR".
// Il n'a pas d'Id.
public class Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        // La logique de validation serait ici.
        Amount = amount;
        Currency = currency;
    }
}
```

### Exercice 3 : Découper un système de réservation de vols

Imaginez un système de réservation de vols pour une compagnie aérienne. Voici quelques concepts métier : Vol, Avion,
Passager, Réservation, Siège, Paiement, Équipage.

**Votre tâche :**
En utilisant les principes du DDD :

1. Identifiez au moins 3 **Bounded Contexts** potentiels.
2. Pour chaque contexte, décrivez sa responsabilité principale.
3. Pour un de ces contextes, identifiez un **Agrégat** et sa racine.

#### Correction exercice 3 {collapsible="true"}

Voici une proposition de découpage pour le système de réservation de vols.

**1. Identification des Bounded Contexts**

* **Contexte de Vol (Flights Context) :**
    * **Responsabilité :** Gérer tout ce qui concerne les vols et la flotte. La planification des vols, l'assignation
      des avions aux itinéraires, la gestion de la maintenance des avions.
    * **Langage :** Numéro de vol, itinéraire, horaire, type d'avion, statut du vol (à l'heure, retardé).
    * Un `Flight` ici est une entité opérationnelle.

* **Contexte de Réservation (Booking Context) :**
    * **Responsabilité :** Gérer le processus de réservation d'un passager sur un vol. De la recherche d'un vol à la
      confirmation de la réservation.
    * **Langage :** Passager, réservation, siège disponible, tarif, PNR (Passenger Name Record).
    * Ici, un `Flight` est vu comme un produit vendable avec un inventaire de sièges.

* **Contexte de Paiement (Payment Context) :**
    * **Responsabilité :** Gérer toutes les transactions financières. Le traitement des paiements par carte de crédit,
      la facturation, les remboursements.
    * **Langage :** Transaction, montant, devise, statut du paiement (autorisé, capturé, échoué).
    * Une `Booking` est vue comme une simple somme à payer avec une référence.

**2. Identification d'un Agrégat**

Prenons le **Contexte de Réservation (Booking Context)**.

* **Agrégat : `Booking` (Réservation)**
    * **Racine d'Agrégat (Aggregate Root) :** `Booking`
    * **Composants de l'agrégat :**
        * `Booking` (la racine) : contient l'ID de réservation (PNR), l'ID du vol, le statut (provisoire, confirmée,
          annulée).
        * Liste de `Passenger` (entités au sein de l'agrégat) : Nom, prénom, informations de contact.
        * Liste de `SeatAssignment` (objets valeurs ou entités) : Associe un passager à un siège spécifique (ex: 12A).
    * **Règles de consistance (Invariants) :**
        * On ne peut pas assigner deux passagers au même siège.
        * Le nombre de passagers ne peut pas dépasser le nombre de sièges réservés.
        * Une réservation ne peut être confirmée que si le paiement est validé (cela impliquerait une communication avec
          le Payment Context).

**Diagramme de l'agrégat `Booking` :**

```plantuml
@startuml
skinparam monochrome true
title "Agrégat 'Booking' dans le Booking Context"

package "Booking Context" {
    rectangle "Aggregate: Booking" #line.dashed {
      class Booking <<Aggregate Root>> {
        +BookingId (PNR)
        +FlightId
        +Status
        --
        +AddPassenger()
        +AssignSeat()
        +ConfirmBooking()
      }

      class Passenger {
        +PassengerId
        +FirstName
        +LastName
      }
      
      class SeatAssignment {
         +PassengerId
         +SeatNumber
      }

      Booking "1" *-- "1..*" Passenger
      Booking "1" *-- "1..*" SeatAssignment
    }
}
@enduml
```

### Conclusion de ce chapitre

Le Domain-Driven Design n'est pas juste un ensemble de patterns techniques, c'est une philosophie qui place le **métier
au cœur de notre application**. En utilisant les concepts de Bounded Context et d'Agrégat, nous disposons d'un guide
robuste pour découper notre monolithe en microservices cohérents, autonomes et alignés sur la réalité de l'entreprise.

Maintenant que nous avons une stratégie de découpage, il est temps de se méfier des pièges. Dans le prochain chapitre,
nous allons explorer les "anti-patterns", les erreurs classiques à éviter pour ne pas transformer notre rêve de
microservices en cauchemar.