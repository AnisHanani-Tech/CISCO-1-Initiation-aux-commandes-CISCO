# TP 1 : Initiation aux commandes CISCO

Ce dépôt regroupe les manipulations, captures d'écran, la simulation Packet Tracer et la configuration brute réalisées dans le cadre du TP 1 de **Réseaux et protocoles** (IFAG — 2025/2026).

- **Fichier de simulation :** [`TP1.pkt`](TP1.pkt)

## Objectifs

- Découvrir et naviguer entre les différents niveaux de commandes CISCO IOS :
  - Mode utilisateur (`>`)
  - Mode privilégié (`#`, via `enable` ou `en`)
  - Mode configuration globale (`(config)#`, via `configure terminal` ou `conf t`)
- Utiliser les commandes d'aide (`?`) et d'inspection (`show`).
- Configurer les paramètres de base d'un commutateur **Catalyst 2960** (nom d'hôte, mot de passe chiffré `enable secret`, sauvegarde en mémoire NVRAM).
- Gérer l'état et la description des interfaces physiques.
- Attribuer des adresses IP aux postes et à l'interface virtuelle `Vlan 1`, puis valider la connectivité (`ping`) et l'accès distant (`telnet`).

## Arborescence du dépôt

```text
TP1/
├── README.md
├── TP1.pkt
├── configs/
│   └── Switch0.txt
└── images/
    ├── 01-topologie-console.png
    ├── 02-modes-et-show.png
    ├── 03-show-flash.png
    ├── 04-hostname-mot-de-passe.png
    ├── 05-secret-et-copy.png
    ├── 06-interface-fa0-3-up.png
    ├── 07-topologie-ip-vlan1.png
    └── 08-test-ping-telnet.png
```

## Configuration brute de l'équipement

- **Commutateur (`Switch0` / `Hanani`) :** [`configs/Switch0.txt`](configs/Switch0.txt)

## Plan d'adressage IP

| Équipement / Interface | Adresse IP | Masque de sous-réseau | Remarques |
| :--- | :--- | :--- | :--- |
| `PC1` (`FastEthernet0`) | `10.10.10.1` | `255.0.0.0` | Poste client connecté au switch |
| `PC2` (`FastEthernet0`) | `10.10.10.2` | `255.0.0.0` | Poste client connecté au switch |
| `Switch0` (`Vlan 1`) | `10.10.10.100` | `255.0.0.0` | Interface de gestion (`no shutdown`) |

## Déroulement des manipulations

### Manipulation 0 : Mise en place du montage
Connexion de `PC0` au port console du commutateur `2960-24TT` (`Switch0`) à l'aide d'un câble console bleu, puis ouverture du terminal série (`9600` bauds, `8N1`).

![Topologie console](images/01-topologie-console.png)

### Manipulation 1 : Familiarisation avec la commande `show`
Exploration des commandes disponibles avec `?`, passage en mode privilégié avec `enable`, consultation de la configuration active (`show running-config`) et vérification de l'image IOS présente dans la mémoire flash (`show flash:`).

![Modes et commandes show](images/02-modes-et-show.png)

![Mémoire flash IOS](images/03-show-flash.png)

### Manipulation 2 : Configuration de base
Passage en mode configuration globale (`conf t`), définition du nom de l'équipement (`hostname`) et mise en place de la sécurité d'accès au mode privilégié (`enable password` puis remplacement par `enable secret` pour le chiffrement).

![Nom d'hôte et mot de passe](images/04-hostname-mot-de-passe.png)

### Manipulation 3 : Sauvegarde avec `copy`
Vérification de l'absence de `startup-config` avant sauvegarde, puis copie de la configuration active vers la configuration de démarrage avec `copy running-config startup-config`.

![Enable secret et copy](images/05-secret-et-copy.png)

### Manipulation 4 : Gestion des interfaces
Raccordement d'un poste via un câble droit (`Copper Straight-Through`), contrôle de l'état de l'interface (`up/up`), tests d'arrêt/relance (`shutdown` / `no shutdown`) et ajout d'une description (`description`).

![Interface FastEthernet0/3 active](images/06-interface-fa0-3-up.png)

### Manipulation 5 : Attribution d'une adresse IP et tests réseau
Configuration IP statique sur `PC1` (`10.10.10.1/8`) et `PC2` (`10.10.10.2/8`), configuration de `Vlan 1` (`10.10.10.100/8`) sur le switch, configuration des lignes `vty` (`line vty 0 15`) pour Telnet, puis validation par `ping` et `telnet`.

![Configuration Vlan 1](images/07-topologie-ip-vlan1.png)

![Tests ping et telnet](images/08-test-ping-telnet.png)