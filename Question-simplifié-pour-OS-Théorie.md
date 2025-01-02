### Guide d’étude : Systèmes d’Exploitation (OS)
---

## **Section 1 : Questions de première année (1 question)**

### **1. Qu’est-ce qu’un inode ?**
- **Définition** : Représentation interne d’un fichier sur disque (pas le pathname).
- **Contient** :
  - Type de fichier, permissions, liens, taille, dernière accès/modification.
  - Table d’adresses des données.
- **Structures associées** :
  - **Incore Inode Table** : Copie en mémoire des inodes.
  - **File Table** : Pointeur vers l’inode et suivi de lecture/écriture.
  - **User File Descriptor Table** : Fichiers ouverts par processus.

### **2. Qu’est-ce que la lecture asynchrone ?**
- Lecture anticipée pour accélérer l’accès aux données.
- **Fonctionnement** :
  - Lecture des blocs anticipés dans un buffer cache.
  - Contrôleur d’interruption gère les lectures asynchrones successives.

### **3. Qu'est ce qu'un processus Zombie ?**
Processus qui c'est achevé mais qui reste dans la table des processus avec son identifiant (PID).
Seul moyen de l'enlevé : Tuer son père (SIGKILL)

### **4. Expliquer les buffers cache et donner les 5 cas pour leurs allocations**
Buffer cache : Espace mémoire géré par le système pour contenir les blocs de données qui sont entrain d'être lu ou traiter.

Un Buffer à 2 partie : 
- Un tableau avec des blocs de données 
- Un Buffer Head qui identifie les buffer 




