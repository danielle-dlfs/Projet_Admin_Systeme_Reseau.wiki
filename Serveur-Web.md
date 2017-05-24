# Configuration du serveur web avec NGINX

## Introduction 

## Installation 
Nous nous sommes basés sur l'image de base de Nginx.   
> `sudo docker pull nginx` 
  
Nous avons ensuite configuré le conteneur afin qu'il écoute sur les ports 80 et 443 en créant un volume pour accéder à notre conteneur directement via notre VPS.  
> `sudo docker run --name nginx -p 80:80 -p 443:443 -v /srv/docker/nginx:/usr/share/nginx/html:rw -d nginx`  
  
## Configuration 
> `sudo docker exec -ti nginx bash`  

 