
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

## Create a new user account named `apacheadmin`

To crate a new user account, we need to use the following command:



```

/sbin/adduser username

```

In our case we will create a new user named `apacheadmin` so the command will be:



```

/sbin/adduser apacheadmin

```

For the password, we will use the password : `Pa$$w0rd`



We need to add apacheadmin to the admin group with the following command:



```

/sbin/usermod -aG sudo apacheadmin

```



Add apacheadmin to the sudo group by adding the following line to the visudo file:



```

sudo visudo

```

Add this line to the visudo file:

```

apacheadmin ALL=(ALL) NOPASSWD:ALL

```



## Add a SSH key to avoid connexion



We need to generate a ssh key with the following software:  



Puttygen generate key and move the mouse on the window  



Save private key somewhere secured  



Create a directory with the user apacheadmin named `.shh` in /home/apacheadmin  



change right of `.shh` with the following command:

```

chmod 700

```



In the `.shh` directory create a file named `authorized_keys` and past in it the public you've just generated



change right of `authorized_keys` with the following command:

```

chmod 600

```



Save the file and go on putty connection/SSH/Auth and private key click on browse, select your key you've saved



Try to login with putty with adminapache



## Remove the password for SSH login



Use this command to remove the password:

```

nano /etc/ssh/sshd_config

```

In the file edit to change these values :

```

PasswordAuthentication --> no

ChallengeResponseAuthentication --> no

UsePAM --> no

```

After save the file

# Installation d'Apache2

### Installation d'Apache2
Installez le serveur web Apache2

     apt-get install apache2
Quels paquets prérequis seront installés en même temps que le serveur ?

Et voilà c'est fait ! Vous avez installé Apache sur votre serveur Linux.

### Contrôles
Partons du principe que tout s'est bien passé.

Connectez-vous au serveur Apache depuis le navigateur de votre poste de travail en tapant dans la barre d'adresse http ://nom_du_serveur

### Navigateur Lynx
Installez Lynx, un navigateur textuel

	apt-get install lynx
Lancez Lynx sur localhost. Qu’affiche-t-il ?

Si tout va bien, vous aurez le même message que dans la page vue précédemment:

Debian Logo Apache2 Debian Default Page
   It works!
   
### Dossiers et fichiers
Tous les fichiers de configuration de Apache2 sont dans le dossier /etc/apache2

apache2.conf est le fichier principal de configuration c'est à partir de lui que tous les autres fichiers sont chargés ;
ports.conf contient la directive listen qui spécifie les adresses et les ports d'écoutes ;
envvars contient les variables d'environnement du serveur apache2;
magic il s’agit du fichier de configuration du module mod_magic_mime qui définit le comportement du serveur vis-à-vis de certains fichiers.
mods-available contient la liste des modules d'apache installés
mods-enabled celle des modules utilisés
sites-available contient la liste des vhosts installés
sites-enabled celle des vhosts utilisés
conf-available contient la liste des configurations tierces installées
conf-enabled celle des configurations utilisées

### Modules
Utiliser la commande apache2ctl -t -D DUMP_MODULES pour lister les modules apache2 chargés ?

### Logs
Les vérifications du bon fonctionnement de votre serveur peuvent se faire au travers ses fichiers de log :

tail /var/log/syslog
tail /var/log/apache2/access.log
tail /var/log/apache2/error.log
Observez l'activité sur votre serveur en temps réel. Ouvrez une nouvelle fenêtre terminal dans laquelle vous tapez tail -f /var/log/apache2/access.log

### Documentation d'Apache
Installez la documentation d'Apache localement

  apt-get install apache2-doc
Comment accéder à cette documentation et où se trouvent les pages HTML de la documentation que vous venez d'installer ?

  more /etc/apache2/conf-enabled/apache2-doc.conf
  
 ### Démarrer et arrêter un serveur Apache
#### Arrêt du deamon
#### Arrêtez votre serveur Apache.

  /etc/init.d/apache2 stop
#### Contrôlez que votre serveur est réellement arrêté.

  ps aux | grep apache
#### Si cela ne marche toujours pas, vous pouvez tenter d'arrêter Apache brutalement :

  killall apache

#### Démarrage du deamon
#### Démarrez votre serveur Apache.


  /etc/init.d/apache2 start
Contrôlez que votre serveur a réellement démarré.


  ps aux | grep apache
#### Redémarrage du deamon
#### Redémarrez votre serveur Apache.

  /etc/init.d/apache2 restart
 
## Commandes utilies
 
     apache2ctl stop -> stop apache server
     apache2ctl start -> start apache server
     apache2ctl restart -> restart apache server
     apache2ctl configtest -> check apache server config
     apache2ctl graceful ->  Gracefully restarts the Apache daemon by sending it a SIGUSR1. If the daemon is not running, it is started. This differs from a normal restart in that currently openconnections are not aborted. A side effect is that oldlog files will not be closed immediately.
     apache2ctl graceful-stop -> Gracefully stops the Apache httpd daemon
     apache2ctl status -> shows the status of apache server
     apache2ctl fullstatus -> shoes the full status of apache server

    $ lynx http://localhost/server-status ->

     /etc/init.d/apache2 reload ->