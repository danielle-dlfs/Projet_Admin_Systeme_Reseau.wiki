# Configuration d'un serveur VoIP avec Asterisk
## Introduction

La voix sur IP (_Voice over IP_) est un service qui sert à avoir un service téléphonique en passant par une connexion internet et non une compagnie téléphonique. Ce genre de service permet de faciliter la téléphonie au sein d'une entreprise.

## Installation 

### Création du contenaire 

Idée : contenaire d'une image ubuntu où on y installe Asterisk

`docker pull ubuntu`

<pre><code>sudo docker run --name voip -it \  
-p 5060:5060/udp \  
-p 5060:5060 \  
-v /srv/docker/asterisk/config/:/etc/asterisk/ \  
-v /srv/docker/asterisk/voicemail/:/var/spool/asterisk/voicemail/ \  
ubuntu
</code></pre>

`sudo docker exec -ti voip bash` 

### Préparation à l'installation  

On update et upgrage la distribution de l'image (sans cela, impossibilté de télécharger les fichiers qui suivent)

> `apt-get update && apt-get upgrade`  

On installe les ressources qui seront nécessaires pour Asterisk

>  apt-get install build-essential libxml2-dev libncurses5-dev linux-headers- uname -r libsqlite3-dev libssl-dev libjansson-dev uuid-dev 

On installe d'autres outils  

> `apt-get install wget vim `  

On télécharge la dernière version d'Astérisk (cfr site officiel [ici]() )

> `wget http://downloads.asterisk.org/pub/telephony/asterisk/releases/asterisk-14.4.0.tar.gz`  

### Installation d'Asterisk   

On extrait le fichier  

> `tar xvzf asterisk-14.4.0.tar.gz`  


//TO DO expliquer les parametres ??  

On compile les fichiers d'Asterisk  
> `cd asterisk-14.4.0` 
> `./configure`


On intègre les modifications à l'installation

> `make`  
> `make install`  
> `make samples`  
> `make config`  

On démarre le serveur asterisk

> `cd /etc/init.d/`  
> `asterisk start`  

Pour vérifier le fonctionnement, on entre dans la console d'Asterisk 

> `asterisk -cvvvvvvvvvvr

Les commandes utiles dans cette console :  
- reload
- sip show users


### Configuration d'Asterisk et créations d'utilisateurs

Pour configurer le serveur, on modifie les fichiers suivants (situé dans /etc/asterisk) :
 - _sip.conf_ : configuration générale d'Asterisk
 - _users.conf_ : configuration des utilisateurs
 - _extensions.conf_ : configuration du Dialplan

Vous trouverez nos fichiers de configurations ici.


[6002] –> Numéro SIP
type=friend –> type d’objet SIP, friend = utilisateur
host=dynamic –> Vous pouvez vous connecter à ce compte SIP a partir de n’importe quelle adresse IP
dtmfmode=rfc2833 –> type de rfc utilisé
disallow=all –> Désactivation de tous les codecs
allow=ulaw –> Activation du codec µlaw
fullname = Albert DUPONT –> Prénom et NOM de l’utilisateur (ce qui sera afficher sur le téléphone lors d’un appel)
username = adupont –> Nom d’utilisateur
secret=secret –> Mot de passe du compte SIP
context = work –> Contexte (utile dans le fichier extensions.conf)



On peut configurer un compte SIP à partir de n'importe quel client SIP : 

Sous Windows et MacOS : X-LITE
Sous Android : CSipSimple


(mettre screen de X LITE ET CSIPSIMPLE)

## Dialplan

### Droit

[ ] La secrétaire peut appeler et être appelée par tout les départements de l'entreprise

[ ] La secrétaire a la possibilité de rediriger les appels vers un numéro spécifique

[ ] Les ouvriers peuvent appeler et être appelés par tous les départements de l'entreprise

[ ] Les comptables peuvent appeler et être appelés par tous les départements de l'entreprise

[ ] Les comptables ne peuvent pas appeler la direction

[ ] Les comptables disposent d'un numéro qui fait sonner tous les téléphones du service comptable

[ ] Les commerciaux peuvent appeler et être appelés par tous les départements de l'entreprise

[ ] Les commerciaux ne peuvent pas appeler la direction

[ ] La direction peut appeler et être appelée par tous  les départements de l'entreprise

[ ] Le personnel dispose d'une messagerie personnelle

### Légende 

Les secrétaires numéros de 100 à 198 (199 => messagerie)  
Les ouvriers numéros de 200 à 298 (299 => messagerie)  
Les comptables numéros de 300 à 398 (399 => messagerie)  
Les commerciaux numéros de 400 à 498 (499 => messagerie)  
La direction numéros de 500 à 598 (599 => messagerie)  
