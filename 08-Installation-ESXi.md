# Installation de VMware ESXi

Le cours présente l’installation de **VMware ESXi 6.5** sur un Dell PowerEdge R730.

## Avant de commencer

Prévoir :

- une clé USB bootable;
- Ventoy ou un support préparé par l’enseignant;
- l’ISO VMware ESXi compatible;
- idéalement l’ISO personnalisée Dell avec les pilotes nécessaires;
- un RAID déjà configuré.

## 1. BIOS

Au démarrage, appuyer sur **F2**.

Vérifier notamment :

- Boot Mode : **UEFI** recommandé ou Legacy BIOS;
- VT-x / Virtualization : **activé**;
- stockage/RAID configuré.

Dans le laboratoire, le serveur devrait être en **RAID 5**.

## 2. Démarrer sur la clé USB

1. Brancher la clé USB contenant l’ISO.
2. Redémarrer le serveur.
3. Appuyer sur **F11** pour ouvrir le Boot Menu.
4. Choisir la clé USB.

## 3. Installer ESXi

Dans l’installateur :

1. accepter le contrat de licence;
2. choisir le disque de destination — le cours indique le disque RAID de **300 Go**;
3. définir le mot de passe du compte **root**;
4. terminer l’installation;
5. redémarrer le serveur.

## 4. Configuration après installation

Dans la console locale **DCUI (Direct Console User Interface)** :

1. configurer une adresse IP statique de gestion;
2. dans le laboratoire, elle suit le modèle `192.168.251.X`;
3. ouvrir ensuite l’adresse IP de l’hôte ESXi dans un navigateur;
4. se connecter avec **root** et le mot de passe défini pendant l’installation.

## Résumé

```text
Configurer RAID
      ↓
Configurer BIOS
      ↓
Boot sur USB/Ventoy
      ↓
Installer ESXi
      ↓
Configurer IP de gestion
      ↓
Connexion à l’interface web ESXi
      ↓
Créer et gérer les VM
```
