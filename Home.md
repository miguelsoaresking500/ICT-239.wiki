
# Documentation ICT-239

### Install DEBIAN
Boot sur le support
Configurez votre ordinateur pour qu’il démarre sur le support d’installation. Au moment du boot, vous avez accès à une ligne de commande permettant de lancer l’installation en sélectionnant Install et en appuyant sur Entrée.

Choix des langues et pays
Trois écrans vous permettent de choisir :

La langue utilisée par le processus d’installation. Naviguez avec les flèches, sélectionnez Anglais et appuyez sur Entrée pour continuer. Dans la suite, c’est le Anglais qui sera utilisé.
Selon la langue initiale choisie, Debian vous demande ensuite dans quel pays vous vous situez. C’est utile, car c’est ainsi que sont positionnées les variables locales : format de date, d’heure, encodage des caractères, formats numériques et monétaires, etc. Sélectionnez Suisse et appuyez sur Entrée pour continuer.
Enfin, choisissez votre type de clavier. Pour la Suisse, c’est Suisse romand
Paramètres du réseau
Les trois étapes suivantes concernent les informations réseaux de base. Si l’installateur n’a pas réussi à configurer la carte réseau par DHCP, il vous demandera de saisir les informations de base :

Adresse IP
Masque de sous réseau
Passerelle par défaut
DNS
Puis vous devez saisir un nom d’hôte (le nom de la machine sur le réseau) et le nom du domaine.

Saisissez le nom d’hôte et appuyez sur Entrée pour continuer.
Comme votre machine n’appartient à auccn domaine, laissez le champ Domaine vide et appuyez sur Entrée pour continuer.

Sélectionnez Manuel et appuyez sur Entrée pour continuer.
Sélectionnez le disque (sda) et appuyez sur Entrée pour continuer.
Fait-il créer une nouvelle table des partitions sur ce disque ? Sélectionnez OUI et appuyez sur Entrée pour continuer.


## Création de la partition SWAP
Traditionnellement, on crée une partition avec un système de fichiers de type Swap de taille double ou triple de la taille de la mémoire vive quand celle-ci est inférieure à 256 Mo ou égale à la taille de la mémoire vive quand celle-ci est supérieure ou égale à 256 Mo.

### Cette partition est appelée partition de swap ou d'échange.

Sélectionnez Espace libre et appuyez sur Entrée pour continuer.
Sélectionnez Créer une nouvelle partition et appuyez sur Entrée pour continuer.
Entrez la valeur 512M et appuyez sur Entrée pour continuer.
Sélectionnez Primaire et appuyez sur Entrée pour continuer.
Sélectionnez Début et appuyez sur Entrée pour continuer.
Sélectionnez Utiliser comme et appuyez sur Entrée pour continuer.
Sélectionnez espace d'échange (swap) et appuyez sur Entrée pour continuer.
Sélectionnez Fin du paramétrage de cette partition et appuyez sur Entrée pour continuer.

## Création de la partition / (racine)
### La partition racine / est la partition qui contiendra le système et tous ses composants (programmes, paramètres systèmes, etc.)

Sélectionnez Espace libre et appuyez sur Entrée pour continuer.
Sélectionnez Créer une nouvelle partition et appuyez sur Entrée pour continuer.
Entrez la valeur 10 GB et appuyez sur Entrée pour continuer.
Sélectionnez Primaire et appuyez sur Entrée pour continuer.
Sélectionnez Début et appuyez sur Entrée pour continuer.
Sélectionnez Utiliser comme et appuyez sur Entrée pour continuer.
Sélectionnez système de fichiers journalisés ext4 et appuyez sur Entrée pour continuer.
Contrôlez la valeur Point de montage soit égale à /
Sélectionnez Indicateur d'amorçage et appuyez sur Entrée. La valeur va passer à présent.
Sélectionnez Fin du paramétrage de cette partition et appuyez sur Entrée pour continuer.

## Création de la partition /home
### La partition /home est la partition qui va contenir les données des utilisateurs.


Sélectionnez Espace libre et appuyez sur Entrée pour continuer.
Sélectionnez Créer une nouvelle partition et appuyez sur Entrée pour continuer.
Laissez la valeur proposée et appuyez sur Entrée pour continuer.
Sélectionnez Primaire et appuyez sur Entrée pour continuer.
Sélectionnez Utiliser comme et appuyez sur Entrée pour continuer.
Sélectionnez système de fichiers journalisés ext4 et appuyez sur Entrée pour continuer.
Contrôlez la valeur Point de montage soit égale à /home
Sélectionnez Fin du paramétrage de cette partition et appuyez sur Entrée pour continuer.

Sélectionnez Terminer le partitionnement et appliquer les changements et appuyez sur Entrée pour continuer.
Faut-il appliquer les changements sur les disques ? Sélectionnez Oui et appuyez sur Entrée pour continuer.


Faut-il analyser un autre CD ou DVD? Sélectionnez Non et appuyez sur Entrée pour continuer.
Faut-il continuer sans miroir sur le réseau ? Sélectionnez Oui et appuyez sur Entrée pour continuer. Nous le configurons plus tard.
L'installateur charge les listes de paquets, puis vous demande si vous souhaitez participer aux statistiques d'utilisation des paquets.

Souhaitez-vous participer à l'étude statistique ? Sélectionnez Non et appuyez sur Entrée pour continuer. Nous le configurons plus tard.

Sélection des logiciels : À l'aide de la barre d'espace désélectionnez. Appuyez sur Entrée pour continuer

Ensuite, il procède à l'installation de nombreux paquets de base. Vous n'avez rien à faire pendant le déroulement de cette étape, qui prend quelques bonnes minutes.

Installer le programme de démarrage GRUB ? Sélectionnez Oui et sélectionnez /dev/sda

Il n’y a plus qu’à rebooter.

### Site miroir de Debian

Debian est distribuée (copiée) sur des centaines de serveurs sur la Toile. L'utilisation d'un serveur proche devrait augmenter la vitesse de téléchargement et également réduire la charge de nos serveurs centraux et de la Toile tout entière.

     nano /etc/apt/sources.list
Commentez toutes les lignes du fichier en rajoutant le caractère # au début de la ligne et rajouter la ligne suivant à la fin du fichier.

    deb http://debian.ethz.ch/debian stable main contrib non-free
Exécutez la commande suivante afin de mettre à jour votre nouveau dépôt ainsi que votre distribution.

     apt-get update && apt-get upgrade

### Install SSH

Installation du SSH
SSH signifie Secure SHell. C'est un protocole qui permet de faire des connexions sécurisées (i.e. chiffrées) entre un serveur et un client SSH.

Installer un serveur SSH permet aux utilisateurs d'accéder au système à distance, en rentrant leur login et leur mot de passe (ou avec un mécanisme de clefs). Cela signifie aussi qu'un pirate peut essayer d'avoir un compte sur le système (pour accéder à des fichiers sur le système ou pour utiliser le système comme une passerelle pour attaquer d'autres systèmes) en essayant plein de mots de passes différents pour un même login (il peut le faire de manière automatique en s'aidant d'un dictionnaire électronique). On appelle ça une attaque en force brute.

Il y a donc trois contraintes majeures pour garder un système sécurisé après avoir installé un serveur SSH :

avoir un serveur SSH à jour au niveau de la sécurité, ce qui doit être le cas si vous faites consciencieusement les mises à jour de sécurité en suivant la procédure Debian

que les mots de passes de TOUS les utilisateurs soient suffisamment complexes pour résister à une attaque en force brute

surveiller les connexions en lisant régulièrement le fichier de log /var/log/auth.log

Pour pouvoir vous connecter à distance, vous pouvez maintenant installer le serveur SSH :

    apt-get install openssh-server
L'installation comporte une étape de génération des clefs de chiffrement. Finalement, le serveur SSH se lance.

Notez l'adresse IP de votre serveur à l'aide de la commande

    ip addr

### Schèma infrastructure ICT-239

!["schèma infrastructure ICT-239"](SchemaInfra_239.png)

#### Savoir le Hash d'un ficher (ISO DEBIAN) 

CertUtil -hashfile debian-11.2.0-amd64-netinst.iso sha512

Hachage SHA512 de debian-11.2.0-amd64-netinst.iso :
c685b85cf9f248633ba3cd2b9f9e781fa03225587e0c332aef2063f6877a1f0622f56d44cf0690087b0ca36883147ecb5593e3da6f965968402cdbdf12f6dd74

### AD User admin

root# sudo adduser admin

introduire le password désiré

en root : sudo usermod -a -G sudo admin

su - admin pour ce connecter au utilisateur Sudo

sudo nano -w /etc/sudoers

#### Ne pas demander de mot de pass

admin ALL=(ALL) NOPASSWD: ALL

## Installation d'un serveur SSH avec authorisation via certificats



se connecter avec apacheadmin 
apt-get install openssh-server
ssh-keygen -t rsa -b 4096
ssh-copy-id apacheadmin@192.168.126.130
copier le clé id_rsa de la machine linux sur le poste qui doit se connecter



### Desactivation du SSH par mot de passe



nano /etc/ssh/sshd_config



PasswordAuthentication --> no
ChallengeResponseAuthentication --> no
UsePAM --> no



Le service doit être redemarre pour que les changements s'appliquent



systemctl restart ssh


To Change the language we need to use the following command in root:



export LANG=en_US.UTF-8



export LANGUAGE=en_US.UTF-8



export PATH=$PATH:/usr/sbin



dpkg-reconfigure locales





Select EN US UTF-8

If your language does not appear, choose C.UTF-8 instead

Reboot you Debian machine and your language will be automatically used.