# Projet-cloud-j1

## J1 - Ubuntu Server sur VirtualBox

Preuve de validation

Commandes : hostnamectl, ip addr, systemctl is-active ssh, df -h /

![hostnamectl et ip addr](Togo%201.png)

![ssh et df](Togo%202.png)

## J2 - Windows Server 2022

VM : srv-win-cotonou (2 vCPU, 4 Go de RAM, disque dynamique de 40 Go)

Preuve 1 : Gestionnaire de serveur, nom de la machine

![Gestionnaire de serveur](j2-gestionnaire-serveur%20.png)

Preuve 2 : winver

![winver](j2-winver.png)
## Comparaison Ubuntu / Windows Server

| | Ubuntu Server 22.04 | Windows Server 2022 |
|---|---|---|
| Fichier .vdi sur le PC | 6,86 Go | 11,8 Go |
| Espace utilisé dans la VM | 5,2 Go | 12,0 Go |
| RAM allouée | 2048 Mo | 4096 Mo |
| RAM au repos | 197 Mo | 1,3 Go |
| Durée d'installation | non chronométrée | non chronométrée (environ 1h10 d'après les horodatages des fichiers) |
| Questions pendant l'installation | non relevé | environ 8 écrans |

### Analyse

- **Disque** : Windows Server occupe environ 1,7 fois plus de place que le fichier disque d'Ubuntu (11,8 Go contre 6,86 Go), et 2,3 fois plus d'espace utilisé dans la VM (12,0 Go contre 5,2 Go).
- **Mémoire** : au repos, Windows utilise 1,3 Go contre 197 Mo pour Ubuntu, soit environ 6 à 7 fois plus. Il a fallu lui donner 4 Go de RAM pour être utilisable, contre 2 Go pour Ubuntu.
- **Durée** : je n'ai pas chronométré les installations, donc je ne compare pas les durées. Pour une prochaine fois, je lancerai un chronomètre dès le clic sur Démarrer.
- **Administration** : Ubuntu Server s'administre en ligne de commande (SSH), ce qui le rend léger. Windows Server avec Desktop Experience propose une interface graphique (Gestionnaire de serveur), plus visuelle mais plus gourmande en ressources.
