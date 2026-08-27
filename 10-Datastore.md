# Datastore et fichiers ISO dans ESXi

## C’est quoi un datastore ?

Un **datastore** est un espace de stockage utilisé par VMware ESXi.

Il peut notamment contenir :

- les fichiers des machines virtuelles;
- des modèles;
- des images ISO.

## Téléverser un ISO

1. Ouvrir l’interface web de l’hôte ESXi.
2. Aller dans **Stockage**.
3. Sélectionner le datastore, par exemple `datastore1`.
4. Ouvrir **Parcourir la banque de données / Datastore Browser**.
5. Facultatif : créer un dossier `ISOs`.
6. Cliquer sur **Téléverser / Upload**.
7. Choisir l’ISO sur l’ordinateur.
8. Attendre la fin du transfert.

## Attacher l’ISO à une VM

1. Aller dans **Machines virtuelles**.
2. Sélectionner la VM.
3. Ouvrir **Modifier les paramètres / Edit Settings**.
4. Trouver le lecteur **CD/DVD**.
5. Choisir **Fichier ISO banque de données**.
6. Parcourir le datastore et choisir l’ISO.
7. Cocher **Connecter**.
8. Enregistrer avec **OK**.

L’ISO fonctionne alors comme un CD/DVD inséré dans la machine virtuelle.

## Créer un datastore VMFS local

```text
Stockage
→ Créer une banque de données
→ Créer une banque de données VMFS
```

Puis :

1. donner un nom au datastore;
2. sélectionner un disque physique disponible;
3. choisir la version VMFS — le cours recommande **VMFS 6**;
4. utiliser tout l’espace ou définir une taille;
5. terminer la création.

## Datastore réseau NFS

Le cours indique :

```text
Stockage
→ Ajouter une banque de données
→ Montage d’un volume NFS
```

Il faut ensuite fournir :

- le nom du datastore;
- l’adresse IP du serveur NFS;
- le chemin d’export NFS.

## Datastore iSCSI

1. Aller dans **Stockage > Adaptateurs**.
2. Activer l’adaptateur iSCSI logiciel.
3. Ajouter une cible dynamique avec l’adresse IP du serveur iSCSI.
4. Une fois le LUN détecté, créer un datastore VMFS dessus.

## Remonter un datastore démonté

```text
Stockage
→ Banques de données
→ clic droit sur le datastore
→ Monter la banque de données
```

## Schéma mental

```text
ESXi
 └── Datastore
      ├── VM 1
      ├── VM 2
      ├── modèles
      └── ISOs
           ├── Windows.iso
           └── Linux.iso
```
