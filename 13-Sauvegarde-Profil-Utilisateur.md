# Planifier une sauvegarde d’un profil utilisateur vers un disque externe

Une méthode simple consiste à utiliser **Robocopy** avec le **Planificateur de tâches Windows**.

## Exemple

Profil à sauvegarder :

```text
C:\Users\Jonathan
```

Destination sur le disque externe :

```text
E:\Sauvegardes\Jonathan
```

## 1. Créer le fichier de sauvegarde

Créer un fichier nommé par exemple `sauvegarde.bat` et y mettre :

```bat
robocopy "C:\Users\Jonathan" "E:\Sauvegardes\Jonathan" /E /Z /R:2 /W:5
```

### Signification des options

- `/E` : copie les sous-dossiers, même les dossiers vides.
- `/Z` : permet de reprendre une copie interrompue.
- `/R:2` : réessaie au maximum 2 fois en cas d’erreur.
- `/W:5` : attend 5 secondes entre les tentatives.

## 2. Planifier la sauvegarde

1. Ouvrir **Planificateur de tâches** dans Windows.
2. Cliquer sur **Créer une tâche**.
3. Dans **Déclencheurs**, créer un nouveau déclencheur.
4. Choisir la fréquence désirée, par exemple **tous les jours à 18 h**.
5. Dans **Actions**, choisir **Démarrer un programme**.
6. Sélectionner le fichier `sauvegarde.bat`.
7. Enregistrer la tâche.

## 3. Tester

Avant de compter sur la sauvegarde automatique :

1. Brancher le disque externe.
2. Exécuter manuellement `sauvegarde.bat`.
3. Vérifier que les fichiers apparaissent dans `E:\Sauvegardes\Jonathan`.
4. Vérifier ensuite que la tâche planifiée s’exécute correctement.

> **Important :** le disque externe doit conserver la même lettre de lecteur. Si `E:` devient `F:`, la commande ne trouvera plus la destination.

## À retenir

Cette méthode sauvegarde les **fichiers du profil utilisateur**. Ce n’est pas une image complète du système Windows et elle ne permet pas à elle seule de restaurer complètement le PC.
