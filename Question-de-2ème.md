### Synthèse simplifiée - **Les sémaphores et leurs primitives**

Un **sémaphore** est un outil utilisé pour permettre à plusieurs processus de se **synchroniser** et éviter les conflits lors de l'accès à des ressources partagées.

#### **Caractéristiques principales d’un sémaphore :**
1. **Valeur** : Un nombre toujours supérieur ou égal à zéro (≥ 0), qui représente la disponibilité de la ressource.
2. **Dernier processus** : Identifiant (*process ID*) du dernier processus ayant manipulé le sémaphore.
3. **File d’attente des processus :**
   - Nombre de processus en attente que la valeur du sémaphore **augmente**.
   - Nombre de processus en attente que la valeur du sémaphore atteigne **0**.

#### **Les primitives associées (fonctions pour manipuler un sémaphore) :**
1. **`wait`** :
   - Si la valeur du sémaphore est ≤ 0, le processus **dort** (*sleep*) en attendant qu’elle augmente.
   - Si la valeur est > 0, elle est **décrémentée** et le processus continue son exécution.

2. **`signal`** :
   - La valeur du sémaphore est **augmentée**.
   - Les processus en attente sont réveillés si nécessaire.

#### **Propriétés importantes :**
- Les primitives **`wait`** et **`signal`** sont **atomiques** : elles sont effectuées en entier ou pas du tout, sans interruption possible. Cela garantit qu’aucun conflit ne survient pendant leur exécution.

#### **Appels système pour utiliser les sémaphores :**
1. **`semget`** : Créer ou obtenir un sémaphore.
2. **`semop`** : Effectuer une opération sur le sémaphore (comme `wait` ou `signal`).
3. **`semctl`** : Contrôler ou interroger l’état du sémaphore.

### **Exemple d’utilisation :**
- **Problème à résoudre :** Deux processus veulent accéder à une imprimante partagée.
  - Lorsqu’un processus commence à utiliser l’imprimante, il exécute un `wait`, réduisant la valeur du sémaphore.
  - L’autre processus doit attendre que le premier termine et exécute un `signal` pour libérer l’accès.


## Synthèse simplifiée - Variables propres, partagées et locales

Lorsqu’on parle de **variables** dans le contexte des processus, leur classification dépend de leur accessibilité et de leur utilisation.

---

### 1. Variable propre
- **Définition** : Une variable propre appartient à un processus spécifique. 
- **Utilisation** :
  - Le processus propriétaire est le seul à pouvoir **écrire** (modifier) cette variable.
  - Cependant, **tous les autres processus peuvent la lire**.
- **Exemple** : Une variable contenant l’état d’un processus que les autres peuvent consulter sans pouvoir la modifier.

---

### 2. Variable partagée (public)
- **Définition** : Une variable accessible par tous les processus, à la fois pour la lecture et l’écriture.
- **Utilisation** :
  - Utile pour les communications ou les synchronisations entre plusieurs processus.
  - Doit être manipulée avec précaution (ex. utilisation de sémaphores ou mutex) pour éviter des conflits ou des incohérences.
- **Exemple** : Un compteur global utilisé par plusieurs processus pour suivre le nombre total de tâches effectuées.

---

### 3. Variable locale (private)
- **Définition** : Une variable locale est complètement **privée** à un processus.
- **Utilisation** :
  - Le processus propriétaire est le seul à pouvoir **lire** et **écrire** sur cette variable.
  - Elle n’est pas accessible aux autres processus.
- **Exemple** : Une variable temporaire pour stocker un résultat intermédiaire dans un calcul.

---

## Résumé des différences

| Type de variable     | Lecture par d'autres processus | Écriture par d'autres processus | Exemples courants               |
|-----------------------|--------------------------------|----------------------------------|----------------------------------|
| **Propre**           | Oui                           | Non                             | État interne lisible            |
| **Partagée (public)**| Oui                           | Oui                             | Compteurs globaux, buffers      |
| **Locale (private)** | Non                           | Non                             | Variables temporaires privées   |


```markdown
## Synthèse simplifiée - Contraintes de Dekker et Dijkstra

Les contraintes de **Dekker** et **Dijkstra** concernent la gestion de l’accès aux sections critiques, c’est-à-dire des zones partagées par plusieurs processus, en assurant la synchronisation et la sécurité.

---

### 1. Contraintes de Dijkstra
- **Un seul processus à la fois en section critique** : 
  - Un maximum d’un processus peut être dans une section critique à un instant donné.
- **Égalité des processus** : 
  - Aucun processus n’est prioritaire par rapport à un autre.

---

### 2. Contraintes de Dekker
- **Sécurité et concurrence sur des machines simples** :
  - Les algorithmes doivent fonctionner sur une machine standard (monoprocesseur).
- **Indépendance des vitesses des processus** :
  - Il n’est pas supposé qu’un processus est plus rapide qu’un autre.

---

### 3. Contraintes communes (Dekker et Dijkstra)
- **Atteignabilité de la section critique** :
  - La section critique doit toujours pouvoir être atteinte par un processus.
  - Si plusieurs processus attendent pour entrer dans une section critique, mais qu’aucun n’y parvient, cela conduit à un **blocage total (Deadlock)**.
- **Gestion interne des conflits** :
  - Aucun mécanisme extérieur (comme une intervention manuelle ou externe) ne doit être nécessaire pour débloquer la situation.
  - Les **protocoles d’entrée et de sortie** doivent résoudre les problèmes de synchronisation.

---

### Résumé des principes clés
| Principe                        | Dijkstra                                   | Dekker                                    |
|---------------------------------|-------------------------------------------|------------------------------------------|
| Un seul processus en critique   | Oui                                       | Oui                                      |
| Priorité entre processus        | Aucun processus prioritaire               | Aucun processus prioritaire              |
| Fonctionne sur machine basique  | Non spécifié                              | Oui                                      |
| Indépendance des vitesses       | Non spécifié                              | Oui                                      |
| Deadlock évité                  | Par les protocoles d’entrée et sortie     | Par les protocoles d’entrée et sortie    |
```


## Synthèse simplifiée - Algorithme de la boulangerie (Lamport)

L’**algorithme de la boulangerie** de Lamport propose une solution d’exclusion mutuelle pour plusieurs processus, inspirée du système de numéro de passage dans un magasin. Il garantit qu’un seul processus accède à une ressource partagée à la fois, tout en évitant la famine.

---

### Fonctionnement de l'algorithme
1. **Variables utilisées :**
   - **`numéro`** : Tableau contenant le **numéro de passage** de chaque processus.
   - **`choix`** : Tableau booléen indiquant si un processus est en train de **prendre un numéro**.

2. **Principe de base :**
   - Lorsqu’un processus souhaite entrer en section critique :
     1. Il obtient un **numéro** basé sur le numéro le plus élevé déjà attribué (+1).
     2. Il compare son numéro à ceux des autres processus.
   - **Règle de priorité :**
     - Le processus avec le plus **petit numéro** entre en premier.
     - En cas d’égalité des numéros, on compare les **PID** (identifiants des processus), et le plus petit PID est prioritaire.

3. **Comparaison des numéros :**
   - Chaque processus vérifie les numéros des autres avant d’entrer en section critique :
     ```pseudo
     while (numéro[j] < numéro[i] ou (numéro[j] == numéro[i] et PID[j] < PID[i])) { attendre }
     ```

---

### Avantages
- **Évite la famine** : Tous les processus finiront par accéder à la ressource.
- **Priorité équitable** : L’utilisation des numéros et PID garantit une gestion juste des accès.

---

### Défauts de l’algorithme
1. **Problème d’atomicité :**
   - L’attribution des numéros (`numéro[i] = numéro[i-1] + 1`) n’est **pas atomique**, ce qui peut conduire à des conflits où deux processus obtiennent le même numéro.

2. **Attente active :**
   - L’algorithme utilise des boucles `while` pour faire patienter les processus, ce qui consomme des ressources CPU inutilement.

3. **Comparaison répétée :**
   - Les processus passent du temps à vérifier en boucle les conditions, ce qui n’est pas optimal.

---

### Types d'attente
- **Attente active :** Le processus teste en boucle une condition (`while`), ce qui gaspille des ressources.
- **Attente passive :** Une alternative serait de faire dormir (`sleep`) le processus jusqu’à ce que la condition soit remplie.

---

### Résumé des points clés
| **Aspect**                | **Description**                                                                 |
|---------------------------|---------------------------------------------------------------------------------|
| **Principe**              | Chaque processus obtient un numéro et le plus petit numéro a la priorité.      |
| **Règle en cas d’égalité**| Comparaison des PID pour décider de la priorité.                                |
| **Avantage principal**    | Assure l’exclusion mutuelle et empêche la famine.                               |
| **Principal défaut**      | Utilisation d’attente active (peu efficace).                                    |
| **Problème d’atomicité**  | L’attribution des numéros peut entraîner des conflits.                          |



## Synthèse simplifiée - Algorithme Concurrent Reading While Writing (CRWW) (Lamport)

L’algorithme **CRWW** (Concurrent Reading While Writing) traite le problème des lectures concurrentes avec des écritures, en permettant aux lecteurs de détecter si une écriture s’est produite pendant leur lecture. Il garantit la cohérence des données en cas de conflit.

---

### Fonctionnement général
- Lorsqu’un **lecteur** lit des données, il doit s’assurer qu’aucune écriture ne modifie les données pendant sa lecture.
- Le mécanisme repose sur un **“switch”** (interrupteur binaire) pour détecter les écritures en cours ou terminées.

---

### Principe de l'interrupteur (switch)
1. **Rôle du switch** : 
   - Le **rédacteur** (writer) change l’état du switch (de 0 à 1 ou de 1 à 0) à chaque écriture.
   - Le **lecteur** vérifie l’état du switch avant et après sa lecture.
   
2. **Cas possibles :**
   - **Avant lecture :** Le switch est à `0`.
   - **Après lecture :** Si le switch est à `1`, cela signifie qu’une écriture a eu lieu pendant la lecture.

---

### Résolution des conflits
- **Lecteur** : Si une écriture a eu lieu pendant la lecture, le lecteur doit **recommencer** sa lecture pour garantir des données cohérentes.
- **Rédacteur** : L’écriture s’exécute normalement en modifiant les valeurs des données et le switch.

---

### Ajout de variables pour gestion avancée
1. **Tableau `Lect` (par lecteur)** :
   - Variable propre aux lecteurs pour détecter les lectures en cours.
   
2. **Tableau `Ecr` (par rédacteur)** :
   - Variable propre aux rédacteurs pour détecter les écritures en cours.

---

### Les 3 cas à gérer
1. **Test du booléen avant et après lecture :**
   - Les lecteurs vérifient si le rédacteur est en train d’écrire (`rflag=true`) avant et après leur lecture.
   - Si une écriture chevauche partiellement la lecture, le lecteur recommence.

2. **Inversion du switch :**
   - Le rédacteur inverse l’état du switch à chaque écriture.
   - Le lecteur détecte si une écriture s’est entièrement déroulée pendant sa lecture.

3. **Variables spécifiques (`lect[i]` et `ecr[i]`) :**
   - Chaque lecteur utilise `lect[i]`, et chaque rédacteur utilise `ecr[i]`.
   - Si deux ou plusieurs écritures (ou un nombre pair d’écritures) se déroulent pendant une lecture, le lecteur recommence.

---

### Avantages
- **Pas de famine pour les lecteurs** : Les lecteurs peuvent toujours recommencer leur lecture si nécessaire.
- **Cohérence des données** : Les lecteurs s’assurent que les données qu’ils lisent ne sont pas affectées par des écritures concurrentes.

---

### Limites
- **Attente active :** Les lecteurs doivent surveiller en permanence les conditions (tests de switch ou variables), ce qui consomme des ressources.
- **Relectures fréquentes :** En cas de nombreuses écritures, les lecteurs peuvent être contraints de recommencer leur lecture plusieurs fois.

---

### Résumé des points clés
| **Aspect**                 | **Description**                                                               |
|----------------------------|-------------------------------------------------------------------------------|
| **Switch**                 | Indique si une écriture a eu lieu (inversé par le rédacteur après chaque écriture). |
| **Conflit détecté**         | Si une écriture chevauche une lecture, le lecteur recommence.                |
| **3 cas de gestion**       | Booléen, switch inversé, variables spécifiques `lect[i]` et `ecr[i]`.         |
| **Avantage principal**     | Garantit la cohérence sans famine pour les lecteurs.                         |
| **Limitation principale**  | Attente active et nécessité de relectures en cas de nombreuses écritures.     |


## Synthèse simplifiée - Algorithme de Morris

L’algorithme de **Morris** est une méthode permettant de gérer l’accès des processus à une **section critique**, en utilisant un système de portes et de zones intermédiaires pour organiser leur passage.

---

### Fonctionnement général
1. **Porte "A" :** 
   - Les processus qui veulent entrer en section critique doivent d'abord passer par cette porte.
   - Ils sont comptabilisés via un **compteur de processus (`na`)**.

2. **Zone intermédiaire ("SAS") :**
   - Après avoir passé la porte "A", les processus se trouvent dans une zone intermédiaire appelée **SAS**, située entre les portes "A" et "M".

3. **Porte "M" :**
   - Avant d'entrer en section critique, les processus passent par une deuxième porte, "M".
   - Ici, ils sont à nouveau comptabilisés via un **compteur de processus (`nm`)**.

4. **Fermeture de la porte "A" :**
   - Lorsque la porte "A" est vide (**`na = 0`**), elle se ferme pour empêcher d'autres processus d'entrer tant que la zone SAS n’est pas vide.

5. **Accès à la section critique :**
   - Les processus passent dans la section critique **un par un**, selon un mécanisme de **schedulling**.

---

### Principes clés
- **Contrôle des entrées :**
  - Les processus doivent attendre que la zone SAS soit vide avant de pouvoir passer la porte "A".
- **Comptage des processus :**
  - Les compteurs `na` et `nm` permettent de suivre les processus dans chaque étape.

---

### Faiblesses de l'algorithme
1. **FIFO non garanti :**
   - Bien que le passage entre les portes se fasse en **FIFO**, l’ordre d’arrivée devant la section critique n’est pas forcément respecté.

2. **Risque de famine :**
   - Un processus rapide pourrait entrer en section critique, revenir, et se replacer dans la file avant que d'autres processus aient eu la chance de passer.

---

### Résumé des étapes
1. Un processus arrive devant la porte **"A"** et est comptabilisé dans `na`.
2. Il entre dans la zone intermédiaire **SAS**.
3. Une fois dans le SAS, il passe la porte **"M"** et est comptabilisé dans `nm`.
4. Le processus accède ensuite à la **section critique**.
5. La porte "A" se ferme lorsque le SAS est vide (`na = 0`).
6. Les nouveaux processus doivent attendre que le SAS se vide avant de commencer.

---

### Avantages
- Organise l'accès à la section critique en plusieurs étapes pour éviter les conflits.
- Gère efficacement le flux des processus.

---

### Limites
| **Faiblesse**              | **Description**                                                                |
|-----------------------------|--------------------------------------------------------------------------------|
| **FIFO non garanti**        | L’ordre d’entrée en section critique peut ne pas respecter celui d’arrivée.    |
| **Risque de famine**        | Un processus rapide peut monopoliser l’accès à la section critique.            |

---

### Schéma simplifié
| **Élément**    | **Description**                     |
|----------------|-------------------------------------|
| **Porte "A"**  | Comptabilise les processus dans `na`. |
| **SAS**        | Zone intermédiaire entre "A" et "M". |
| **Porte "M"**  | Comptabilise les processus dans `nm`. |
| **Section critique** | Zone d’accès unique pour un processus à la fois. |



## Synthèse simplifiée - Algorithme de Courtois

L’**algorithme de Courtois** est une méthode pour synchroniser l’accès aux ressources partagées entre **lecteurs** et **rédacteurs**. Il permet à plusieurs lecteurs de lire simultanément, mais garantit qu’un seul rédacteur puisse écrire à la fois. 

---

### Fonctionnement général
- **Principe clé :** On ne peut **pas lire et écrire en même temps.**
- **Rédacteur unique :** Les rédacteurs accèdent à la ressource un par un.
- **Lecteurs multiples :** Plusieurs lecteurs peuvent accéder à la ressource en même temps.

---

### Rédacteur
1. Le rédacteur tente de fermer la porte via `wait(mutlex)` :
   - S’il passe, cela signifie qu’aucun autre rédacteur ou lecteur n’est en train d’accéder à la ressource. 
   - Les rédacteurs suivants sont bloqués jusqu’à ce que le rédacteur actuel effectue un `signal(mutlex)`.
2. S’il est bloqué, il doit attendre qu’un autre rédacteur ou le dernier lecteur libère la porte.

---

### Lecteur
1. Si c’est le **premier lecteur** :
   - Il vérifie qu’il n’y a pas de rédacteur actif via `wait(mutlex)`.
   - Si un rédacteur est actif, il attend que celui-ci effectue un `signal(mutlex)`.

2. Si d’autres lecteurs sont déjà en train de lire :
   - Le lecteur peut accéder directement à la ressource sans bloquer.

3. Après avoir terminé sa lecture :
   - Le lecteur décrémente un compteur (`nblect--`).
   - Si c’est le **dernier lecteur** (`nblect == 0`), il libère la porte pour permettre aux rédacteurs d’accéder à la ressource.

---

### Défaut de l’algorithme de Courtois
- **Famine pour les rédacteurs :**
  - S’il y a un grand nombre de lecteurs, ils peuvent continuer à se succéder en bloquant l’accès aux rédacteurs.
  - Un rédacteur peut attendre longtemps avant de pouvoir écrire, bien que la famine ne soit pas permanente.

---

### Résumé des comportements
| **Action**         | **Condition**                     | **Conséquence**                                                                           |
|--------------------|-----------------------------------|-----------------------------------------------------------------------------------------|
| **Rédacteur entre**| Aucun lecteur ou rédacteur actif  | Passe et bloque l’accès pour d’autres rédacteurs ou lecteurs jusqu’à `signal(mutlex)`.  |
| **Lecteur entre**  | Premier lecteur (`nblect == 0`)   | Vérifie qu’aucun rédacteur actif avant de commencer.                                    |
| **Lecteur sort**   | Dernier lecteur (`nblect == 0`)   | Libère la porte pour permettre aux rédacteurs d’accéder à la ressource.                |

---

### Limites
| **Problème**       | **Description**                                                                 |
|--------------------|---------------------------------------------------------------------------------|
| **Famine des rédacteurs** | Une succession de lecteurs peut bloquer les rédacteurs pendant une longue période. |

---

### Schéma simplifié
1. **Rédacteurs :**
   - Attend que la porte `mutlex` soit libre pour écrire.
2. **Lecteurs :**
   - Le premier lecteur vérifie qu’aucun rédacteur n’écrit avant d’entrer.
   - Les lecteurs se succèdent tant que le dernier ne libère pas la porte.


