# Configuration du serveur web avec NGINX

## Introduction 

## Installation 
Nous nous sommes basés sur l'image de base de Nginx.   
> `sudo docker pull nginx` 
  
Nous avons ensuite configuré le conteneur afin qu'il écoute sur les ports 80 et 443 en créant un volume pour accéder à notre conteneur directement via notre VPS.  
> `sudo docker run --name nginx -p 80:80 -p 443:443 -v /srv/docker/nginx:/usr/share/nginx/html:rw -d nginx`  
  
## Configuration 
Pour accéder à notre conteneur, il suffit de taper la commande suivante :  
> `sudo docker exec -ti nginx bash`  
  
Nginx comprend un fichier nommé "nginx.conf". La version de base, c'est à dire celle obtenue avec l'image officielle de Nginx, nous convient dans le cadre de cet exercice.  
<pre><code>user  nginx;
worker_processes  1;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;

events {
    worker_connections  1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}</code></pre>
  
Le serveur web nécessitait trois sites : un site de base, un site commercial et un intranet. Chacun de ses sites on eu leur propre fichier de configuration, placés dans un dossier "conf.d". Les sites eux même sont placés dans un dossier "sites".  
> www.conf : 
<pre><code>server {
    listen 80;
    server_name  wt15.ephec-ti.be www.wt15.ephec-ti.be;

    root /usr/share/nginx/www;
    index index.html;

    error_page 500 502 503 504  /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }

    location ~ /\. {
        deny all;
    access_log off;
    log_not_found off;
    }
}</code></pre>
  
> b2b.conf :  
<pre><code>server {
    listen 80;
    server_name  b2b.wt15.ephec-ti.be;

    root /usr/share/nginx/b2b;
    index index.php;

    error_page 500 502 503 504  /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }

    location ~ \.php$ {
        root           /var/www/html;
        fastcgi_pass   172.17.0.2:9000;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }

}</code></pre>
  
Remarquez la fin de la configuration :  
<pre>location ~ \.php$ {
        root           /var/www/html;
        fastcgi_pass   172.17.0.2:9000;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }</pre>
  
Le site b2b est un site réalisé en PHP réagissant avec une base de données. Nous avons donc ajouté un conteneur basé sur l'image php:fpm .
  
> docker pull php:fpm
  
La configuration plus haut fait simplement référence à l'adresse IP du conteneur Nginx (172.17.0.2) et lui disant quel fichier ouvrir (index.php). Les informations sur les adresses IP des conteneurs ont été trouvées avec la commande
  
> docker network inspect bridge
  
Nous avons également téléchargé une image pour la base de données. Nous nous sommes, encore une fois, basé sur l'image officielle : 
  
> docker pull mysql/mysql-server
  
Il ne nous reste plus qu'à créer une base de données : 
  
<pre>
#Creation de la table avec des valeurs aleatoires
CREATE DATABASE woody_toys;
USE woody_toys;
CREATE TABLE objets (id CHAR(4), nom VARCHAR(20));
INSERT INTO objets VALUES
        ('0001', 'Bouteille'),
        ('0002', 'Cerceau'),
        ('0003', 'canard')
;

#Creation d'un utilisateur avec les droits de SELECT sur la table OBJETS
CREATE USER 'fpm'@'172.17.0.4' IDENTIFIED BY '********';
GRANT SELECT ON objets TO 'fpm'@'172.17.0.4';
</pre>
  
