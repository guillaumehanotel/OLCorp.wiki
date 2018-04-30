<p align="center">
  <img src="https://github.com/guillaumehanotel/OLCorp/blob/master/Etape1/schemas/schema_reseau.png" alt="schema_reseau">
</p>  

L'infrastructure que nous utiliserons pour le projet repose sur une dualité :  


* Contrôleur de domaine
* Contrôleur de domaine Read Only (RODC)


## Systèmes d'exploitation
Le système d'exploitation utilisé pour l'installation du serveur est Windows Server 2016. Le niveau fonctionnel déterminé est Windows Server 2016.


## Intérêts et avantage de l'utilisation d'un serveur RODC
Les avantages d'un RODC sont multiples : 
 * L'intérêt principal est d’avoir un contrôleur de domaine qui contient toutes les informations qu’un contrôleur classique dispose, à l’exception des mots de passe utilisateurs. Ces informations étant stockées en lecture seule aucune modification ne peut être initiée depuis un contrôleur de domaine en lecture seule. 
 Ceci permet de garantir la protection de données sensibles tout en permettant l'accès (sous conditions de privilèges) de ces dernières aux utilisateurs.
 * Le RODC permet également de mettre en cache certaines requêtes (notamment celles d'authentification). Ceci permet de limiter la consommation de la bande passante.
 * Le RODC permet également d'octroyer des droits (tel qu'administrateur local) sans être explicitement administrateur du domaine, comme ce serait le cas sur un Contrôleur de domaine "classique". 


## Relations d'approbation

La relation entre les deux serveurs est une relation d'approbation unidirectionnelle. Cela signifie que le domaine S1AD1 approuve le domaine en lecture seule S2RODC1. De ce fait, un utilisateur de S1AD1 pourra accéder aux ressources de S2RODC1 sans que l'inverse soit possible.


## Règles de sécurité

Nous avons pris le partie de ne pas utiliser de groupes d'utilisateurs. La gestion des droits, des accès et permissions des utilisateurs s'effectuera à l'aide d'Unités d'Organisation, encapsulées les unes dans les autres. Ceci permet une gestion modulaire et bien plus souple des différentes règles et permissions précitées.


## Nomenclature 

* le contrôleur de domaine est appelé : S1AD1
* le contrôleur de domaine en lecture seule est appelé : S2RODC1
* le nom de domaine racine est : domain.local


## Choix des identifiants et mots de passe

Les mots de passes administrateurs choisis respectent les exigences de complexité prérequises par Microsoft, à savoir : 
 * ne pas contenir tout ou partie du nom du compte de l'utilisateur
 * avoir une longueur d'au moins 6 caractères
 * caractères majuscules de l'alphabets anglais (A à Z)
 * caractères minuscules de l'alphabets anglais (A à Z)
 * chiffres de la base 10
 * caractères non alphabétiques (ex : !, $)

Comptes et mots de passe :
* Compte : Administrateur
* S1AD1 :
* S2RODC1 : 


## Adressage ipV4 des serveurs
* S1AD1 : 
  * 192.168.2.12 /24
  * DNS : 127.0.0.1
* S2RODC1 : 
  * 192.168.2.11
  * DNS : 192.168.1.12



## Attribution des ip clients via DHCP
Les clients qui se connectent à l'application Java hébergée sur le serveur se verront attribuer une adresse ip de façon dynamique via le protocole DHCP.  
La plage d'adresses ip est la suivante : 
* 192.168.2.50 - 192.168.2.100 





