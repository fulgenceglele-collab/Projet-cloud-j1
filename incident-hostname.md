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
