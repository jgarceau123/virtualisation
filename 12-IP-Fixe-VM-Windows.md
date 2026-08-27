# Configurer une adresse IP fixe sur une VM Windows

Une adresse IP fixe se configure **dans le système d’exploitation de la VM**, et non directement dans ESXi.

## Étapes

1. Démarrer la VM Windows.
2. Ouvrir **Panneau de configuration → Réseau et Internet → Centre Réseau et partage**.
3. Cliquer sur **Modifier les paramètres de la carte**.
4. Clic droit sur **Ethernet → Propriétés**.
5. Double-cliquer sur **Protocole Internet version 4 (TCP/IPv4)**.
6. Sélectionner **Utiliser l’adresse IP suivante**.
7. Entrer l’adresse IP, le masque de sous-réseau, la passerelle et le serveur DNS.

## Exemple

Si le réseau utilisé est `192.168.1.0/24` :

```text
Adresse IP :       192.168.1.50
Masque :           255.255.255.0
Passerelle :       192.168.1.1
DNS :              192.168.1.1
```

> **Attention :** cet exemple ne doit pas être copié automatiquement. L’adresse doit appartenir au bon sous-réseau et ne doit pas déjà être utilisée par un autre appareil.

## À retenir

- **ESXi** fournit la connexion réseau virtuelle à la VM.
- **Windows dans la VM** reçoit/configure son adresse IP.
- Une **IP fixe** reste la même après un redémarrage.
- Vérifier le réseau, la passerelle et le DNS avant de choisir l’adresse.
