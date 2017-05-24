# Configuration d'un serveur VoIP avec Asterisk

## Introduction
La voix sur IP (*Voice over IP*) est un service qui sert à avoir un service téléphonique en passant par une connexion internet et non une compagnie téléphonique. Ce genre de service permet de faciliter la téléphonie au sein d'une entreprise.  

## Installation 


sudo docker run --name voip -t -i -p 5060:5060/udp -p 5060:5060 -v /srv/docker/asterisk/config/:/etc/asterisk/ -v /srv/docker/asterisk/voicemail/:/var/spool/asterisk/voicemail/ ubuntu
sudo docker exec -ti  voip bash
> ds container
apt-get update && apt-get upgrade
apt-get install build-essential libxml2-dev libncurses5-dev linux-headers- uname -r libsqlite3-dev libssl-dev
apt-get install wget -y
apt-get install vim



apt-get install uuid-dev
apt-get install libjansson-dev