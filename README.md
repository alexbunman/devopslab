# devopslab

Labo DevOps hybride d'alex : Proxmox sur un mini PC Dell OptiPlex 3080 Micro à la maison, site secondaire Oracle Cloud, sauvegardes hors site sur AWS S3. C'est aussi le projet présenté au jury du titre RNCP36061 « Administrateur Système DevOps » (mars 2027).

Le service existant (n8n sur le Pi 3) est documenté dans le dépôt voisin `../pi3-n8n` (README et RUNBOOK).

## Contenu

| Fichier | Rôle |
|---|---|
| [`docs/architecture-hybride.md`](docs/architecture-hybride.md) | Architecture retenue (version 2) : sites, services, bascule, limites, matériel |
| [`docs/runbooks/01-installation-proxmox.md`](docs/runbooks/01-installation-proxmox.md) | Runbook de mise en service du serveur : montage, BIOS, test mémoire, installation et sécurisation de Proxmox |
| [`docs/rncp/competences.md`](docs/rncp/competences.md) | Modalités de l'épreuve, correspondance compétences/projet, calendrier |
| [`docs/rncp/cahier-des-charges.md`](docs/rncp/cahier-des-charges.md) | Cahier des charges du projet (premier jet) |
| [`docs/rncp/dossier-projet.md`](docs/rncp/dossier-projet.md) | Squelette du dossier de projet, selon le plan imposé |
| [`docs/feuille-de-route.md`](docs/feuille-de-route.md) | Feuille de route initiale en 9 étapes (5 nov. 2026, en partie remplacée) |
| [`docs/architecture-cible.png`](docs/architecture-cible.png) | Schéma de l'architecture cible initiale |
| [`docs/journal.md`](docs/journal.md) | Journal des décisions, le plus récent en haut |

## État

Préparation : architecture et matériel choisis, rien n'est encore déployé. Matériel commandé le 04/12/2026 ; prochaine étape : installation de Proxmox (runbook 01).
