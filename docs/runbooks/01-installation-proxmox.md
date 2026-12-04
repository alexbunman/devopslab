# Runbook 01 : installation de Proxmox VE sur le Dell OptiPlex 3080 Micro

| | |
|---|---|
| Objet | Mettre en service le serveur du labo, de la réception du matériel au premier accès à l'interface Proxmox |
| Matériel | Dell OptiPlex 3080 Micro, i5-10500T, 1 × 32 Go DDR4 SO-DIMM, NVMe, SSD 2,5" |
| Durée estimée | 1 h de montage et d'installation, plus une nuit de test mémoire |
| Compétences RNCP | CP1 (créer un serveur), CP3 (sécuriser l'infrastructure) |
| Version | 1.0 du 04/12/2026, à compléter avec les captures et les écarts constatés le jour J |

Règle : chaque étape a un **critère de validation**. On ne passe à l'étape suivante que s'il est rempli. Noter tout écart dans la section « Journal d'exécution » en bas de page.

## 0. Préparation (avant la réception)

| # | Action | Validation |
|---|---|---|
| 0.1 | Télécharger l'ISO de la dernière version stable de Proxmox VE sur le site officiel (proxmox.com, rubrique Downloads) | Fichier `.iso` présent |
| 0.2 | Vérifier la somme de contrôle SHA256 de l'ISO (`Get-FileHash` sous PowerShell) avec celle publiée sur le site | Les deux valeurs sont identiques |
| 0.3 | Écrire l'ISO sur une clé USB avec balenaEtcher, ou Rufus en **mode DD** | La clé démarre sur un autre PC (facultatif) |
| 0.4 | Préparer une seconde clé avec memtest86+ (memtest.org) | Clé prête |
| 0.5 | Dans l'interface de la Freebox, noter l'adresse de la box (passerelle) et la plage DHCP, puis choisir une **adresse IP fixe hors de cette plage** pour le serveur | Adresse, masque et passerelle notés ci-dessous |

Fiche réseau (à remplir) :

| Paramètre | Valeur |
|---|---|
| Nom d'hôte (FQDN) | `pve1.lab.lan` |
| Adresse IP / masque | `192.168.1.__/24` |
| Passerelle (Freebox) | `192.168.1.___` |
| DNS | Passerelle, ou résolveur choisi |

## 1. Réception et montage

| # | Action | Validation |
|---|---|---|
| 1.1 | Inspecter le colis et le boîtier (chocs, ports), vérifier la présence de l'alimentation | Rien d'abîmé, alimentation présente |
| 1.2 | Débrancher l'alimentation, se décharger de l'électricité statique, ouvrir le capot | — |
| 1.3 | Installer la barrette de 32 Go dans le **premier emplacement** (voir le manuel Dell du 3080 Micro) | Barrette enfoncée et verrouillée par les clips |
| 1.4 | Installer le NVMe dans l'emplacement M.2 et le fixer avec sa vis | NVMe fixé |
| 1.5 | Installer le SSD 2,5" avec son câble SATA | SSD branché |
| 1.6 | Refermer, brancher l'écran, le clavier et le câble réseau (port Freebox) | — |

## 2. Réglages du BIOS (touche F2 au démarrage)

| # | Réglage | Valeur | Pourquoi |
|---|---|---|---|
| 2.1 | System Information → Memory | **32 Go** détectés | Contrôle de la barrette |
| 2.2 | Storage → SATA/NVMe Operation | **AHCI/NVMe** (et non RAID) | Sinon Linux ne voit pas le NVMe |
| 2.3 | Virtualization Support | **Intel Virtualization Technology** et **VT for Direct I/O** activés | Indispensables à Proxmox (VM et passthrough) |
| 2.4 | Power Management → AC Recovery | **Power On** | Redémarrage automatique après une coupure de courant |
| 2.5 | Power Management → Wake on LAN | **LAN Only** | Rallumage à distance (depuis le Raspberry Pi) |
| 2.6 | Secure Boot | Laisser tel quel ; le désactiver seulement si la clé Proxmox ne démarre pas | Les versions récentes de Proxmox gèrent Secure Boot |
| 2.7 | Mot de passe administrateur du BIOS | **À définir** et ranger dans le gestionnaire de mots de passe | Sécurité physique (CP3) |
| 2.8 | Mettre à jour le BIOS si une version plus récente existe sur le site du support Dell (numéro de série au dos) | Version notée dans le journal | Correctifs de sécurité et de stabilité |

Les intitulés exacts peuvent varier selon la version du BIOS : noter les noms réels dans le journal d'exécution.

## 3. Test de la mémoire

| # | Action | Validation |
|---|---|---|
| 3.1 | Démarrer sur la clé memtest86+ (touche **F12** pour le menu de démarrage) | Test lancé |
| 3.2 | Laisser tourner au moins **une nuit** (plusieurs passes complètes) | **0 erreur**. Une seule erreur : barrette à retourner au vendeur |

## 4. Installation de Proxmox VE

| # | Écran de l'installateur | Choix | Pourquoi |
|---|---|---|---|
| 4.1 | Démarrage (F12, clé USB) | « Install Proxmox VE (Graphical) » | — |
| 4.2 | Disque cible | **Le NVMe** (vérifier le modèle et la taille, pas le SSD 2,5") | Le disque le plus rapide porte le système et les VM |
| 4.3 | Système de fichiers | **ext4** (LVM-thin) | Avec 32 Go et un seul disque système, ZFS consommerait de la RAM sans apporter de redondance |
| 4.4 | Pays, fuseau horaire, clavier | France, Europe/Paris, fr | — |
| 4.5 | Mot de passe root et e-mail | Mot de passe long, rangé dans le gestionnaire ; e-mail réel | L'e-mail reçoit les alertes |
| 4.6 | Réseau | Interface filaire, nom d'hôte, IP fixe, passerelle et DNS de la fiche réseau | Adresse stable pour l'administration |
| 4.7 | Résumé | Relire, puis lancer l'installation | — |
| 4.8 | Fin | Retirer la clé USB, redémarrer | La console affiche l'adresse `https://<IP>:8006` |

## 5. Premiers réglages après installation

| # | Action | Validation |
|---|---|---|
| 5.1 | Depuis le PC Windows, ouvrir `https://<IP>:8006`, accepter le certificat autosigné, se connecter en root (realm PAM) | Interface affichée |
| 5.2 | Nœud → Updates → Repositories : désactiver les dépôts **enterprise**, ajouter le dépôt **no-subscription** | Aucun dépôt en erreur |
| 5.3 | Nœud → Updates : **Refresh**, puis **Upgrade** (ou `apt update && apt full-upgrade` dans le shell) ; redémarrer si un nouveau noyau est installé | Aucune mise à jour en attente |
| 5.4 | Vérifier l'heure (synchronisation NTP active) | `timedatectl` affiche « System clock synchronized: yes » |
| 5.5 | Copier la clé publique SSH du PC Windows dans `/root/.ssh/authorized_keys`, tester la connexion par clé, puis passer `PermitRootLogin` à `prohibit-password` | Connexion SSH par clé OK, mot de passe refusé |
| 5.6 | Datacenter → Permissions : créer un compte d'administration nominatif et activer la **double authentification (TOTP)** | Connexion avec le second facteur OK |
| 5.7 | Réseau : cocher **VLAN aware** sur `vmbr0` ; créer `vmbr1` **sans port physique** (réseau interne du labo) | Deux bridges visibles, configuration appliquée |
| 5.8 | Stockage : ajouter le SSD 2,5" comme stockage **Directory** pour les ISO, les modèles et les sauvegardes locales | Stockage visible dans l'arborescence |
| 5.9 | Datacenter → Notifications : tester l'envoi d'un e-mail | E-mail de test reçu |

## 6. Recette

- [ ] 32 Go détectés dans Proxmox (Nœud → Summary)
- [ ] Virtualisation active : `grep -c vmx /proc/cpuinfo` renvoie une valeur supérieure à 0
- [ ] Interface web accessible depuis le PC Windows
- [ ] SSH par clé uniquement pour root
- [ ] Double authentification active sur le compte d'administration
- [ ] Système à jour, dépôt no-subscription actif
- [ ] Coupure de courant simulée (débrancher puis rebrancher) : le serveur redémarre seul
- [ ] Captures d'écran rangées pour le dossier RNCP (BIOS, résumé du nœud, réseau, stockage)

## 7. Problèmes connus

| Symptôme | Cause probable | Solution |
|---|---|---|
| Le NVMe n'apparaît pas dans l'installateur | Mode SATA/NVMe réglé sur RAID | Repasser en AHCI/NVMe (étape 2.2) |
| La clé USB ne démarre pas | Secure Boot, ou image mal écrite | Réécrire la clé en mode DD ; sinon désactiver Secure Boot |
| L'installateur graphique s'affiche mal | Pilote graphique | Choisir le mode texte (« Terminal UI ») |
| Pas d'accès à l'interface web | Mauvaise IP ou passerelle, câble | Vérifier avec `ip a` et `ping` depuis la console du serveur |
| Une seule barrette, bande passante réduite | Normal en simple canal | Sans impact pour le labo ; le double canal reviendra avec la deuxième barrette |

## Journal d'exécution

| Date | Étape | Constat / écart | Action |
|---|---|---|---|
| | | | |
