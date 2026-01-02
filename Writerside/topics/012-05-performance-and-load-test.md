# Tests de Performance et de Charge

Jusqu'à présent, nos tests (unitaires, intégration, contrat) ont répondu à une question fondamentale : "Est-ce que le
système **fonctionne correctement** ?". Ils valident la **correction fonctionnelle** de notre application. Mais il y a
une autre question, tout aussi cruciale pour le succès d'un produit : "Est-ce que le système **fonctionne bien sous
pression** ?".

Un service qui répond parfaitement à un utilisateur mais qui s'effondre lamentablement dès que dix utilisateurs se
connectent en même temps est un échec en production. Les **tests de performance** sont la discipline qui nous permet de
répondre à cette question avant que nos utilisateurs ne le fassent à notre place.

### L'analogie du pont suspendu

Imaginez que vous êtes un ingénieur civil qui vient de construire un nouveau pont.

* **Les tests fonctionnels :** Vous traversez le pont à pied. Vous faites rouler une voiture dessus. Elle passe. Le
  pont "fonctionne". Vous avez validé qu'il remplit sa fonction de base.
* **Les tests de performance et de charge :** Maintenant, vous faites venir des dizaines de camions de 40 tonnes et vous
  les faites rouler sur le pont en même temps. Vous placez des capteurs partout.
    * **Test de charge (Load Test) :** Vous simulez le trafic normal attendu aux heures de pointe. Vous mesurez comment
      le pont se comporte : fléchit-il légèrement ? Y a-t-il des vibrations ? C'est pour vérifier que le système
      fonctionne bien sous une charge **attendue**.
    * **Test de stress (Stress Test) :** Vous continuez à ajouter des camions, bien au-delà de la capacité prévue. Vous
      ne cherchez plus à savoir s'il fonctionne bien, mais **à quel moment il casse**. Où est le point de rupture ?
      Est-ce qu'une poutre cède en premier ? Les fondations ? C'est pour identifier le maillon le plus faible de votre
      système.
    * **Test d'endurance (Soak Test) :** Vous laissez le trafic normal des heures de pointe sur le pont pendant 24
      heures d'affilée. Vous vérifiez s'il n'y a pas de dégradation progressive, comme des boulons qui se desserrent
      lentement (l'équivalent d'une **fuite de mémoire** dans une application).

### Pourquoi est-ce crucial pour les Microservices ?

Dans une architecture monolithique, le goulot d'étranglement est souvent plus facile à trouver. Dans une architecture
microservices, la performance est une chaîne. Un seul service lent peut ralentir tout un processus métier.

* **Identifier les goulots d'étranglement :** Est-ce le `OrderService` qui est lent, ou est-ce que c'est le
  `CatalogService` qu'il appelle qui met du temps à répondre ? Les tests de charge, combinés à nos outils
  d'observabilité (traces et métriques), nous permettent de répondre à cette question.
* **Dimensionner les services (Sizing) :** Combien d'instances de chaque service avons-nous besoin pour gérer le trafic
  attendu ? Combien de CPU et de mémoire devons-nous allouer à chaque conteneur ? Les tests de charge sont essentiels
  pour prendre ces décisions.
* **Valider la résilience :** C'est le test ultime pour nos politiques Polly ! Est-ce que le Circuit Breaker s'ouvre
  bien lorsque nous surchargeons un service en aval ?
* **Prévenir les régressions de performance :** On peut intégrer des tests de performance dans nos pipelines de CI/CD
  pour vérifier qu'un nouveau changement de code n'a pas dégradé les performances de manière significative.

### Les Outils du Testeur de Performance

Il existe de nombreux outils pour simuler une charge. Ils fonctionnent tous sur le même principe : générer un grand
nombre d'**utilisateurs virtuels (Virtual Users - VUs)** qui exécutent des scénarios de requêtes HTTP contre vos APIs.

* **k6 :** Un outil open-source moderne, écrit en Go, très performant. Les scénarios de test sont écrits en **JavaScript
  **. Il est très populaire pour son approche "developer-friendly" et sa facilité d'intégration dans les pipelines de
  CI/CD.
* **JMeter :** Un outil open-source très mature, écrit en Java, avec une interface graphique. C'est un "classique" très
  puissant mais qui peut être plus complexe à prendre en main.
* **Gatling :** Un autre outil performant, qui utilise Scala pour définir les scénarios de test.
* **Locust :** Permet d'écrire les scénarios de test en **Python**.

Nous allons nous concentrer sur **k6** pour sa simplicité et sa modernité.

### Exemple : Un Scénario de Test de Charge simple avec k6

<procedure title="Écrire et lancer un test de charge avec k6">

1. **Installez k6**
   Suivez les instructions sur le site officiel [k6.io](https://k6.io/docs/getting-started/installation/) pour votre
   système d'exploitation.

2. **Écrivez le scénario de test**
   Créez un fichier `test-charge.js` à la racine de votre projet.

   ```javascript
   import http from 'k6/http';
   import { check, sleep } from 'k6';
   
   // Options du test : définit le profil de charge
   export const options = {
     stages: [
       // Monte progressivement à 100 utilisateurs virtuels en 30 secondes
       { duration: '30s', target: 100 },
       // Reste à 100 utilisateurs pendant 1 minute (charge de pointe)
       { duration: '1m', target: 100 },
       // Redescend à 0 utilisateur en 10 secondes
       { duration: '10s', target: 0 },
     ],
     thresholds: {
       // Définit des critères de succès/échec
       // 95% des requêtes doivent répondre en moins de 800ms
       'http_req_duration': ['p(95)<800'], 
       // Moins de 1% des requêtes doivent être en erreur
       'http_req_failed': ['rate<0.01'], 
     },
   };
   
   // La fonction exécutée en boucle par chaque utilisateur virtuel
   export default function () {
     // Scénario : un utilisateur consulte le catalogue
     const res = http.get('http://localhost:5000/catalog/products');
     
     // Vérifie que la requête a réussi
     check(res, { 'status was 200': (r) => r.status == 200 });
     
     // Petite pause pour simuler le temps de réflexion d'un utilisateur
     sleep(1); 
   }
   ```

3. **Lancez votre application**
   Assurez-vous que tout votre écosystème est lancé (par exemple avec `docker-compose up`).

4. **Exécutez le test de charge**
   Ouvrez un terminal à l'endroit où se trouve votre script et lancez :
   ```bash
   k6 run test-charge.js
   ```

</procedure>

k6 va alors exécuter le scénario et vous afficher un résumé détaillé à la fin, vous indiquant les temps de réponse (
moyen, p95, max), le nombre de requêtes par seconde, le taux d'erreur, et si vos seuils de qualité (`thresholds`) ont
été respectés.

Pendant que le test tourne, c'est le moment idéal pour regarder vos tableaux de bord **Prometheus** et **Grafana**. Vous
verrez l'utilisation du CPU et de la mémoire de vos conteneurs augmenter, ainsi que la latence des requêtes. C'est en
corrélant les résultats de k6 avec les métriques de votre système que vous trouverez les goulots d'étranglement.

### Exercice : Concevoir un scénario plus complexe

Vous devez concevoir un scénario de test de charge plus réaliste pour votre application e-commerce. Le parcours
utilisateur typique est :

1. L'utilisateur consulte la liste des produits.
2. Il attend entre 2 et 5 secondes.
3. Il consulte le détail d'un produit spécifique (le premier de la liste, par exemple).
4. Il attend entre 5 et 10 secondes.
5. 5% des utilisateurs décident de créer une commande pour ce produit.

**Votre tâche :**
Décrivez (en pseudo-code ou en français) comment vous structureriez le script k6 pour simuler ce scénario. Vous n'avez
pas besoin de l'écrire en entier, mais mentionnez les étapes clés.

#### Correction exercice {collapsible="true"}

Voici la structure logique du script k6 :

1. **Fonction `setup()` (optionnelle mais propre) :**
    * Faire un appel à l'API d'identité pour obtenir un jeton JWT de test.
    * Retourner ce jeton pour qu'il soit disponible pour les utilisateurs virtuels.

2. **Fonction `export default function (data)` :**
    * **Étape 1 : Consulter la liste des produits**
        * `const productListRes = http.get('http://.../catalog/products');`
        * `check(productListRes, ...);`
        * Extraire l'ID du premier produit de la réponse JSON : `const productId = productListRes.json()[0].id;`

    * **Étape 2 : Pause**
        * `sleep(Math.random() * 3 + 2); // Pause aléatoire entre 2s et 5s`

    * **Étape 3 : Consulter le détail du produit**
        * `const productDetailRes = http.get(`http://.../catalog/products/${productId}`);`
        * `check(productDetailRes, ...);`

    * **Étape 4 : Pause**
        * `sleep(Math.random() * 5 + 5); // Pause aléatoire entre 5s et 10s`

    * **Étape 5 : Créer une commande (pour 5% des VUs)**
        * `if (__VU % 20 === 0) { // Condition simple pour simuler 1/20 = 5%`
            * Définir le corps de la requête `POST /orders/orders` : `const payload = JSON.stringify({ ... });`
            * Définir les en-têtes, notamment l'en-tête d'autorisation avec le jeton JWT :
              `const params = { headers: { 'Authorization': `Bearer ${data.token}` } };`
            * `const orderRes = http.post('http://.../orders/orders', payload, params);`
            * `check(orderRes, ...);`
        * `}`

Ce scénario est beaucoup plus réaliste car il simule le comportement d'un vrai utilisateur et teste plusieurs endpoints
dans un ordre logique.

### Conclusion de ce chapitre

Les tests de performance ne sont pas un luxe réservé aux "experts de la performance". Ce sont des outils essentiels que
tout développeur de systèmes distribués devrait savoir utiliser. Ils sont le seul moyen de valider objectivement le
comportement de votre application sous pression, d'identifier les goulots d'étranglement et de dimensionner correctement
votre infrastructure. Des outils comme k6 rendent ces tests accessibles et intégrables dans votre routine de
développement, vous permettant de construire des services qui sont non seulement corrects, mais aussi rapides et
scalables.