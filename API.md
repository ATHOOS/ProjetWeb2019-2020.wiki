Pour la réalisation de notre projet, nous n'avons pas eu recours à d'API externe. Cependant nous avons réalisé notre propre API de procédure SQL pour les appels à la base de données. 

## affichageAteliersAnimateur
`BEGIN`

`SELECT a.nom, a.description, a.sujet, a.date, a.nbrPlaces, a.idAtelier, u.prenom, a.validation, a.annulation, a.duree, u.nom nomAnimateur
FROM atelier a
INNER JOIN user u 
ON a.animateur = u.matricule
ORDER BY a.date;`

`END`

Cette procédure nous permet de récupérer la liste des atelier et l'animateur qui gère chaque atelier. Cette procédure est utilisée pour afficher la liste de des ateliers sur la page "Liste des workshops".

## recupUsers
`BEGIN`

`SELECT matricule, prenom, nom, mail, administration FROM user;`

`END`

Cette procédure est utilisée dans la page administration et elle permet de récupérer la liste de tous les utilisateurs et de les afficher.

## recupAllIdee
`BEGIN`

`SELECT * FROM idee;`

`END`

Cette procédure est utilisée dans la page Boite à idée et Administration. Elle permet de récupérer toutes les idées qui sont présentes dans la base de données.

## recupAtelierInscrit 
`BEGIN`

`SELECT a.nom, a.description, a.date,a.sujet,a.nbrPlaces,a.idAtelier,a.validation, a.annulation,a.duree, u.prenom, u.nom nomAnimateur FROM participant_atelier p join atelier a ON p.idAtelier = a.idAtelier join user u ON a.animateur = u.matricule
WHERE p.idparticipant = noma;` 

`END`

Cette procédure récupère tous les ateliers auquel un certain utilisateur est inscrit. Nous l'utilisons pour afficher les ateliers auxquels l'utilisateur connecté est inscrit.

## checkSiAnnule
`BEGIN`

`SELECT * FROM atelier
WHERE annulation = 0 AND idAtelier = id;`

`END`

Ici on vérifie qu'un atelier n'est pas déjà annulé. Cette procédure nous est utile pour afficher a l'animateur un bouton d'annulation ou non.

## suppressionCompte
`BEGIN`

`DELETE FROM user 
WHERE matricule = noma;`

`END`

Procédure qui permet la suppression d'un compte. Elle est pour le moment utilisé uniquement au niveau de l'administration.

## validerAtelierAdmin
`BEGIN`

`UPDATE atelier
SET atelier.validation = 1
WHERE idAtelier = id;`

`END`

Ici, cette procédure permet aux administrateurs de "valider" un atelier qui est en attente de validation.