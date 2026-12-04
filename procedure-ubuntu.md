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
