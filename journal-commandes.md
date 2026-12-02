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
- Arborescence `/opt/sonagri/scripts/` : créée et vérifiée.
