# vSphere, ESXi et vCenter

## La différence en une phrase

- **ESXi** = l’hyperviseur installé directement sur le serveur physique.
- **vCenter Server** = l’outil de gestion centralisée pour plusieurs hôtes ESXi et leurs machines virtuelles.
- **vSphere** = la plateforme VMware globale qui englobe ESXi, vCenter et d’autres fonctions de virtualisation.

## ESXi

ESXi est un hyperviseur **bare-metal**. Il fonctionne directement sur le serveur physique et permet d’héberger plusieurs machines virtuelles.

Il fournit la couche de virtualisation et partage les ressources physiques du serveur entre les VM tout en isolant leurs charges de travail.

## vCenter Server

vCenter sert de centre de contrôle. Il permet notamment de :

- gérer plusieurs hôtes ESXi;
- gérer leurs machines virtuelles;
- surveiller l’infrastructure;
- centraliser les configurations;
- gérer l’allocation des ressources;
- faciliter la migration des VM.

## vSphere

vSphere est le nom de la plateforme complète. Le cours y associe notamment :

- ESXi;
- vCenter Server;
- vSAN;
- vSphere Networking;
- High Availability (HA);
- Fault Tolerance (FT);
- Distributed Resource Scheduler (DRS).

## HA vs FT

### High Availability (HA)
Si un hôte tombe en panne, HA redémarre automatiquement les VM sur un hôte sain.

### Fault Tolerance (FT)
FT maintient une VM secondaire qui reflète la VM primaire afin d’assurer une disponibilité continue si l’hôte principal tombe en panne.

## DRS

**Distributed Resource Scheduler** équilibre dynamiquement les ressources entre plusieurs hôtes ESXi afin d’optimiser les performances.

## vSAN

vSAN regroupe le stockage local de plusieurs serveurs pour créer un stockage partagé défini par logiciel.

## Réseau

vSphere Networking permet de créer et gérer des réseaux virtuels, d’assurer la communication des VM et de configurer notamment des VLAN.

## Schéma mental

```text
vSphere
├── ESXi → fait fonctionner les VM
├── vCenter → administre les hôtes ESXi et les VM
├── vSAN → stockage
├── Networking → réseau virtuel
├── HA / FT → disponibilité
└── DRS → répartition des ressources
```

## À retenir pour l’examen

**ESXi exécute. vCenter gère. vSphere englobe le tout.**
