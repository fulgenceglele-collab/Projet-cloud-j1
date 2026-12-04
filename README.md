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
# Journal de commandes - J3 : explorer le terminal Linux

Machine : `srv-ubuntu-cotonou` (Ubuntu Server 22.04), utilisateur `karim`, connexion SSH depuis Windows.

| # | Commande | Ce qu'elle fait | Ce que j'ai observé |
|---|---|---|---|
| 1 | `pwd` | Affiche le dossier courant | `/home/karim` |
| 2 | `ls -lah` | Liste détaillée, fichiers cachés, tailles lisibles | 9 entrées, toutes cachées (`.bashrc`, `.profile`, `.ssh`, `.cache`, `.bash_history`...) ; propriétaire karim ; total 32K ; aucun fichier visible dans mon dossier personnel |
| 3 | `cd /etc` | Se déplacer dans /etc | Aucun message ; l'invite est passée de `~` à `/etc` |
| 4 | `ls -lah` (dans /etc) | Liste détaillée du contenu de /etc | Total 840K ; tout appartient à root ; beaucoup de sous-dossiers (ssh, ufw, apt, systemd, netplan...) et de fichiers .conf ; `shadow` et `sudoers` non lisibles par karim ; `localtime` pointe vers Africa/Porto-Novo, le fuseau que j'ai réglé |
| 5 | `cd /var/log` | Se déplacer dans /var/log | Aucun message ; l'invite est passée de `/etc` à `/var/log` |
| 6 | `ls -lah` (dans /var/log) | Liste détaillée des journaux | Total 4,9M ; `syslog` (1,9M), `auth.log`, `kern.log`, `dpkg.log`, `cloud-init.log` ; anciens journaux archivés (.1, .gz) ; la plupart lisibles seulement par root et le groupe adm |
| 7 | `sudo tail -n 20 /var/log/syslog` | Affiche les 20 dernières lignes d'un fichier | Mot de passe sudo demandé ; 20 lignes du noyau datées du 2 déc. 13:52:24, fin d'une trace d'appels (`Call Trace`, registres, fonctions comme `do_idle` et `start_kernel`), sans erreur d'application visible |
| 8 | `cd ~` | Retour au dossier personnel | Aucun message ; l'invite est revenue à `~` |
| 9 | `find /etc -name "*.conf" 2>/dev/null \| wc -l` | Cherche les fichiers .conf dans /etc et les compte | Affiche `109` : il y a 109 fichiers .conf dans /etc et ses sous-dossiers |
| 10 | `sudo grep -i "error" /var/log/syslog \| wc -l` | Compte les lignes de syslog contenant « error » (sans tenir compte de la casse) | Message `binary file matches`, puis `35` : résultat partiel, car grep a traité le fichier comme binaire |
| 11 | `sudo grep -i "error" /var/log/syslog \| head -n 5` | Affiche les 5 premières lignes contenant « error » | 5 lignes du 30 nov. 14:18 (premier démarrage) : systemd (service de rapports d'erreurs ignoré), noyau (RAS, pilote graphique vmwgfx) et snapd ; ce sont des messages d'information ou des avertissements, pas une panne |
| 12 | `sudo grep -ai "error" /var/log/syslog \| wc -l` | Même recherche, en forçant la lecture comme du texte (option `-a`) | Affiche `66` : plus que les 35 de la commande 10, ce qui confirme que le premier résultat était partiel |
| 13 | `ls -lah /home` | Liste le contenu de /home | Total 12K ; un seul dossier utilisateur, `karim` (droits `drwxr-x---`, propriétaire karim) ; /home appartient à root |
| 14 | `sudo mkdir -p /opt/sonagri/scripts` | Crée l'arborescence complète | Aucun message affiché (pas d'erreur) ; sudo utilisé pour créer le dossier dans /opt |
| 15 | `ls -R /opt/sonagri` | Liste le contenu d'une arborescence de façon récursive | Affiche `/opt/sonagri` qui contient `scripts`, et `scripts` est vide : l'arborescence existe |

## Ce que j'ai trouvé dans les dossiers explorés

- **/etc** : les fichiers de configuration du système et des services (réseau, SSH, pare-feu, utilisateurs, fuseau horaire). Les fichiers appartiennent à root, et ceux qui contiennent des secrets, comme `shadow`, ne sont pas lisibles par un utilisateur normal.
- **/var/log** : les journaux du système et des services : `syslog` (général), `auth.log` (connexions et sudo), `kern.log` (noyau), `dpkg.log` (installations). Les anciens journaux sont archivés en `.1` ou `.gz`, et la plupart ne sont lisibles que par root et le groupe adm.
- **/home** : un seul dossier utilisateur, `karim`, protégé en lecture pour les autres utilisateurs.

## Synthèse

- Fichiers `.conf` dans /etc : **109**.
- Lignes contenant « error » dans `/var/log/syslog` : **66** (le premier comptage, 35, était partiel à cause d'un passage binaire).
- Arborescence `/opt/s

# Incident : le nom du serveur a disparu (J4)

Machine : `srv-ubuntu-cotonou` (Ubuntu Server 22.04, VM VirtualBox). Date : 3 décembre 2026.
Exercice : provoquer volontairement une panne, la diagnostiquer, la réparer sans restaurer le snapshot, puis vérifier que la restauration du snapshot fonctionne.

## Préparation

- Snapshot de sécurité `avant-incident-j4` pris avant la panne (en plus de `etat-initial-propre`), pour protéger le travail déjà fait (mot de passe, SSH, dossier `/opt/sonagri`).
- Relevé de l'état normal :
  - `hostnamectl` : `Static hostname: srv-ubuntu-cotonou`
  - `cat /etc/hostname` : `srv-ubuntu-cotonou`
  - `cat /etc/hosts` : contient `127.0.1.1 srv-ubuntu-cotonou`
  - `ls /etc/host*` : 5 fichiers, `/etc/host.conf`, `/etc/hostname`, `/etc/hosts`, `/etc/hosts.allow`, `/etc/hosts.deny`

## Panne provoquée

```
sudo mv /etc/hostname /etc/hostname.casse
sudo reboot
```

Le fichier qui contient le nom de la machine est renommé (il n'est pas supprimé), puis la VM redémarre.

## Symptôme

| | Avant | Après la panne |
|---|---|---|
| Écran de connexion | `srv-ubuntu-cotonou login:` | `localhost login:` |
| Invite de commande | `karim@srv-ubuntu-cotonou` | `karim@localhost` |
| `hostnamectl`, `Static hostname` | `srv-ubuntu-cotonou` | `n/a` |
| `hostnamectl`, `Transient hostname` | (absent) | `localhost` |

Le reste de la machine fonctionnait : le démarrage s'est terminé normalement et la connexion SSH est restée possible. Seul le nom avait changé.

## Hypothèse

Je n'avais pas formulé d'hypothèse précise au moment des faits. Le symptôme (`Static hostname: n/a`, nom remplacé par `localhost`) montrait que le système ne trouvait plus de nom permanent pour la machine. J'ai donc décidé de vérifier les fichiers `/etc/host*`, en particulier l'emplacement normal du nom de la machine.

## Commandes de diagnostic

| Commande | Résultat |
|---|---|
| `hostnamectl` | `Static hostname: n/a`, `Transient hostname: localhost` |
| `ls /etc/host*` | `/etc/hostname` absent ; `/etc/hostname.casse` présent ; les 4 autres fichiers inchangés |

Comparée à l'état normal (5 fichiers dont `/etc/hostname`), la liste montre que le fichier n'a pas été supprimé : il existe sous un autre nom.

Une première tentative de réparation avec la mauvaise commande (celle qui casse, retapée par erreur) a donné `mv: cannot stat '/etc/hostname': No such file or directory`. Ce message confirme que le fichier est absent de son emplacement normal. Rien n'a été modifié.

## Cause

Le fichier `/etc/hostname` a été renommé en `/etc/hostname.casse`. Au démarrage, le système lit `/etc/hostname` pour connaître le nom de la machine. Ne le trouvant pas, il n'a plus de nom permanent et utilise un nom temporaire par défaut, `localhost`.

## Correction (sans restaurer le snapshot)

```
sudo mv /etc/hostname.casse /etc/hostname
```

La commande inverse la précédente : le nom actuel du fichier (`hostname.casse`) devient le nom qu'on veut retrouver (`hostname`).

## Vérification

- `ls /etc/host*` : les 5 fichiers d'origine sont de retour.
- `cat /etc/hostname` : `srv-ubuntu-cotonou`.
- L'invite affichait encore `karim@localhost` juste après la correction, car le système lit le nom au démarrage. Après `sudo reboot` :
  - l'invite redevient `karim@srv-ubuntu-cotonou` ;
  - `hostnamectl` indique `Static hostname: srv-ubuntu-cotonou`.

## Test de la restauration du snapshot

1. La panne a été reproduite (`sudo mv /etc/hostname /etc/hostname.casse`, vérifiée avec `ls /etc/host*`), puis la VM a été éteinte (`sudo poweroff`).
2. Le snapshot `avant-incident-j4` a été restauré depuis l'onglet Instantanés de VirtualBox.
3. Après redémarrage :
   - `ls /etc/host*` : `/etc/hostname` présent, plus de `hostname.casse` ;
   - `hostnamectl` : `Static hostname: srv-ubuntu-cotonou` ;
   - `ls /opt/sonagri` : le dossier `scripts` du J3 est toujours là.

Le retour arrière fonctionne : la machine est revenue à l'état d'avant la panne.

## Ce que j'ai retenu

- Une panne se diagnostique en comparant l'état normal et l'état cassé : j'ai pu le faire parce que j'avais relevé `hostnamectl` et `ls /etc/host*` avant de casser.
- Un fichier renommé avec `mv` n'est pas perdu, et l'opération s'inverse en échangeant les deux noms.
- Réparer à la main est possible quand on suit les indices du système, alors que restaurer un snapshot fait perdre tout ce qui a été fait depuis (d'où le snapshot supplémentaire pris avant l'exercice).
- Le nom de la machine est lu au démarrage : une correction ne se voit entièrement qu'après un redémarrage.


 ## Schéma du laboratoire

![Schéma du laboratoire](schema-lab.png)



# Procédure : installer Ubuntu Server 22.04 dans VirtualBox

Cette procédure décrit comment créer la machine virtuelle `srv-ubuntu-cotonou`, installer Ubuntu Server, puis la sécuriser et la valider. Les valeurs de la section 2 sont celles de ma VM.

## 1. Prérequis

- Un PC Windows avec VirtualBox installé et la virtualisation activée dans le BIOS/UEFI.
- Environ 15 Go libres pour la VM (le disque virtuel est dynamique : il grossit seulement avec ce qu'on écrit dedans).
- Le fichier ISO d'Ubuntu Server 22.04 (version « live server », 64 bits), téléchargé depuis le site officiel ubuntu.com.
  - Fichier utilisé : `[à compléter : nom exact du fichier ISO]`.

## 2. Création de la machine virtuelle

Dans VirtualBox : **Nouvelle**, puis :

| Réglage | Valeur |
|---|---|
| Nom | `srv-ubuntu-cotonou` |
| Image ISO | le fichier ISO d'Ubuntu Server |
| Type / version | Linux, Ubuntu (64-bit) |
| Installation sans surveillance | ignorée, pour répondre moi-même aux questions |
| Mémoire | 2048 Mo |
| Processeurs | 1 |
| Disque dur | nouveau disque VDI de 80 Go, alloué dynamiquement (case « Pre-allocate Full Size » décochée) |
| Démarrage | BIOS classique (UEFI et Secure Boot décochés) |
| Ordre de démarrage | disquette, optique, disque dur |
| Réseau | adaptateur 1 en NAT (Intel PRO/1000 MT Desktop) |

## 3. Installation du système

Démarrer la VM : elle boote sur l'ISO et lance l'installateur d'Ubuntu Server. Les écrans suivants sont ceux de l'installateur standard (à vérifier par rapport à mes choix si une valeur diffère) :

1. **Langue** : choisir la langue de l'installateur.
2. **Clavier** : choisir la disposition du clavier (français pour un clavier AZERTY). Le clavier de la VM doit correspondre à celui du PC, sinon les mots de passe se tapent mal.
3. **Type d'installation** : Ubuntu Server.
4. **Réseau** : laisser la configuration automatique (DHCP) sur l'interface `enp0s3`.
5. **Proxy** : laisser vide.
6. **Miroir** : garder le miroir proposé par défaut.
7. **Disque** : utiliser le disque entier avec la configuration par défaut (LVM). La partition racine `/` ne prend alors qu'environ la moitié du disque (39 Go sur 80 Go) ; le reste de l'espace reste disponible.
8. **Profil** :
   - nom du serveur : `srv-ubuntu-cotonou`
   - nom d'utilisateur : `karim`
   - choisir un mot de passe solide et le noter dans un endroit sûr.
9. **SSH** : cocher l'installation du serveur OpenSSH.
10. **Snaps** : ne rien sélectionner.
11. Lancer l'installation, attendre la fin, puis choisir **Redémarrer**. Si VirtualBox demande de retirer le support d'installation, valider.

## 4. Configuration après l'installation

Se connecter dans la VM avec `karim`, puis :

1. **Clavier permanent en AZERTY** :
   ```
   sudo dpkg-reconfigure keyboard-configuration
   sudo setupcon
   ```
   Choix : Generic 105-key PC, French, French, disposition par défaut pour AltGr, pas de touche de composition.
2. **Mise à jour du système** :
   ```
   sudo apt update
   sudo apt upgrade -y
   sudo reboot
   ```
3. **Mot de passe** : le changer si nécessaire avec `passwd`.
4. **Fuseau horaire** :
   ```
   sudo timedatectl set-timezone Africa/Porto-Novo
   timedatectl
   ```
5. **Pare-feu et SSH** :
   ```
   sudo apt install openssh-server ufw -y
   sudo ufw allow ssh
   sudo ufw enable
   sudo ufw status
   ```
   Autoriser SSH **avant** d'activer le pare-feu, sinon la connexion SSH est bloquée.
6. **Nettoyage** :
   ```
   sudo apt autoremove -y
   sudo apt clean
   ```

## 5. Accès SSH depuis Windows

En NAT simple, la VM n'est pas joignable depuis le PC. On ajoute une redirection de port :

1. Éteindre la VM ou ouvrir ses réglages : **Configuration, Réseau, Adaptateur 1, Avancé, Redirection de ports** (mode Expert).
2. Ajouter une règle : nom `ssh`, protocole TCP, IP hôte `127.0.0.1`, port hôte `2222`, IP invité vide, port invité `22`.
3. Démarrer la VM, puis dans PowerShell :
   ```
   ssh -p 2222 karim@127.0.0.1
   ```

## 6. Validation

Dans la VM (ou en SSH), lancer :

```
hostnamectl
ip addr
systemctl is-active ssh
df -h /
```

Résultats attendus : nom `srv-ubuntu-cotonou` avec Ubuntu 22.04, adresse `10.0.2.15` sur `enp0s3`, `active` pour SSH, et un disque utilisé à moins de 20 %.

## 7. Snapshot

VM éteinte (`sudo poweroff`), dans l'onglet Instantanés de VirtualBox : **Prendre**, nom `etat-initial-propre`. Il sert de point de retour en cas de problème.

## 8. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Le mot de passe est refusé dans la fenêtre de la VM | Clavier de la VM en QWERTY, alors que le mot de passe a été saisi en AZERTY | Régler le clavier avec `dpkg-reconfigure keyboard-configuration`, puis redéfinir le mot de passe avec `passwd` |
| Mot de passe oublié | Mot de passe perdu ou mal saisi | Menu GRUB (Maj ou Échap au démarrage), touche `e`, remplacer `ro` par `rw init=/bin/bash` sur la ligne `linux`, Ctrl + X, puis `passwd karim` et `exec /sbin/init` |
| `ssh: Connection refused` sur le port 2222 | VM éteinte, ou règle de redirection absente | Démarrer la VM et vérifier la règle dans Réseau, Redirection de ports (`Test-NetConnection 127.0.0.1 -Port 2222` doit donner `True`) |
| Le nom de la machine devient `localhost` | Fichier `/etc/hostname` renommé ou absent | Voir le rapport d'incident : `ls /etc/host*`, puis `sudo mv /etc/hostname.casse /etc/hostname` |


print 01 : Installation, diagnostic et reconstruction

**Ubuntu Server 22.04.5 LTS · Windows Server 2022 · VirtualBox**

*IMeN · IRC | SPRINT 01 : Dossier d'installation et validation | 4 décembre 2026*

> ### Résultat de reconstruction : 16 min 20,690 s
>
> Ubuntu supprimé avec ses fichiers, recréé depuis l’ISO officielle, configuré, validé et sauvegardé par l’instantané `etat-initial-propre`.

Ce rapport présente l’environnement matériel, les choix d’installation, les deux VM, le diagnostic d’incident J4 et la reconstruction chronométrée J5. Les observations sont tirées des captures et commandes relevées pendant le travail.

- **Machine reconstruite :** `srv-ubuntu-cotonou`
- **Système :** Ubuntu Server 22.04.5 LTS
- **Snapshot final :** `etat-initial-propre`

---

## 1–3. Contexte, poste hôte et virtualisation

Sonagri doit disposer d’une base serveur fiable pour ses services informatiques. Le Sprint 1 met en place deux serveurs virtuels, Ubuntu et Windows Server, avant leur administration réseau. Au Sprint 2, Aïcha devra préparer les comptes de 200 salariés ; une création manuelle prendrait environ quatre jours.

### Poste utilisé

| Caractéristique | Valeur relevée |
|---|---|
| Modèle | HP EliteBook x360 1040 G8 Notebook PC |
| Processeur | Intel Core i7-1185G7, 11e génération, 3,00 GHz |
| Mémoire | 32,0 Go (31,7 Go utilisables) |
| Graphique | Intel Iris Xe Graphics |
| Stockage hôte | 477 Go, dont 341 Go utilisés au moment de la capture |

### Activation / vérification de la virtualisation

Dans le Gestionnaire des tâches Windows, onglet Performances puis Processeur, la ligne « Virtualisation : Activé » est visible. La machine exécute ensuite les deux invités VirtualBox, ce qui confirme que l’hyperviseur peut les démarrer.

![Capture 01 : virtualisation activée](captures/01-virtualisation-activee.png)

*Capture 01 : statut de virtualisation affiché comme activé dans Windows.*

---

## 4. Installation d’Ubuntu Server

L’ISO utilisée est `ubuntu-22.04.5-live-server-amd64.iso`. La VM est créée sous le nom `srv-ubuntu-cotonou`, avec 2 048 Mo de RAM, 1 processeur et un VDI de 80 Go à allocation dynamique. L’UEFI est désactivé ; l’adaptateur réseau est en NAT.

Le mode Ubuntu Server a été retenu pour une machine destinée aux services, sans interface graphique. Le disque entier avec LVM a été choisi pour conserver une configuration simple et permettre une extension ultérieure du volume. Sur 80 Go, l’installateur a créé une racine d’environ 39 Go et laissé environ 39 Go libres dans le groupe LVM. Le VDI dynamique limite l’espace hôte réellement utilisé tant que le disque invité n’est pas rempli.

Le profil installé est `karim` / `srv-ubuntu-cotonou`. OpenSSH est coché pendant l’installation ; aucun snap facultatif n’est ajouté. Le clavier est ensuite configuré en French / AZERTY, puis le système est mis à jour.

![Capture 02 : partitionnement](captures/02-installation-ubuntu-partitionnement.png)

*Capture 02 : résumé réel du partitionnement : `/` d’environ 39 Go, `/boot` de 2 Go et groupe LVM de 78 Go.*

**Incident de création du disque :** VirtualBox a d’abord signalé `VERR_FILE_NOT_FOUND` pour le VDI. L’entrée absente a été retirée, puis un nouveau VDI dynamique de 80 Go a été créé et attaché au contrôleur SATA. La procédure a été mise à jour avec ce diagnostic.

---

## 5. Installation de Windows Server

La VM `srv-win-cotonou` démarre sous Windows Server 2022 64 bits et affiche le Gestionnaire de serveur. Les rôles installés sont au nombre de zéro sur la capture : il s’agit donc d’une base prête à configurer, sans rôle serveur ajouté à ce stade.

| Réglage VirtualBox | Valeur relevée |
|---|---|
| Mémoire vive | 4 096 Mo |
| Processeurs | 2 |
| Disque SATA | 40 Go virtuels (11,85 Go occupés par le fichier VDI à la mesure disponible) |
| Réseau | Adaptateur 1 : NAT |
| Interface | Gestionnaire de serveur (Desktop Experience) |

Le choix de Windows Server 2022 fournit le second environnement serveur demandé. L’allocation plus élevée (4 Go et 2 processeurs) est conservée telle qu’elle a été configurée ; l’Ubuntu reçoit une allocation plus légère pour le même laboratoire.

![Capture 04 : Windows Server](captures/04-windows-server.png)

*Capture 04 : Windows Server 2022 démarré dans le Gestionnaire de serveur.*

---

## 6–7. Comparaison chiffrée et terminal Linux

Les données ci-dessous décrivent les ressources allouées dans VirtualBox. Elles ne sont pas une mesure de performance exécutée sous une charge identique.

| Mesure | Ubuntu Server 22.04.5 | Windows Server 2022 |
|---|---|---|
| RAM allouée | 2 Go | 4 Go |
| Processeurs virtuels | 1 | 2 |
| Capacité disque virtuelle | 80 Go | 40 Go |
| Réseau | NAT, `enp0s3` : 10.0.2.15/24 | NAT |
| État du service / rôles | SSH active ; UFW actif | Gestionnaire de serveur ; 0 rôle installé |

Dans l’invité Ubuntu, `df -h /` a indiqué environ 5,3 Go utilisés sur une racine de 39 Go (15 %). Aucune mesure comparable d’espace utilisé dans le volume Windows n’a été relevée ; le chiffre VDI de 11,85 Go est la taille réelle du fichier sur l’hôte, pas une mesure de l’espace libre dans Windows.

### Ce que j’ai appris avec le terminal

`hostnamectl` affiche le hostname et la version du système. `ip addr` décrit les interfaces et adresses ; `enp0s3` a reçu 10.0.2.15 via DHCP. `systemctl is-active ssh` confirme l’état d’un service. `df -h /` présente l’occupation du système de fichiers en unités lisibles. `timedatectl` confirme le fuseau `Africa/Porto-Novo`. Enfin, `ufw status` a montré le pare-feu actif et l’autorisation du port 22/tcp.

![Capture 03 : validation Ubuntu](captures/03-validation-ubuntu.png)

*Capture 03 : hostname, version Ubuntu et adresse IP relevés pendant la validation.*

---

## 8. Incident volontaire : le hostname disparaît

Le 3 décembre 2026, avant la panne, `hostnamectl` indiquait `srv-ubuntu-cotonou`, `/etc/hostname` contenait ce nom et `/etc/hosts` liait 127.0.1.1 au serveur. La panne a été provoquée en renommant le fichier, puis en redémarrant :

```bash
sudo mv /etc/hostname /etc/hostname.casse
sudo reboot
```

| État normal | Après la panne |
|---|---|
| Invite `karim@srv-ubuntu-cotonou` | Invite `karim@localhost` |
| Static hostname : `srv-ubuntu-cotonou` | Static hostname : `n/a` ; transient : `localhost` |
| `/etc/hostname` présent | `/etc/hostname` absent ; `hostname.casse` présent |

L’hypothèse retenue était que le système ne trouvait plus le fichier qui fixe le nom permanent. `hostnamectl` et `ls /etc/host*` ont confirmé cette hypothèse. Une première commande répétée par erreur a affiché `cannot stat '/etc/hostname'`, sans modifier de fichier.

Réparation manuelle, sans restauration : `sudo mv /etc/hostname.casse /etc/hostname`, puis redémarrage. Le nom et l’invite sont revenus. La panne a ensuite été reproduite, la VM éteinte et le snapshot `avant-incident-j4` restauré ; `/etc/hostname` et `/opt/sonagri/scripts` étaient toujours présents après redémarrage.

![Capture 05 : incident hostname](captures/05-incident-hostname.png)

*Capture 05 : vérification après récupération : hostname normal et dossier `scripts` présent. Cette capture ne montre pas l’écran `localhost` ; le symptôme de la panne est consigné dans le tableau ci-dessus.*

---

## 9. Test de reconstruction chronométré

La VM Ubuntu et ses fichiers ont été supprimés dans VirtualBox. La reconstruction a été effectuée avec la procédure et l’ISO Ubuntu 22.04.5. Le chronomètre affiche **00:16:20,690** ; le téléchargement de l’ISO, préparé comme prérequis, n’est pas compris dans cette durée.

### Difficultés rencontrées et traitement

- Le nouveau profil VirtualBox pointait d’abord vers un VDI absent (`VERR_FILE_NOT_FOUND`). La référence manquante a été retirée et un VDI dynamique de 80 Go a été attaché au SATA.
- Après la recréation, SSH a refusé l’ancienne clé d’hôte stockée sous Windows. `ssh-keygen -R "[127.0.0.1]:2222"` a retiré uniquement cette entrée locale, puis la connexion SSH à la nouvelle VM a réussi.
- Avant d’activer UFW, la règle `sudo ufw allow ssh` a été ajoutée. UFW est actif et SSH est resté joignable.

La validation a confirmé Ubuntu 22.04.5 LTS, le hostname `srv-ubuntu-cotonou`, l’adresse `10.0.2.15/24`, SSH `active`, le fuseau `Africa/Porto-Novo` et une racine utilisée à 15 %. La VM a été arrêtée proprement et l’instantané final `etat-initial-propre` a été pris.

![Capture 06 : chronomètre](captures/06-reconstruction-chrono.png)

*Capture 06 : chronomètre arrêté à 16 min 20,690 s.*

![Capture 07 : snapshot final](captures/07-snapshot-final.png)

*Preuve complémentaire : snapshot final `etat-initial-propre` visible dans VirtualBox.*

---

## 10. Conclusion et état des livrables

À la question de M. Adjovi, le résultat mesuré est **16 min 20,690 s**. Il est inférieur à l’ordre de grandeur attendu de 20 à 35 minutes, mais supérieur au seuil de 15 minutes qui déclenche une vérification des étapes oubliées. Les validations, la connexion SSH, le nettoyage et la prise du snapshot ont tous été effectués ; la durée est donc rapportée telle que mesurée, sans correction.

La reconstruction aboutit et le snapshot est présent. Le premier échec sur le VDI révèle qu’il faut vérifier le disque attaché avant le premier démarrage ; cette vérification a été ajoutée à la procédure. Le résultat ne remplace pas une comparaison de performance sous charge : les chiffres présentés portent sur les ressources allouées et les mesures disponibles.

### Relecture par binôme

La relecture demandée n’a pas pu être faite : aucun binôme n’était disponible. Le présent rapport ne prétend pas qu’une relecture croisée a eu lieu. Les corrections apportées à la procédure viennent des difficultés constatées pendant la reconstruction guidée (nom exact de l’ISO et disque VDI manquant). Cette exigence reste à signaler au formateur.

### Éléments rassemblés dans `sprint-01/`

| Élément | État |
|---|---|
| [`procedure-ubuntu.md`](procedure-ubuntu.md) | ISO précisée ; dépannage VDI ajouté |
| [`journal-commandes.md`](journal-commandes.md) | J4 et J5 consignés, sans mot de passe |






# Sprint 01 : Installation, diagnostic et reconstruction

**Ubuntu Server 22.04.5 LTS · Windows Server 2022 · VirtualBox**

*IMeN · IRC | SPRINT 01 : Dossier d'installation et validation | 4 décembre 2026*

> ### Résultat de reconstruction : 16 min 20,690 s
>
> Ubuntu supprimé avec ses fichiers, recréé depuis l’ISO officielle, configuré, validé et sauvegardé par l’instantané `etat-initial-propre`.

Ce rapport présente l’environnement matériel, les choix d’installation, les deux VM, le diagnostic d’incident J4 et la reconstruction chronométrée J5. Les observations sont tirées des captures et commandes relevées pendant le travail.

- **Machine reconstruite :** `srv-ubuntu-cotonou`
- **Système :** Ubuntu Server 22.04.5 LTS
- **Snapshot final :** `etat-initial-propre`

---

## 1–3. Contexte, poste hôte et virtualisation

Sonagri doit disposer d’une base serveur fiable pour ses services informatiques. Le Sprint 1 met en place deux serveurs virtuels, Ubuntu et Windows Server, avant leur administration réseau. Au Sprint 2, Aïcha devra préparer les comptes de 200 salariés ; une création manuelle prendrait environ quatre jours.

### Poste utilisé

| Caractéristique | Valeur relevée |
|---|---|
| Modèle | HP EliteBook x360 1040 G8 Notebook PC |
| Processeur | Intel Core i7-1185G7, 11e génération, 3,00 GHz |
| Mémoire | 32,0 Go (31,7 Go utilisables) |
| Graphique | Intel Iris Xe Graphics |
| Stockage hôte | 477 Go, dont 341 Go utilisés au moment de la capture |

### Activation / vérification de la virtualisation

Dans le Gestionnaire des tâches Windows, onglet Performances puis Processeur, la ligne « Virtualisation : Activé » est visible. La machine exécute ensuite les deux invités VirtualBox, ce qui confirme que l’hyperviseur peut les démarrer.

![Capture 01 : virtualisation activée](captures/01-virtualisation-activee.png)

*Capture 01 : statut de virtualisation affiché comme activé dans Windows.*

---

## 4. Installation d’Ubuntu Server

L’ISO utilisée est `ubuntu-22.04.5-live-server-amd64.iso`. La VM est créée sous le nom `srv-ubuntu-cotonou`, avec 2 048 Mo de RAM, 1 processeur et un VDI de 80 Go à allocation dynamique. L’UEFI est désactivé ; l’adaptateur réseau est en NAT.

Le mode Ubuntu Server a été retenu pour une machine destinée aux services, sans interface graphique. Le disque entier avec LVM a été choisi pour conserver une configuration simple et permettre une extension ultérieure du volume. Sur 80 Go, l’installateur a créé une racine d’environ 39 Go et laissé environ 39 Go libres dans le groupe LVM. Le VDI dynamique limite l’espace hôte réellement utilisé tant que le disque invité n’est pas rempli.

Le profil installé est `karim` / `srv-ubuntu-cotonou`. OpenSSH est coché pendant l’installation ; aucun snap facultatif n’est ajouté. Le clavier est ensuite configuré en French / AZERTY, puis le système est mis à jour.

![Capture 02 : partitionnement](captures/02-installation-ubuntu-partitionnement.png)

*Capture 02 : résumé réel du partitionnement : `/` d’environ 39 Go, `/boot` de 2 Go et groupe LVM de 78 Go.*

**Incident de création du disque :** VirtualBox a d’abord signalé `VERR_FILE_NOT_FOUND` pour le VDI. L’entrée absente a été retirée, puis un nouveau VDI dynamique de 80 Go a été créé et attaché au contrôleur SATA. La procédure a été mise à jour avec ce diagnostic.

---

## 5. Installation de Windows Server

La VM `srv-win-cotonou` démarre sous Windows Server 2022 64 bits et affiche le Gestionnaire de serveur. Les rôles installés sont au nombre de zéro sur la capture : il s’agit donc d’une base prête à configurer, sans rôle serveur ajouté à ce stade.

| Réglage VirtualBox | Valeur relevée |
|---|---|
| Mémoire vive | 4 096 Mo |
| Processeurs | 2 |
| Disque SATA | 40 Go virtuels (11,85 Go occupés par le fichier VDI à la mesure disponible) |
| Réseau | Adaptateur 1 : NAT |
| Interface | Gestionnaire de serveur (Desktop Experience) |

Le choix de Windows Server 2022 fournit le second environnement serveur demandé. L’allocation plus élevée (4 Go et 2 processeurs) est conservée telle qu’elle a été configurée ; l’Ubuntu reçoit une allocation plus légère pour le même laboratoire.

![Capture 04 : Windows Server](captures/04-windows-server.png)

*Capture 04 : Windows Server 2022 démarré dans le Gestionnaire de serveur.*

---

## 6–7. Comparaison chiffrée et terminal Linux

Les données ci-dessous décrivent les ressources allouées dans VirtualBox. Elles ne sont pas une mesure de performance exécutée sous une charge identique.

| Mesure | Ubuntu Server 22.04.5 | Windows Server 2022 |
|---|---|---|
| RAM allouée | 2 Go | 4 Go |
| Processeurs virtuels | 1 | 2 |
| Capacité disque virtuelle | 80 Go | 40 Go |
| Réseau | NAT, `enp0s3` : 10.0.2.15/24 | NAT |
| État du service / rôles | SSH active ; UFW actif | Gestionnaire de serveur ; 0 rôle installé |

Dans l’invité Ubuntu, `df -h /` a indiqué environ 5,3 Go utilisés sur une racine de 39 Go (15 %). Aucune mesure comparable d’espace utilisé dans le volume Windows n’a été relevée ; le chiffre VDI de 11,85 Go est la taille réelle du fichier sur l’hôte, pas une mesure de l’espace libre dans Windows.

### Ce que j’ai appris avec le terminal

`hostnamectl` affiche le hostname et la version du système. `ip addr` décrit les interfaces et adresses ; `enp0s3` a reçu 10.0.2.15 via DHCP. `systemctl is-active ssh` confirme l’état d’un service. `df -h /` présente l’occupation du système de fichiers en unités lisibles. `timedatectl` confirme le fuseau `Africa/Porto-Novo`. Enfin, `ufw status` a montré le pare-feu actif et l’autorisation du port 22/tcp.

![Capture 03 : validation Ubuntu](captures/03-validation-ubuntu.png)

*Capture 03 : hostname, version Ubuntu et adresse IP relevés pendant la validation.*

---

## 8. Incident volontaire : le hostname disparaît

Le 3 décembre 2026, avant la panne, `hostnamectl` indiquait `srv-ubuntu-cotonou`, `/etc/hostname` contenait ce nom et `/etc/hosts` liait 127.0.1.1 au serveur. La panne a été provoquée en renommant le fichier, puis en redémarrant :

```bash
sudo mv /etc/hostname /etc/hostname.casse
sudo reboot
```

| État normal | Après la panne |
|---|---|
| Invite `karim@srv-ubuntu-cotonou` | Invite `karim@localhost` |
| Static hostname : `srv-ubuntu-cotonou` | Static hostname : `n/a` ; transient : `localhost` |
| `/etc/hostname` présent | `/etc/hostname` absent ; `hostname.casse` présent |

L’hypothèse retenue était que le système ne trouvait plus le fichier qui fixe le nom permanent. `hostnamectl` et `ls /etc/host*` ont confirmé cette hypothèse. Une première commande répétée par erreur a affiché `cannot stat '/etc/hostname'`, sans modifier de fichier.

Réparation manuelle, sans restauration : `sudo mv /etc/hostname.casse /etc/hostname`, puis redémarrage. Le nom et l’invite sont revenus. La panne a ensuite été reproduite, la VM éteinte et le snapshot `avant-incident-j4` restauré ; `/etc/hostname` et `/opt/sonagri/scripts` étaient toujours présents après redémarrage.

![Capture 05 : incident hostname](captures/05-incident-hostname.png)

*Capture 05 : vérification après récupération : hostname normal et dossier `scripts` présent. Cette capture ne montre pas l’écran `localhost` ; le symptôme de la panne est consigné dans le tableau ci-dessus.*

---

## 9. Test de reconstruction chronométré

La VM Ubuntu et ses fichiers ont été supprimés dans VirtualBox. La reconstruction a été effectuée avec la procédure et l’ISO Ubuntu 22.04.5. Le chronomètre affiche **00:16:20,690** ; le téléchargement de l’ISO, préparé comme prérequis, n’est pas compris dans cette durée.

### Difficultés rencontrées et traitement

- Le nouveau profil VirtualBox pointait d’abord vers un VDI absent (`VERR_FILE_NOT_FOUND`). La référence manquante a été retirée et un VDI dynamique de 80 Go a été attaché au SATA.
- Après la recréation, SSH a refusé l’ancienne clé d’hôte stockée sous Windows. `ssh-keygen -R "[127.0.0.1]:2222"` a retiré uniquement cette entrée locale, puis la connexion SSH à la nouvelle VM a réussi.
- Avant d’activer UFW, la règle `sudo ufw allow ssh` a été ajoutée. UFW est actif et SSH est resté joignable.

La validation a confirmé Ubuntu 22.04.5 LTS, le hostname `srv-ubuntu-cotonou`, l’adresse `10.0.2.15/24`, SSH `active`, le fuseau `Africa/Porto-Novo` et une racine utilisée à 15 %. La VM a été arrêtée proprement et l’instantané final `etat-initial-propre` a été pris.

![Capture 06 : chronomètre](captures/06-reconstruction-chrono.png)

*Capture 06 : chronomètre arrêté à 16 min 20,690 s.*

![Capture 07 : snapshot final](captures/07-snapshot-final.png)

*Preuve complémentaire : snapshot final `etat-initial-propre` visible dans VirtualBox.*

---

## 10. Conclusion et état des livrables

À la question de M. Adjovi, le résultat mesuré est **16 min 20,690 s**. Il est inférieur à l’ordre de grandeur attendu de 20 à 35 minutes, mais supérieur au seuil de 15 minutes qui déclenche une vérification des étapes oubliées. Les validations, la connexion SSH, le nettoyage et la prise du snapshot ont tous été effectués ; la durée est donc rapportée telle que mesurée, sans correction.

La reconstruction aboutit et le snapshot est présent. Le premier échec sur le VDI révèle qu’il faut vérifier le disque attaché avant le premier démarrage ; cette vérification a été ajoutée à la procédure. Le résultat ne remplace pas une comparaison de performance sous charge : les chiffres présentés portent sur les ressources allouées et les mesures disponibles.

### Relecture par binôme

La relecture demandée n’a pas pu être faite : aucun binôme n’était disponible. Le présent rapport ne prétend pas qu’une relecture croisée a eu lieu. Les corrections apportées à la procédure viennent des difficultés constatées pendant la reconstruction guidée (nom exact de l’ISO et disque VDI manquant). Cette exigence reste à signaler au formateur.

### Éléments rassemblés dans `sprint-01/`

| Élément | État |
|---|---|
