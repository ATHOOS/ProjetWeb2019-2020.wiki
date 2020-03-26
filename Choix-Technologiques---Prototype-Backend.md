# Pourquoi utiliser Apache ?

Apache est le serveur Web le plus utilisé à travers le monde. Des études montrent que près de 67% des serveurs Web utilisent Apache. Cependant il a ses avantages et inconvénients. 

## Avantages :
* Le code source de Apache est disponible et libre de droit
* Le code peut être modifié afin de corriger des erreurs
* Apache a la particularité de permettre l’ajout de fonctionnalités et de modules facilement
* Apache est fiable et a de meilleures performances que certains de ses concurrents
* Il s’installe très facilement
* Les changements dans la configuration du serveur se mettent directement en place, pas besoin de redémarrer le serveur.
* Apache s’exécute sur tout type de système d’exploitation (Windows, Linux, MacOs)
* Apache est régulièrement mis à jour
* La documentation est très complète, et un support technique est disponible (que ce soit à travers Apache même ou d’autres site Internet, forums).
* Apache permet également l’hébergement de plusieurs site Internet sur le même serveur

## Inconvénients :
La facilité avec laquelle on peut modifier une configuration en devient une faille de sécurité.
Il faut faire attention aux fonctionnalités et aux modules inutilisés afin de limiter la surface d’attaque.

# Pourquoi utiliser PHP ?

* PHP est Open Source.
* Facile et rapide à prendre en main. 
* Installation simple et possibilité de cross-plateform (peu importe le système d’exploitation sur lequel on se trouve).
* PHP est un langage créé pour le développement Web contrairement à Java ou C#. 
* Possibilité d’hébergement, presque tous les fournisseur d’hébergement supporte le langage PHP, contrairement à d’autres.
* Documentation ultra complète et facilement compréhensible.
* Un des langage web les plus utilisé, ce qui nous permet de trouver facilement les réponses aux problèmes que l’on pourrait rencontrer car d’autres personnes ont sûrement déjà dû y faire face.

# Pourquoi utiliser SQL ? 

* Sécurité des données, MySQL est connu comme étant le SGBD le plus sécurisé et fiable.
* Performances élevées
* MySQL vient avec la garantie d’être disponible 24/7.
* Flexibilité de l’Open Source
* Coût réduits, en effet MySQL est gratuit. 

# Pourquoi utiliser Bootstrap ? 

* Framework html/css permettant de concevoir un design beaucoup plus rapidement qu’avec du html/css from scratch.
* Les templates que nous avons choisis pour concevoir le site sont en bootstrap et donc autant continuer sur ce langage. 
* Documentation complète et bien fournie.
* De nombreux exemples d’utilisation sont disponibles gratuitement sur internet. 
* Rapide à prendre en main.

# Pourquoi utiliser Javascript ?
* Pour sa librairie Jquery permettant de faire un affichage dynamique (validation des formulaires, logo de chargement, affichage d’une donnée de manière dynamique) 
* Pour sa librairie Ajax permettant d’envoyer des données facilement vers le PHP
* Pour effectuer un pré-traitement de l’information ( vérification que la donnée entrée dans un champs mail est bien un mail, que les champs required sont bien remplis etc..)

## Prototype BackEnd

![Prototype Backend](https://github.com/ATHOOS/ProjetWeb2019-2020/blob/master/BDD/Sch%C3%A9ma/Prototype%20Back-end.png)

Afin de nous faciliter la tâche et de rajouter une couche d’abstraction, nous allons implémenter une API qui reprendra toutes les requêtes nécessaires à l’utilisation de notre site Internet.

Pour le moment, notre base de données se divise en 3 parties. Le MVP qui a été défini avec le client, et deux autres fonctionnalités qui avaient été discutées. 

### Atelier - MVP
 
![Atelier - MVP](https://github.com/ATHOOS/ProjetWeb2019-2020/blob/master/BDD/Sch%C3%A9ma/Sch%C3%A9ma%20relationnel%20-%20Projet%20Web-Ateliers%20-%20MVP.png)

### Forum 

![Forum](https://github.com/ATHOOS/ProjetWeb2019-2020/blob/master/BDD/Sch%C3%A9ma/Sch%C3%A9ma%20relationnel%20-%20Projet%20Web-Forum.png)

### Sondage

![Sondage](https://github.com/ATHOOS/ProjetWeb2019-2020/blob/master/BDD/Sch%C3%A9ma/Sch%C3%A9ma%20relationnel%20-%20Projet%20Web-Sondage.png)

### Complet

![Complet](https://github.com/ATHOOS/ProjetWeb2019-2020/blob/master/BDD/Sch%C3%A9ma/Sch%C3%A9ma%20relationnel%20-%20Projet%20Web-Complet.png)

 Plusieurs procédures ont déjà été créées pour l’inscription, la connexion, le changement de mot de passe, ainsi que la création d’atelier.

### Création de compte

Cette procédure permet de vérifier, lors de la création de compte, que le mail et le matricule passé par l’utilisateur n’existent pas déjà dans la base de données.
Paramètres : mail, matricule

`BEGIN`

`SELECT matricule FROM user `
`WHERE mail = email AND matricule = noma;`

END`

Cette procédure quant à elle permet d’insérer les données de l’utilisateur dans la base de données.
Paramètres : matricule, nom, prenom, mail, password

`BEGIN`

`INSERT INTO user(matricule, nom, prenom, mail, password) VALUES(noma, Nom, Prenom, email, mdp);`

`END`

### Connexion

Cette première procédure vérifie que les identifiants passés par l’utilisateur sont bien présents dans la base de données
Paramètres : matricule ou mail et mot de passe

`BEGIN`

`SELECT matricule, mail, nom, prenom FROM user `
`WHERE password = mdp AND (matricule = identifiant OR mail = identifiant);`

`END`

### Changement de mot de passe

Ici l’utilisateur peut modifier son mot de passe en entrant son précédent mot de passe. Le matricule sera utilisé afin d’être sûr de ne pas modifier le mot de passe d’un autre utilisateur qui aurait le même mot de passe.
Paramètres : mot de passe, matricule, nouveau mot de passe.

`BEGIN`

`UPDATE user`
`SET password = newMDP`
`WHERE password = oldMDP AND matricule = noma;`

`END`

### Ajout d’un atelier

Cette procédure exécute l’ajout d’un atelier dans la base de données. L’identifiant de l’atelier étant en auto-increment il n’y a pas besoin de passer celui en paramètre.
Paramètres : nom, description, date, nbrPlaces, et animateur.

`BEGIN `

`INSERT INTO atelier (nom, description, date, nbrPlaces, animateur) VALUES (Nom, Description, Date, Places, Animateur);`

`END`

Toutes ces procédures seront appelées à travers différents fichiers PHP, nous appliquerons le pattern MVC, les données entrées par l’utilisateur(dans la vue) seront traitées dans un premier fichier PHP (le controller), qui les transférera vers un second fichier PHP (le modèle) qui lui ne fera qu’appeler ces différentes procédures et retourner ou pas les valeurs demandées. 
