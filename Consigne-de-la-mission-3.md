# Mission 3 : Mise en place de la voix sur IP 

## Cahier des charges
L’entreprise souhaite adopter une téléphonie basée sur IP. Cela signifie deux choses :  
1. L’entreprise doit être accessible en VoIP depuis Internet, afin que des clients puissent la contacter. Les appels doivent aboutir sur le poste de la secrétaire.  
2. Les employés disposent de softphones sur leurs ordinateurs, à l’exception des ouvriers qui ont un poste de téléphonie IP à disposition.  
3. Les employés de l’entreprise doivent pouvoir communiquer entre eux, à l’intérieur de l’entreprise, mais également depuis l’extérieur dans le cas des commerciaux qui sont souvent en déplacement. Les types d’employés sont les suivants :  
— Les ouvriers : Ils disposent d’un poste de téléphonie IP dans leur atelier pour joindre les autres départements internes.  
— La secrétaire : Elle dispose d’un PC sur lequel se trouve un softphone, lui permettant de contacter n’importe qui.  
— Le service comptable : Réparti dans deux bureaux, il dispose d’un numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur.  
— Les commerciaux : Réunis dans un même bureau, ils peuvent joindre l’extérieur et tout le monde en interne à l’exception du directeur. Ils disposent également de smartphones avec lesquels ils peuvent téléphoner en déplacement.  
— La direction : Un numéro qui peut joindre tous les autres postes internes ainsi que l’extérieur. Ce numéro ne peut pas être joint directement, les appels devant transiter préalablement par la secrétaire.  
4. Les employés doivent pouvoir disposer d’une boîte vocale.  
## Prototype à produire
Il vous est demandé de proposer une architecture permettant la mise en place du service VoIP décrit ci-dessus. Vous ferez un prototype de démonstration de cette architecture dans votre réseau de VPS.    
## Délivrables attendues
A la fin de cette mission de deux semaines, vous devrez :  

1. faire une courte démo au professeur pour montrer ce que vous avez implémenté,  
2. remettre un petit rapport PDF à destination du client, reformulant les besoins du client et justifiant la solution proposée (choix des logiciels et des options de configuration),  
3. avoir mis sur Github les fichiers de configuration (convenablement commentés) nécessaires pour déployer facilement le réseau sur un ou plusieurs VPS supportant Docker (Dockerfile et fichiers de configs spécifiques aux services),  
4. (facultatif : exporter automatiquement sur DockerHub les images spécifiques que vous auriez éventuellement développées), 
5. avoir documenté la procédure d’installation (et toute autre information jugée intéressante, telle que l’ajout ou la suppression d’un utilisateur) sur le Wiki de la page Github de votre groupe,  
6. fournir un schéma physique (répartition des containers sur les VPS) et un schéma logique (liens entre les services, adressage IP) de votre réseau.

A la fin du projet, vous devrez : 
 
1. défendre l’ensemble de votre infrastructure lors de l’examen,  
2. remettre un rapport synthétisant les rapports intermédiaires remis au cours du semestre,  
3. avoir l’ensemble de votre configuration disponible sur votre repository Github/DockerHub,  
4. avoir finalisé votre documentation sur le wiki du repository Github,  
5. avoir complété vos schémas réseaux avec l’ensemble des services déployés.  
## Description du rapport attendu
Dans votre petit rapport (2-3 pages maximum) devront figurer les éléments suivants :  

— Cahier des charges : Reformulation de la demande du client  
— Traduction des besoins du client en langage informatique (ex : Le client veut stocker 1000 photos => si photos de 1Mo, besoin d’1Go d’espace de stockage, backup à prévoir, etc.)  
— Proposition de solutions techniques et comparaison éventuelle des alternatives possibles (ex : Stockage des photos dans le cloud, stockage sur disque dur, stockage sur NAS avec backup dans le cloud, ...)  
— Choix et justification de la solution (ex : stockage cloud moins cher + pas de couts de maintenance et garantie en cas de crash)  
— Rapport sur ce qui a été déployé (solution à moitié/totalement déployée, problèmes rencontrés, etc. )  

Ce rapport est à destination du client, donc attention à utiliser les termes techniques à bon escient !
### Critères d’évaluation pour la démo de la seconde mission
Lors de la démo, le professeur se basera sur deux séries de critères : La première constitue les critères minimaux pour remplir la mission, la seconde constitue les critères plus avancés, pour les étudiants qui ont voulu pousser plus loin la configuration (dans le cadre de la demande du client, toujours).
### Critères minimaux
— Il est possible de passer un appel téléphonique entre deux softphones en passant par le serveur VoIP de l’entreprise  
— Il existe un plan de numérotation clair pour la téléphonie de l’entreprise  
— Le plan de numérotation correspond au cahier des charges  
— Le plan de numérotation est implémenté et fonctionne  
— Les employés disposent de boîtes vocales  
### Critères avancés
— Un téléphone IP a été configuré pour utiliser le serveur de l’entreprise, et il fonctionne.  
— Il est possible d’appeler l’entreprise (secrétaire) depuis un fournisseur SIP extérieur (ou un autre groupe)  
— ...  