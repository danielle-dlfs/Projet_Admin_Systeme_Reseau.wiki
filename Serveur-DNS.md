# Configuration du serveur DNS avec BIND9

## Introduction

Le service DNS (Domain Name Service) est un service TCP/IP permettant la correspondance entre un nom de domaine qualifié (FQDN : Fully Qualified Domain Name) et une adresse IP, dans ce cadre ci, www.wt15.ephec-ti.be à l'adresse 79.137.39.21. Ainsi, grâce à DNS, il n'est pas nécessaire de se souvenir des adresses IP.

## Installation 
Nous avons tout d'abord sélectionné l'image qui correspondait au mieux à nos besoins :   

[sameersbn/bind](https://hub.docker.com/r/sameersbn/bind/)  

Ce dockerfile va créer un container DNS Bind9 et mettre en place une interface web WebMin pour une configuration facilitée.  


Pour construire l'image (cfr la documentation de celle-ci), voici ce que nous avons fait :  

<pre><code>sudo docker pull sameersbn/bind:latest`</code></pre>

Nous avons ensuite fait la commande run pour lancer le container.  
<pre><code>docker run --name bind9 -d --restart=always \  
    --publish 53:53/udp --publish 53:53/tcp --publish 10000:10000 \   
    --volume /srv/docker/bind:/data \  
    --env ROOT_PASSWORD=SecretPassword \
  sameersbn/bind:latest</code></pre> 


//TODO expliquer les != parametres  

La commande suivante permet de renter dans le container en mode invite de commande:  
<pre><code>sudo docker exec -it bind9 bash</code></pre>  
## Configuration

### Fichier de zone

Pour faire de Bind9 un serveur maitre et ajouter une zone, nous avons éditer le fichier `/srv/docker/bind/bind/etc/named.conf.local`  
<pre><code>  
zone "wt15.ephec-ti.be" {
    type master;
    file "/etc/bind/db.wt15.ephec-ti.be";
};
</code></pre> 

Nous avons créé le fichier de zone `srv/docker/bind/bind/etc/db.wt15.ephec-ti.be`  
<pre><code>
 ; FICHIER DE ZONE POUR LE DOMAIN wt15.ephec-ti.be.


$TTL 604800
$ORIGIN wt15.ephec-ti.be.

@    IN    SOA    ns.wt15.ephec-ti.be. admin.wt15.ephec-ti.be. (
                  2017042601 ; Serial (today)
                  86400      ; Refresh (1 jour)
                  300        ; Retry (5 min)
                  25292000   ; Expire (1 mois)
                  604800     ; Negative Cache TTL
 )

@    IN    NS     ns

ns         IN    A    79.137.39.21
www        IN    A    79.137.39.21
b2b        IN    A    79.137.39.21
intranet   IN    A    79.137.39.21
</code></pre>
// TODO : expliquer les lignes 

Dernière étape : rechargement du container 
<pre><code>sudo docker restart bind9</code></pre>

NB : envoyer le glue record par mail pour la finalisation du serveur DNS   
## Verification 

Pour verifier que tout soit correctement configurer, voici une liste non-exhaustive de commande à exécuter : 
`docker logs bind9`  
`dig www.wt15.ephec-ti.be`  
`docker restart bind9`  
`dig @172.17.0.2 ns.wt15.ephec-ti.be`  
`dig @ns12.ovh.net -t NS wt15.ephec-ti.be`  
`dig -t NS wt15.ephec-ti.be`  

 
 
 
 






