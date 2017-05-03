# Mission 2 : Mise en place d'une infrastructure Mail

## Cahier des charges
L’entreprise disposant d’un nom de domaine, souhaite proposer une boîte mail à l’ensemble de ses employés. Chaque employé doit donc disposer d’une adresse mail type nom.prenom@<domaine>. En plus de cela, l’entreprise souhaite également créer des adresses mail de service génériques (contact@<domaine>, b2b@<domaine> par exemple), qui seront redirigées au besoin vers le ou les employés responsables du service en question.  
Les employés doivent pouvoir consulter leur courrier électronique et en envoyer à l’aide d’un client mail classique (i.e. pas webmail) depuis l’entreprise, mais ils doivent également être en mesure d’utiliser leur mail en déplacement ou à domicile.
## Prototype à produire
Il vous est demandé de proposer une architecture permettant la mise en place du service mail décrit ci-dessus. Vous ferez un prototype de démonstration de cette architecture dans votre réseau de VPS, en utilisant comme nom de domaine de base wtX.ephec-ti.be, avec X le numéro de votre groupe.
## Délivrables attendues
A la fin de cette mission de deux semaines, vous devrez :
1. faire une courte démo au professeur pour montrer ce que vous avez implémenté,  
2. remettre un petit rapport PDF à destination du client, reformulant les besoins du client et justifiant la solution  proposée (choix des logiciels
et des options de configuration),  
3. avoir mis sur Github les fichiers de configuration (convenablement commentés) nécessaires pour déployer facilement le réseau sur un ou plusieurs VPS supportant Docker (Dockerfile et fichiers de configs spécifiques aux services),  
4. (facultatif : Avoir mis sur DockerHub les images spécifiques que vous auriez éventuellement développées),  
5. avoir documenté la procédure d’installation (et toute autre information jugée intéressante) sur le Wiki de la page Github de votre groupe,  
6. fournir un schéma physique (répartition des containers sur les VPS) et un schéma logique (liens entre les services, addressage IP) de votre réseau.  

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
Lors de la démo, le professeur se basera sur deux séries de critères : La première constitue les critères minimaux pour remplir la mission, la seconde constitue les critères plus avancés, pour les étudiants qui ont voulu pousser
plus loin la configuration (dans le cadre de la demande du client, toujours).  
La fiche d’évaluation détaillée est disponible dans un document à part. 
### Critères minimaux
— Les employés disposent d’une adresse professionnelle  
— Un employé peut envoyer un mail depuis un client mail à l’intérieur de l’entreprise en utilisant son adresse professionnelle  
— Un employé peut consulter les courriers reçus sur son adresse professionnelle depuis l’entreprise  
— Un employé peut envoyer un mail depuis son domicile en utilisant son adresse professionnelle  
— Un employé peut consulter les courriers reçus sur son adresse professionnelle depuis son domicile  
— Il existe au moins une adresse générique (contact@wtX.ephec-ti.be) qui redirige le courrier reçu vers une adresse d’un employé
### Critères avancés
— Les emplacements des serveurs mails sont choisis en tenant compte de la sécurité (DMZ ou autre)  
— Des mécanismes de proxy ont été utilisés  
— Le relai SMTP ne relaye que les mails des employés  
— Un portail Webmail a été mis en place  
— Des filtres anti-spam ont été déployés  
— ...