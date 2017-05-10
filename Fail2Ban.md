# Fail2ban

## Introduction 

Fail2ban est un logiciel libre qui va les fichiers logs et va bannir les adresses IP qui ont obtenus un nombre d'échecs anormal lors de l'authentification en rajoutant une règle `iptables`

## Installation

Nous installons directement ce service sur le serveur.  

<pre><code>apt-get install fail2ban</code></pre>  

Par défaut, le port 22 (SSH) est surveillé. Pour vérifier que les règles `iptables` ont bien pris en compte fail2ban :  

<pre><code>iptables -S | grep fail2ban</code></pre>   
//TODO a checker 

Une fois installé, on configure le fichier `/etc/fail2ban/jail.conf`:  
- à la ligne `ignoreip`, ajouter l'adresse IP à ne pas bannir après l'IP locale (en laissant un espace entre les IPs)  
- sauf si vous voulez laisser par défaut:  
   + `bantime` : lapse de temps du bannissement  
   + `findtime` : lapse de temps pendant lequel on peut se tromper  
   + `maxretry` : nombre d'essais autorisés
- à la ligne `Destemail`, changer l'adresse mail par l'adresse de celui qui recevra les alertes pour notifier des na
- On peut compléter les lignes qui commencent par `sender` et `sendermail` pour modifier le nom et le 'from' qu'on aura dans le mail d'alerte

Une fois fait, relancer le service.  
`service fail2ban restart`

