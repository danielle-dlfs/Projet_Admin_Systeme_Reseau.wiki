# Rapport Mission 1 
## Cahier des charges

L’entreprise dispose actuellement d’un site Web statique de présentation de l’entreprise et de ses produits, à destination des clients potentiels. Ce site est disponible à l’adresse 1 “www.woodytoys.be”. Elle souhaite également disposer d’un site d’e-commerce B2B permettant aux revendeurs de passer leurs commandes. L’adresse de ce site sera “b2b.woodytoys.be”. Il s’agit bien sûr d’un site dynamique, nécessitant une base de données. Enfin, l’ERP, accessible uniquement en interne, est disponible à l’adresse “intranet.woodytoys.be”. Les employés doivent également avoir accès à Internet.

## Traduction en langage informatique

Il nous a été demandé de créer une architecture qui permet la mise en place de ces trois services web. Nous avions donc trois noms de domaine à gérer :  

| Site web	| Lien |
|---	|---	|
|   principal 	|   www.wt15.ephec-ti.be  	|
|   e-commerce	|   b2b.wt15.ephec-ti.be 	|
|   intranet  	|  intranet.wt15.ephec-ti.be  	|

Le client a alors besoin d’un serveur web qui permettra de faire tourner ces trois sites conjointement. Le site « b2b.wt15.ephec-ti.be » doit comporter une base de données pour accéder à des données en quantité.
Pour que les sites soient accessibles via l’adresse donnée, il va falloir mettre en place un serveur DNS, c’est-à-dire un serveur qui va traduire l’adresse du site en un nom tel que « www.ephec-ti.be ». Il faudra faire attention à ce que seul les employés aient accès à l’intranet.

## Solutions alternatives
Pour réaliser ce projet, plusieurs choix s’offrent à nous.
Tout d’abord, le serveur web. A l’heure actuelle, il existe deux grands leaders mondiaux dans ce domaine : Apache, le serveur web américain, et Nginx, le serveur web russe. Les deux se valent d’un point de vue des performances bien qu’Apache semble plus lent et plus lourd pour les systèmes que Nginx.
Ensuite, la base de données. Il existe beaucoup de systèmes de gestion de base de données (SGBD) mais il y en a quelques-uns qui ressortent particulièrement : MySQL, PostgreSQL et Derby.
Enfin, le serveur DNS. Pour ce point, c’est très simple car il y en a un qui sort plus que les autres du lot : Bind9. Il est simple à configurer et efficace.

## Choix et justification de la solution
La première chose qu’il y a à savoir est que nous avons travaillé avec un nouveau système appelé Docker. Il s’agit d’un système d’encapsulation de nos services à l’intérieur d’un conteneur. Ce système est assez compliqué à mettre en place mais à l’énorme avantage d’offrir un système léger et très performant. 
Pour le serveur web, nous avons choisi d’utiliser Nginx car nous avons voulu essayer quelque chose de nouveau pour nous, tout en étant sûr que le résultat sera bon. Sa simplicité de configuration ainsi que sa documentation riche nous a aussi permis de nous décider. Nous avions également reçu une petite aide extérieure qui connaissait bien Nginx.
Pour la base de données, le choix fut rapide. Nous avons opté pour MySQL, qui est probablement le SGBD le plus connu et le plus utilisé parmis ceux gratuits. Un autre avantage de ce choix est que nous le connaissons bien. Nous avons en effet déjà beaucoup utilisé ce programme et nous avons toujours été satisfait par ses performances.
Pour que notre site web b2b ait accès à cette base de données, nous avons eu besoin de rajouter un petit quelque chose à notre serveur web, à savoir du PHP. PHP est un langage informatique conçu pour les sites web qui traitent avec des bases de données sur des serveurs (exactement notre cas). Seulement, le serveur web Nginx n’est pas capable de comprendre le PHP tout seul. Nous avons donc rajouté un élément pour qu’il puisse le faire : l’image FPM. A chaque fois que Nginx devra exécuter du code PHP, il demandera à FPM de traduire pour lui.
Pour le serveur DNS, nous avons décidé d’utiliser le choix le plus simple, le plus efficace et le mieux documenté : Bind9.

## Conclusion
Cette mission nous a mis plus de temps que prévu mais elle est enfin terminée. Nous sommes finalement parvenus à mettre en place chaque élément requis en nous arrangeant pour que tout tourne de manière optimale et sûre.
Nous avons toutefois rencontré pas mal de problèmes dus à Docker. En effet, aucun membre de notre groupe n’avait déjà utilisé ce système et il s’avère qu’il n’est vraiment pas évident à comprendre. Nous avons pris pas mal de retard mais cette fois-ci il semble que ce soit rentré dans nos têtes et que nous avons enfin saisi le fonctionnement général.
