# VMware Tools

## À quoi ça sert ?

VMware Tools améliore les performances, la gestion et la compatibilité entre l’hôte VMware et le système d’exploitation de la machine virtuelle.

## Installation sur une VM Windows

Depuis ESXi ou vSphere :

```text
Clic droit sur la VM
→ Guest OS
→ Install/Upgrade VMware Tools
```

Cela monte l’image ISO de VMware Tools dans le lecteur CD virtuel de la VM.

Dans Windows :

1. ouvrir l’Explorateur de fichiers;
2. ouvrir le lecteur CD virtuel;
3. lancer `setup.exe`;
4. suivre l’assistant d’installation.

## Installation Linux — procédure du cours

Créer un point de montage :

```bash
mkdir /mnt/cdrom
```

Monter le CD :

```bash
mount /dev/cdrom /mnt/cdrom
```

Copier l’archive :

```bash
cp /mnt/cdrom/VMwareTools-*.tar.gz /tmp
```

Puis :

```bash
cd /tmp
tar -xzf VMwareTools-*.tar.gz
cd vmware-tools-distrib
sudo ./vmware-install.pl
```

## À retenir

Après avoir créé une VM et installé son système d’exploitation, penser à installer **VMware Tools**.
