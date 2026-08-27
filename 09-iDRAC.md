# iDRAC — gestion du serveur à distance

iDRAC permet d’accéder au serveur Dell à distance lorsque tu n’as pas directement accès au serveur physique.

## Accéder à iDRAC

1. Ouvrir l’adresse IP iDRAC du serveur dans un navigateur.
2. Se connecter avec les identifiants administrateur.
3. Dans le laboratoire, les adresses suivent le réseau `192.168.251.X`.

## Configurer un RAID avec iDRAC

```text
Storage
→ Virtual Disks
→ contrôleur PERC
→ Create Virtual Disk
```

Ensuite :

1. choisir le niveau RAID;
2. sélectionner les disques physiques;
3. créer le disque virtuel;
4. l’initialiser;
5. vérifier que son état est **Online**.

Le cours mentionne notamment les contrôleurs **PERC H730/H730P** sur les R730.

## Installer ESXi avec iDRAC

### 1. Préparer le média

Préparer l’ISO ESXi ou la clé Ventoy prévue pour le laboratoire.

### 2. Lancer la console virtuelle

Depuis iDRAC, lancer la console virtuelle du serveur. La procédure du cours mentionne l’utilisation de Java et du fichier `viewer.jnlp`.

### 3. Média virtuel

Dans la console :

```text
Virtual Media
→ Connect Virtual Media
```

L’ISO peut être montée comme média virtuel avec **Map Device**.

### 4. Redémarrer

Redémarrer le serveur et choisir le média approprié comme périphérique de démarrage.

### 5. Installation

Dans l’installateur ESXi :

- Entrée pour commencer;
- F11 pour accepter la licence;
- choisir le disque d’installation;
- configurer le clavier;
- définir le mot de passe root;
- F11 pour lancer l’installation.

### 6. Après l’installation

- redémarrer;
- déconnecter le média virtuel pour éviter de recommencer l’installation;
- configurer le réseau ESXi;
- accéder à l’interface web ESXi.

## À retenir

**iDRAC = écran, clavier, démarrage, stockage et administration du serveur à distance.**
