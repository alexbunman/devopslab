# Architecture hybride du labo (version 2)

24 novembre 2026 · alex · remplace l'architecture cible de la [feuille de route](feuille-de-route.md) du 5 novembre

Schémas interactifs : [Whiteboard « Labo DevOps hybride »](https://claude.ai/artifact/UvvHrThMQCmjJbDcrS63od)

Principe : **tout est décrit dans Git, tout se reconstruit seul.** Chaque site est autonome pour ce qu'il fait tourner, et les sites se sauvegardent mutuellement.

## Vue d'ensemble

```mermaid
flowchart TB
    GIT["Dépôt GitLab + CI<br/>source de vérité : Terraform, Ansible, manifests K8s<br/>(miroir hors maison obligatoire)"]

    subgraph MAISON["Maison : Dell OptiPlex 3080 Micro i5-10500T, 32 Go, Proxmox VE"]
        TF["Terraform + Ansible<br/>recréent les VM supprimées"]
        CAPI["Cluster API + Autoscaler<br/>(bonus)"]
        PVE["Proxmox VE<br/>API + modèles Ubuntu cloud-init"]
        K8SM["Cluster Kubernetes maison<br/>runner GitLab, Jenkins, application, labos"]
        TF --> PVE
        CAPI --> PVE
        PVE --> K8SM
    end

    subgraph ORACLE["Oracle Cloud : compte PAYG, ARM 4 OCPU / 24 Go"]
        ARGO["ArgoCD<br/>déploie sur les 2 clusters"]
        SUP["Supervision<br/>Prometheus, Grafana, alertes"]
        K8SO["Cluster k3s Oracle<br/>n8n et services permanents"]
    end

    AWS["AWS S3 vers Glacier Deep Archive<br/>3e copie des sauvegardes"]
    DNS["Bascule DNS<br/>le trafic suit le site en vie"]

    GIT -- "pipeline planifiée" --> TF
    GIT -- GitOps --> ARGO
    K8SM <-- "tunnel WireGuard" --> K8SO
    K8SO -- "Velero / restic" --> AWS
    K8SM -.-> DNS
    K8SO -.-> DNS
```

## Détail de la machine maison

| Bloc | Contenu |
|---|---|
| VM services CI/CD | Runner GitLab (dépôts, CI et registre sur GitLab.com), Jenkins, runner IaC (Terraform + Ansible) |
| VM supervision | Prometheus, Grafana |
| VM load balancer | HAProxy + keepalived, adresse virtuelle des masters |
| Cluster Kubernetes | 3 masters (etcd réparti), workers, worker-n ajouté par l'autoscaler, Ingress NGINX, stockage persistant (Longhorn ou NFS), sauvegardes (snapshots etcd + Velero) |

## Où vit chaque service

| Service | Où il tourne | Sa base | Copie de secours |
|---|---|---|---|
| n8n (toujours allumé) | Oracle | PostgreSQL sur Oracle | Réplique maison + AWS Glacier |
| Jenkins, runner GitLab (dépôts sur GitLab.com) | Maison | Locale | Sauvegardes vers Oracle + AWS Glacier |
| Application du projet | Maison (dev, qa, staging, prod) | PostgreSQL (CloudNativePG) | Réplique Oracle + AWS |
| Labos, tests destructifs | Maison | Locale | Aucune : tout se reconstruit depuis Git |

Règle : la base reste à côté de son application, l'autre site garde une copie.

## Scénario de bascule vers AWS (test trimestriel)

1. Maison en panne : pipeline « DR » lancée depuis GitLab.com
2. `terraform apply` : k3s sur EC2
3. Velero restaure depuis S3 Standard (7 derniers jours)
4. ArgoCD redéploie depuis le miroir Git
5. Bascule DNS vers AWS
6. Maison revenue : `terraform destroy`

Prérequis : miroir Git hors maison, 7 derniers jours de sauvegardes en S3 Standard (le reste passe en Glacier Deep Archive par une règle de cycle de vie).

## Limites connues

- Une seule machine physique : pas de haute disponibilité Proxmox (3 nœuds requis pour le quorum). La HA se joue au niveau Kubernetes et entre les sites.
- Pas d'etcd partagé entre la maison et Oracle : deux clusters séparés, synchronisés par ArgoCD.
- Images multi-architecture obligatoires (x86 à la maison, ARM chez Oracle).
- Disponibilité exprimée en RTO et RPO mesurés, pas en « toujours disponible ».

## Matériel retenu

Acheté le 4 décembre 2026.

| Élément | Choix | Prix |
|---|---|---|
| Machine | Dell OptiPlex 3080 Micro, Intel Core i5-10500T (6 cœurs / 12 threads, 35 W), barebone d'occasion, garantie 12 mois | 249 € + port |
| RAM | 1 × 32 Go SO-DIMM DDR4 (barrette Dell neuve), 2e emplacement libre pour passer à 64 Go | 180 € |
| Stockage | NVMe et SSD 2,5" déjà disponibles | 0 € |
| **Total** | | **environ 440 €** |

Dimensionnement : 32 Go suffisent pour le projet en déplaçant les dépôts et la CI sur GitLab.com (un runner tourne au labo) et en utilisant k3s : environ 22 à 23 Go pour Proxmox, 3 masters, 2 workers, Jenkins, la supervision et le load balancer.

Compromis acceptés : un ventilateur (machine non fanless), un seul port réseau 1 GbE (réseaux séparés par bridges internes et VLAN Proxmox), pas de Wi-Fi (inutile pour un serveur).

Pistes écartées pendant le choix (prix relevés fin novembre 2026) :
- mini PC fanless i5-1235U sur rail DIN : un seul emplacement RAM limité à 32 Go sur le modèle envisagé, environ 560 € ;
- DDR5 : prix de la RAM trop élevés ;
- modèles SFP+ : inutiles avec la Freebox, qui n'a pas de port SFP+ côté réseau local ;
- PC industriels Siemens ou OnLogic : prix et mémoire limitée ;
- mini PC grand public récents : RAM soudée ou en DDR5.

Leçon retenue : la RAM DDR4 a plus que doublé de prix en un an ; c'est elle, et non la machine, qui fixe le budget.
