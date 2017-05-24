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
  

 