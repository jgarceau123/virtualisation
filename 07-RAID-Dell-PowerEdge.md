# RAID — Dell PowerEdge R730

Le cours utilise un **Dell PowerEdge R730/R730xd** avec un contrôleur RAID PERC.

## Pourquoi faire un RAID ?

Le RAID permet de regrouper plusieurs disques physiques afin d’obtenir, selon le niveau choisi, de la tolérance aux pannes, de meilleures performances ou une combinaison des deux.

Dans le laboratoire du cours, la configuration indiquée est **RAID 5**.

## RAID 0

- Minimum : 2 disques.
- Données réparties sur les disques.
- Pas de tolérance aux pannes.
- Si un disque tombe, les données sont perdues.

## RAID 1

- Les données sont copiées sur deux disques.
- Bonne tolérance à la panne d’un disque.
- Une partie importante de la capacité totale sert à la copie.

## RAID 5

- Minimum : 3 disques.
- Données + parité réparties sur les disques.
- Peut tolérer la panne d’un disque.
- C’est le niveau demandé dans la procédure du cours.

## RAID 6

- Utilise une double parité.
- Peut tolérer la panne de deux disques.

## Configuration avec accès physique

1. Démarrer le serveur.
2. Pendant le démarrage du contrôleur PERC, appuyer sur **Ctrl + R**.
3. Ouvrir **Virtual Disk Management**.
4. Au besoin, supprimer les anciens groupes de disques.
5. Sélectionner le contrôleur RAID et appuyer sur **F2**.
6. Choisir **Create New VD**.
7. Choisir **RAID 5** pour le laboratoire.
8. Sélectionner les disques physiques avec la barre d’espace.
9. Créer le disque virtuel destiné au système.

### Taille indiquée dans le cours

Pour le disque système : **300 Go**.

Si le contrôleur demande la valeur en Mo :

```text
307200 Mo
```

Le reste de l’espace peut ensuite servir au stockage des machines virtuelles selon la procédure du laboratoire.

## Initialisation

Pour chaque disque virtuel :

```text
Virtual Disk Management
→ sélectionner le disque
→ F2
→ Initialization
→ Init
→ OK
```

## Attention

La suppression d’un groupe de disques supprime également les données qu’il contient.

## À retenir

```text
Disques physiques
      ↓
Contrôleur PERC
      ↓
RAID 5
      ↓
Disque virtuel (VD)
      ↓
ESXi / stockage des VM
```
