Auteur : ==🟣`Christian Tsague @ G1M1`==  
Date de debut : 2026-11-16
Statut :  ==🟢terminer==

# Rappel du TP 

**TP 14 — « Clés en Main » 

**Mission** : durcir l'accès SSH de ton PC et y accéder uniquement par clés. Tâches : désactiver l'authentification par mot de passe ; config clés ed25519 ; fail2ban sur le PC; test de rejet depuis le téléphone. Validation : connexion par mot de passe impossible, clés OK, fail2ban bannit un faux échec répété.  *source : [[Cyberdid_TPS/Catalogue-100-TPS-CK_237.pdf|Catalogue-100-TPS-CK_237]]*

## Pre-requit

Bonjour, Bon aprem et Bonsoir a vous bienvenue dans cette nouvelle docu.
celui-ci parle toujour du protocole SSH et vue que j'ai deja eu a faire une introduction dessus, a expliquer comment sa fonctionne, et comment le metre en place je vous pris si vous ne lavez pas encore fait de lire le fichier nomer [TERMUX & SSH](https://github.com/ChristianTsague/Donjon-100/tree/main/TP-01-termux-ssh) a l'interieur vous verez tout les pre-requit pour pouvoir evoluer normalement 

En faisant les tps j'avoue que je voulais evoluer en ordre et parcourir la liste normalement mais dans le feu de l'action je me suis retrouver a faire selon mes humeur du moment; Le durcissement ssh etant la suite logique de la precedente docu, je me suis dit que le mieu serais de poursuivre directement. autre chose j'aurais pus le metre directement dans la meme documentation mais je les deja publier sur #github sa vas me prendre des heure pour encore modifier donc on continue.

## Installation et constat

bon etant donner que ca vas carement faire des semaine que je n'ai plus toucher le premier reflexe est d'abord de voir si tout fonctionne toujour corectement en innitiant une conection c'est aussi un pretest pour verifier si j'ai bien assimiler vue que je n'ai plus testé donc

1. retester la conection ssh 

la je tien a precisé que je ne suis pas conecter sur le meme reseaux wifi que la derniere	fois et la derniere fois le mDNS ne marchais pas mais la ca prend du feu du Dieu je ne sais vraiment pas pourquoi la derniere fois ca faisais des caprices mais la 

![[Screenshot_2026-12-03-11-00-10-432_com.termux.jpg|312]]Putain c'est jolie ;)
bon si vous avez oublier la commande c'est 
```bash
ssh g1m1@pop-os.local # ne pas oublier que le pop-os c'est mon mDNS et le g1m1 c'est mon nom d'utilisateur 
```
donc tout marche place au durcissement encorre appeler  #hardening

je choisit de re-générer les mot de passe par sécuriter grace la commande 
```bash 
ssh-keygen -t ed25519 -C "g1m1@pop-os"
```
**`ssh-keygen`** : C'est l'outil standard de création, gestion et conversion des clés d'authentification pour le protocole SSH
**`-t ed25519`** : L'option `-t` définit le type d'algorithme. **Ed25519** est l'algorithme moderne recommandé aujourd'hui 
**`-C "g1m1@pop-os"`** : L'option `-C` ajoute un commentaire à la fin de la clé publique. Cela permet d'identifier facilement à qui appartient la clé ou de quel ordinateur elle provient (ici, l'utilisateur `g1m1` sur la machine `pop-os`) 
une fois fait suivez juste pour ne pas changer d'emplacement, cliquer juste sur #Enter 
je crois que c'est plus necessaire que je mete les capture vue que c'est le meme chose que la precedente documentation 

maintenant comme la derniere fois, il faut colier la clé sur la machine afin qu'elle puisse la reconnaitre a chaque fois 
```bash 
ssh-copy-id -i ~/.ssh/id_ed25519.pub nom_utilisateur@ip_du_pc #mais comme mysteriesement le mDNS refonctionne je vais plutot metre le nom du pc et pas l'adresse ip
```
ma commande ressemble donc a sa 
```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub g1m1@pop-os.local
```
et voila coté client le plus dure est fait place au renforcement sur le serveur (notre `pop-os`)
1. acceder au fichier de config et faire nos regle de securiter 
le fichier en question se nome sshd_config et le `d` est pour deamon en gros c'est comme ca que je fait la distinction entre une config client et serveur 
la commende est 

```bash
sudo nano /etc/ssh/sshd_config
```
 et modifier pour quil ressemble a ca 
 
```plaintext
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin prohibit-password
```
par modifier je veux dire ajouter ou decomenter si il y en a mais en commantaire 

et plus on redemare 

```bash
sudo systemctl restart ssh 
sudo systemctl status ssh #je sais pas pourquoi mais je kiff cette commande #je sais pas pourquoi mais je kiff cette commande 
```
bon le je viens de refaire une conection avec le mot de passe et ca a marcher je sais toujour pas pourquoi putain c'est senser refuser grace a la config qu'on a fait 
bon j'ai poser mon probleme a gemini et il m'a dit `Sur Pop!_OS (basé sur Ubuntu 22.04 / 24.04), la connexion par mot de passe reste souvent active même après avoir modifié `/etc/ssh/sshd_config` pour une raison précise : **les fichiers de surcharge dans `/etc/ssh/sshd_config.d/`** (notamment `50-cloud-init.conf` ou similaire) ont la priorité et réactivent `PasswordAuthentication yes``

enfait ca me fait penser qu'une fois sur le projet d'honeypod et siem j'ai eu le meme probleme avec la configuration d'adresse ip ce qui faisais que sur ubuntu server quand je configurais l'ip avec netplan, apres redemarage du pc le service `cloud init` reactivais directement et donc il falais desactiver le service pour que ca cesse de me casser les pied
donc je verifie si ce servise est en marche ici 
```bash 
└─➜ sudo systemctl status cloud init
Unit cloud.service could not be found.
Unit init.service could not be found.
```
le service n'existe pas c'est ce genre de probleme mais c'est pas le meme service qui gère donc on continue avec l'aproche de gemini

a. **Vérifier la configuration effective réellement chargée par SSH :** Lance cette commande sur ton PC Pop!_OS :

```bash 
sudo sshd -T | grep -E "passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication"
```
le resultat est le suivant 
```bash
pubkeyauthentication yes
passwordauthentication yes
kbdinteractiveauthentication no
```

b. **Identifier quel fichier impose `PasswordAuthentication yes`** :

```bash
sudo grep -rn "PasswordAuthentication" /etc/ssh/
```

resultat 

```bash
sudo grep -rn "PasswordAuthentication" /etc/ssh/
/etc/ssh/sshd_config:66:#PasswordAuthentication yes
/etc/ssh/sshd_config:88:# PasswordAuthentication.  Depending on your PAM configuration,
/etc/ssh/sshd_config:92:# PAM authentication, then enable this but set PasswordAuthentication
/etc/ssh/ssh_config:25:#   PasswordAuthentication yes
/etc/ssh/ssh_config:55:    PasswordAuthentication no
┌─[ G1M1 ]─[ ~ ]
```
en observant de plus pres je constate que c'est moi qui ai commi une erreur vue que dans `/etc/ssh/sshd_config` (ligne 66), la ligne `#PasswordAuthentication yes` est toujours **commentée**, donc OpenSSH garde son comportement par défaut qui est d'autoriser les mots de passe ce n'est pas une grosse boulette mais sans gemini j'allais un peut galérer a trouver 

on nettoie
```bash
sudo sed -i '/PasswordAuthentication no/d' /etc/ssh/ssh_config
```

puis on desactive le mot de passe 
```bash
echo -e "PasswordAuthentication no\nKbdInteractiveAuthentication no" | sudo tee /etc/ssh/sshd_config.d/00-disable-password.conf
```

resultat
```bash
PasswordAuthentication no
KbdInteractiveAuthentication no
┌─[ G1M1 ]─[ ~ ]
└─➜
```
et la je crois que tout est bon faisons juste un dernier demarage avec un
```bash 
sudo sshd -t && sudo systemctl restart ssh
```
![[Screenshot_2026-12-03-13-12-55-324_com.termux.jpg|313]]
C'est top quand tout fonctionne sans accros 

2. installation du detecteur de bruteforce 

pour le coup j'ai choisis fail2ban pour la simpliciter donc passons a l'installation 
bon je vais surrement pas vous aprendre a installer un paquet avec linux vous savez surement deja soit vous prenez la version .beb ou autre soit vous le faite directement via la terminal avec apt
```bash 
sudo apt update #pour metre a jour les registre 
sudo apt install fail2ban -y 
```
maintenant qu'il est installer chez vous il faut faire en sorte qu'il puisse demarer en mme temp que votre pc 
donc on utilise toujour systemctl mais avec le parametre `enable`
```bash 
sudo systemctl enable --now fail2ban
sudo systemctl status fail2ban #pour verifier le status 
```
normalement tout est bon pour le fonctionnement de fail2ban

il utilise une prison encore appeler `jail` c'est la qu'il envoie tout les personne (hote) suspet

et par défaut, la prison `sshd` de Fail2ban surveille l'unité systemd `sshd.service` et uniquement les échecs de mots de passe. Sur Pop!_OS (dans mon cas et aussi je crois pour tout ceux qui serons sur ubuntu), deux adaptations dans `/etc/fail2ban/jail.local` ont été nécessaires :
1. **Unité systemd :** Cibler `_SYSTEMD_UNIT=ssh.service` (nom réel du service sous Debian/Ubuntu) via le backend `systemd`.
2. **Mode `aggressive` :** L'authentification par mot de passe étant désactivée, les connexions sans clé valide sont coupées dès la phase `[preauth]` (`Connection closed by authenticating user`). Le `mode = aggressive` permet au filtre de comptabiliser ces rejets pré-authentification.
comment y remedier (selon gémini hein moi je suis deja éclater ca fait des heure que tape comme un malade)
 ```bash 
 ┌─[ G1M1 ]─[ ~ ]
└─➜ sudo tee /etc/fail2ban/jail.local > /dev/null << 'EOF'
[sshd]
enabled = true
port = ssh
mode = aggressive
backend = systemd
journalmatch = _SYSTEMD_UNIT=ssh.service + _COMM=sshd
maxretry = 3
findtime = 10m
bantime = 10m
EOF
┌─[ G1M1 ]─[ ~ ]
└─➜ sudo systemctl restart fail2ban
 ```
 cette syntaxe permet de corriger les probleme evoquer et donc de configurer le jail (la prison) pour le service sshd 
resultat une fois que vous aurer tentez de vous reconecter au service ssh depuis votre telephone, et qu'il y au rais une erreur, votre ip serais bani pour 10 min et pour verifier si c'est bien la cas la commande 
```bash 
sudo fail2ban-client status sshd
```
vous affichera le nbre de clien bani et le nbre de tentative ![[Screenshot_2026-12-03_14-30-09.png]]etant donner que je testais avec mon telephone et que donc il a ete bani pour 10 min si je veux le `debanir` je recherche d'abord son ip ici, il a l'ip ==192.168.1.176== donc la commande pour annuler le bancicement est 
```bash 
sudo fail2ban-client set sshd unbanip 192.168.1.176
```
vous pouvez verifier avec la commande 
```bash
sudo fail2ban-client status sshd**
```

## Journal des Incidents et Résolutions (TP 14 — Durcissement SSH)

Lors du passage à l'authentification exclusivement par clés cryptographiques (`ed25519`) et de la mise en place de Fail2ban entre le client Android (Termux) et le serveur Pop!_OS, cinq incidents techniques ont été rencontrés et résolus dans l'ordre suivant :

### 1. Échec de copie de la clé publique (`No such file`)
* **Problème :** La commande `ssh-copy-id -i ~/.ssh/id-ed25519.pub` a échoué avec l'erreur `failed to open ID file`.
* **Cause :** Erreur de syntaxe sur le nom du fichier généré par `ssh-keygen` (utilisation d'un tiret `-` au lieu d'un underscore `_`).
* **Solution :** Cibler le nom exact du fichier (`~/.ssh/id_ed25519.pub`), puis enregistrer la clé publique dans `~/.ssh/authorized_keys` sur le serveur et appliquer les permissions strictes exigées par OpenSSH (`chmod 700 ~/.ssh` et `chmod 600 ~/.ssh/authorized_keys`).

### 2. Persistance de l'authentification par mot de passe
* **Problème :** Le serveur acceptait toujours les connexions par mot de passe malgré la modification de `/etc/ssh/sshd_config`.
* **Cause :** La directive `#PasswordAuthentication yes` était restée commentée dans `/etc/ssh/sshd_config` (comportement par défaut actif) et `PasswordAuthentication no` avait été placé par erreur dans `/etc/ssh/ssh_config` (configuration du client SSH et non du démon serveur).
* **Solution :** Nettoyage de `/etc/ssh/ssh_config`, création d'un fichier de surcharge prioritaire `/etc/ssh/sshd_config.d/00-disable-password.conf` contenant `PasswordAuthentication no` et `KbdInteractiveAuthentication no`, validation de la syntaxe (`sudo sshd -t`) et redémarrage du service (`sudo systemctl restart ssh`).

### 3. Absence de détection des attaques par Fail2ban (`Total failed: 0`)
* **Problème :** Les tentatives de connexion rejetées n'incrémentaient pas les compteurs de la prison `sshd` dans `fail2ban-client status sshd`.
* **Cause :** Deux paramètres par défaut inadaptés à Pop!_OS et au durcissement par clé :
  1. Fail2ban surveillait l'unité `_SYSTEMD_UNIT=sshd.service` alors que le service se nomme `ssh.service` sous Debian/Ubuntu/Pop!_OS.
  2. L'authentification par mot de passe étant désactivée, les connexions sans clé sont coupées dès la phase `[preauth]` (`Connection closed by authenticating user`), ignorées par le filtre standard.
* **Solution :** Configuration de `/etc/fail2ban/jail.local` avec `backend = systemd`, `journalmatch = _SYSTEMD_UNIT=ssh.service + _COMM=sshd` et activation de `mode = aggressive` (avec `maxretry = 3`, `findtime = 10m`, `bantime = 10m`).

### 4. Auto-bannissement de l'IP cliente lors des tests (`Connection refused`)
* **Problème :** Après 3 tentatives de test rejetées, la connexion légitime avec la clé `ed25519` depuis Termux a été bloquée (`Connection refused`).
* **Cause :** Fail2ban a correctement détecté le dépassement du seuil (`maxretry = 3`) depuis l'adresse IP du téléphone (`192.168.1.176`) et l'a bannie pour 10 minutes.
* **Solution :** Levée manuelle du bannissement sur le serveur via `sudo fail2ban-client set sshd unbanip 192.168.1.176` après avoir capturé la preuve de fonctionnement.

### 5. Instabilité mDNS (`.local`) et rejet d'empreinte hôte (`Host key verification failed`)
* **Problème :** La résolution `pop-os.local` a échoué (`Could not resolve hostname`) et la première connexion directe via l'IP (`192.168.1.159`) a avorté.
* **Cause :** Instabilité de la résolution mDNS sur Android et validation ignorée lors de l'enregistrement initial de l'empreinte ED25519 du serveur dans `~/.ssh/known_hosts`.
* **Solution :** Connexion directe via l'adresse IP locale du serveur (`ssh -i ~/.ssh/id_ed25519 g1m1@192.168.1.159`) en confirmant explicitement `yes` à l'invite d'empreinte.

ceci marque la fin de cette documentation j'espère qu'elle vous aura été utile je m'excuse d'avance si il y a des incoherence ou imcomprehension je vous pris de me dire si c'est le cas et surtout bon aprentissage 

                                                    <Christian_Tsague@G1M1>
