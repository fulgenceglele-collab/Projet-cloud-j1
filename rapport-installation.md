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
| [`procedure-ubuntu.md`](procedure-ubuntu.md) | ISO précisée ; dépannage VDI ajouté |
| [`journal-commandes.md`](journal-commandes.md) | J4 et J5 consignés, sans mot de passe |
| [`schema-lab.png`](schema-lab.png) | Schéma généré à partir des réglages confirmés |
| [`captures/`](captures/) `01` à `06` | Virtualisation, partitionnement, validation, Windows Server, incident, chronomètre |
| Snapshot `etat-initial-propre` | Visible dans la capture complémentaire 07 |

**Réponse finale :** la procédure a permis de reconstruire et valider la VM Ubuntu. Les points de dépannage observés ont été ajoutés à la documentation afin que la prochaine reconstruction soit plus directe.
