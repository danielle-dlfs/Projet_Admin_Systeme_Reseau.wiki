# Configuration d'un serveur VoIP avec Asterisk

## Introduction
La voix sur IP (*Voice over IP*) est un service qui sert à avoir un service téléphonique en passant par une connexion internet et non une compagnie téléphonique. Ce genre de service permet de faciliter la téléphonie au sein d'une entreprise.  

## Installation 

Pour installer la VoIP, nous nous sommes très fortement inspiré de ce [tutoriel](https://www.purplesrl.com/en/making-calls-using-asterisk-docker/) 
En premier lieu, nous avons mis en place l'image docker suivante :   
> ```sudo docker pull cleardevice/docker-cert-asterisk13-ubuntu```  

Nous lançons ensuite le container :  
> ```sudo docker run --restart=always --privileged --name asterisk01 -d -p 5060:5060 -p 5060:60/udp -p 8000-8100:8000-8100 -v /srv/docker/asterisk:/etc/asterisk cleardevice/docker-cert-asterisk13-ubuntu``` 

//TODO : epxliquer les parametres  
## Configuration   
Pour la configuration, il suffit de modifier ces trois fichiers : *sip.conf*, *rtp.conf* et *extensions.conf*.   
- 
Nous allons utiliser une petite astuce pour récupérer les fichiers de configurations.

sudo docker exec -ti asterisk bash :
dans le contenaire : apt-get update   
apt-get install asterisk -y  
on sort du container (exit)
on supprime le container : docker kill asterisk; docker rm asterisk; 
on re run (meme commande) 

Pour configurer les comptes Sip, nous devrons modifier les fichiers mentionnés ci-dessus afin que nous devions d'abord déplacer les fichiers par défaut et en créer de nouveaux.
> sudo mv sip.conf sip.sample  
> sudo mv extensions.conf extensions.sample  
> sudo mv rtp.conf rtp.sample

docker exec -ti asterisk asterisk -rvvvvv
380c605cbf02*CLI>sip reload
380c605cbf02*CLI>dialplan reload
380c605cbf02*CLI>sip show peers

 