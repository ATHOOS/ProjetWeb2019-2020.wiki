Pour la réalisation de notre projet, nous n'avons pas eu recours à d'API externe. Cependant nous avons réalisé notre propre API de procédure SQL pour les appels à la base de données. 

# Pas de paramètre nécessaire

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

`SELECT matricule, prenom, nom, mail, administration FROM user WHERE activation = 1;`

`END`

Cette procédure est utilisée dans la page administration et elle permet de récupérer la liste de tous les utilisateurs activés et de les afficher.

## recupAllIdee
`BEGIN`

`SELECT * FROM idee;`

`END`

Cette procédure est utilisée dans la page Boite à idée et Administration. Elle permet de récupérer toutes les idées qui sont présentes dans la base de données.

## recupNewUsers
`BEGIN`

`SELECT matricule, prenom, nom, mail FROM user
WHERE activation = 0;`

`END`

Cette procédure est utilisée dans la page administration et elle permet de récupérer la liste de tous les utilisateurs pas activé et de les afficher.

# 1 paramètre nécessaire

## recupAtelierInscrit 

### Paramètre : 
* `noma` = idParticipant

`BEGIN`

`SELECT a.nom, a.description, a.date,a.sujet,a.nbrPlaces,a.idAtelier,a.validation, a.annulation,a.duree, u.prenom, u.nom nomAnimateur FROM participant_atelier p join atelier a ON p.idAtelier = a.idAtelier join user u ON a.animateur = u.matricule
WHERE p.idparticipant = noma;` 

`END`

Cette procédure récupère tous les ateliers auquel un certain utilisateur est inscrit. Nous l'utilisons pour afficher les ateliers auxquels l'utilisateur connecté est inscrit.

## checkSiAnnule

### Paramètre
* `id` = idAtelier

`BEGIN`

`SELECT * FROM atelier
WHERE annulation = 0 AND idAtelier = id;`

`END`

Ici on vérifie qu'un atelier n'est pas déjà annulé. Cette procédure nous est utile pour afficher a l'animateur un bouton d'annulation ou non.

## suppressionCompte

### Paramètre
* `noma` = matricule

`BEGIN`

`DELETE FROM user 
WHERE matricule = noma;`

`END`

Procédure qui permet la suppression d'un compte. Elle est pour le moment utilisé uniquement au niveau de l'administration.

## validerAtelierAdmin

### Paramètre
* `id` = idAtelier

`BEGIN`

`UPDATE atelier
SET atelier.validation = 1
WHERE idAtelier = id;`

`END`

Ici, cette procédure permet aux administrateurs de "valider" un atelier qui est en attente de validation.

## devaliderAtelierAdmin

### Paramètre
* `id` = idAtelier

`BEGIN`

`UPDATE atelier
SET atelier.validation = 0
WHERE idAtelier = id;`

`END`

Ici on fait l'inverse de la procédure précédente, on "dévalide" un atelier.

## annulationAtelierAdmin

### Paramètre
* `id` = idAtelier

`BEGIN`

`DELETE FROM atelier
WHERE idAtelier = id;`

`END`

Ici les administrateurs peuvent supprimer grâce à cette procédure les ateliers qui sont annulés.

## mesWorkshops

### Paramètre
* `noma` = animateur

`BEGIN`

`SELECT a.idAtelier,a.nom,a.description,a.date,a.nbrPlaces,a.animateur,a.sujet,a.validation,a.annulation,a.duree FROM atelier as a
WHERE a.animateur = noma;`

`END`

Cette procédure renvoie la liste des ateliers dans lequel l'utilisateur connecté est un animateur.

## recupUnAtelier 

### Paramètre
* `id` = idAtelier

`BEGIN`

`SELECT a.animateur, a.nom, a.description, a.sujet, a.date, a.nbrPlaces, a.idAtelier, u.prenom, u.mail, a.validation, a.annulation, a.duree, u.nom nomAnimateur
FROM atelier a
INNER JOIN user u
ON a.animateur = u.matricule
WHERE idAtelier = id;`

`END`

Cette procédure sert uniquement à construire l'html pour l'affichage des détails d'un atelier.

## recupPlacesDispo

### Paramètre
* `id` = idAtelier

`BEGIN`

`SELECT COUNT(DISTINCT participant_atelier.idparticipant) FROM participant_atelier
WHERE participant_atelier.idAtelier = id
GROUP BY participant_atelier.idAtelier;`

`END`

Ici, cette procédure nous permet de compter le nombre de place qu'il reste pour un atelier. Elle est utilisée pour l'affichage des détails d'un atelier.

## recupVotePour

### Paramètre
* `idIde` = idIdee
 
`BEGIN`

`SELECT COUNT(DISTINCT vote.idVote) FROM vote
WHERE vote.idIdee = idIde AND valeurVote = 0
GROUP BY vote.idVote;`

`END`

Ici on récupère les vote positifs d'une idée donnée. Cette procédure est utilisée pour l'onglet Boite à idée et dans l'onglet de l'administration "Boite à idée".

## recupVoteContre

### Paramètre
* `idIde` = idIdee

`BEGIN`

`SELECT COUNT(DISTINCT vote.idVote) FROM vote
WHERE vote.idIdee = idIde AND valeurVote = 1
GROUP BY vote.idVote;`

`END`

Ici le fonctionnement est le même que la procédure précédente, mais on récupère les votes négatifs.

## checkCatégorie

### Paramètre
* `id` = idAtelier

`BEGIN`

`SELECT sujet FROM atelier 
WHERE id = idAtelier;`

`END`

Cette procédure permet de récupérer la "catégorie" de sujet d'un atelier (Comptabilité, Marketing, IT, etc). Elle est utilisée dans l'affichage des détails d'un atelier.

## supprimerIdee

### Paramètre
*  `id` = idIdee

`BEGIN`

`DELETE FROM idee 
WHERE idIdee = id;`

`END`

Cette procédure permet de supprimer une idée de workshop. Cela permet d'éviter d'afficher des idées non respectables

## validerInscription

### Paramètre
*  `id` = matricule

`BEGIN`

`UPDATE user
SET activation = 1
WHERE matricule = noma AND activation = 0;`

`END`

Cette procédure permet de valider l'inscription d'une personne afin de pouvoir vérifier l'identité de la personne inscrite avant qu'elle ne puisse accéder au site et pouvoir proposé des idées ou s'inscrire à des ateliers

## supprimerInscription

### Paramètre
*  `noma` = matricule

`BEGIN`

`DELETE FROM user 
WHERE matricule = noma AND activation = 0;`

`END`

Cette procédure permet de ne pas valider l'inscription d'une personne. Cela empêche des personnes non respectueuses des règles d'accéder au site.

# 2 paramètres nécessaires

## checkInscription 

### Paramètres
* `email` = mail
* `noma` = matricule

`BEGIN`

`SELECT matricule FROM user 
WHERE mail = email OR matricule = noma;`

`END`

Procédure qui permet de vérifier si le matricule ou l'adresse mail ne sont pas déjà présent dans la base de données.

## checkConnexion

### Paramètres
* `mdp` = password
* `identifiant` = matricule ou mail

`BEGIN`

`SELECT matricule, mail, nom, prenom,administration FROM user 
WHERE password = mdp AND (matricule = identifiant OR mail = identifiant) AND activation = 1;`

`END`

On vérifie ici que les identifiants transmis par l'utilisateur qui se connecte sont bien présents dans la base de données.

##  inscriptionAtelier 

### Paramètres
* `noma` = idParticipant
* `identifiant` = idAtelier

`BEGIN`

`INSERT INTO participant_atelier (idparticipant, idAtelier) VALUES (noma, identifiant);`

`END`

Cette procédure permet l'inscription d'un utilisateur à un atelier. 

## checkSiDejaDansAtelier 

### Paramètres
* `noma` = idParticipant
* `id` = idAtelier

`BEGIN`

`SELECT * FROM participant_atelier
WHERE idparticipant = noma and idAtelier = id;`

`END`

Cette procédure fait lien avec la précédente. Cette procédure vérifie que l'utilisateur connecté n'est pas déjà inscrit à un atelier.

## checkSiAnimateur

### Paramètres
* `noma` = animateur
* `id` = idAtelier

`BEGIN`

`SELECT * FROM atelier
WHERE animateur = noma AND idAtelier = id;`

`END`

Cette procédure vérifie que l'utilisateur connecté est ou n'est pas l'animateur d'un atelier. Cette procédure est utilisée pour l'affichage des fonctionnalités correctes dans les détails d'un atelier. (Afficher le bouton d'annulation si on est l'animateur de l'atelier uniquement par exemple).

## desinscriptionAtelier

### Paramètres
* `noma` = idParticipant
* `id` = idAtelier

`BEGIN`

`DELETE FROM participant_atelier
WHERE noma = idparticipant AND id = idAtelier;`

`END`

Cette procédure va retirer l'inscription d'un utilisateur à un atelier.

## annulationAtelier

### Paramètres
* `id` = idAtelier
* `noma` = animateur

`BEGIN`

`UPDATE atelier
SET annulation = 1
WHERE idAtelier = id AND annulation = 0 AND animateur = noma;`

`END`

Cette procédure permet le passage à "annulé" d'un atelier par l'animateur.

## desannulationAtelier

### Paramètres
* `id` = idAtelier
* `noma` = animateur

`BEGIN`

`UPDATE atelier
SET annulation = 0
WHERE idAtelier = id AND annulation = 1 AND animateur = noma;`

`END`

Cette procédure fait l'inverse de la précédente et permet la "reprogrammation" d'un atelier qui avait été annulé.

## retirerCandidature

### Paramètres
* `noma` = idCandidat
* `id` = idAtelier

`BEGIN`

`DELETE FROM candidat_atelier
WHERE noma = idCandidat AND id = idAtelier;`

`END`

Cette procédure permet à un animateur de retirer sa candidature à un atelier qui n'est pas encore validé par un administrateur.

## candidatureAtelier

### Paramètres
* `noma` = idCandidat
* `id` = idAtelier

`BEGIN`

`INSERT INTO candidat_atelier (idCandidat, idAtelier) VALUES (noma, id);`

`END`

Cette procédure permet à  un animateur de proposer sa candidature à un atelier qui n'est pas encore validé par un administrateur.

## checkSiDejaCandidat

### Paramètres
* `noma` = idCandidat
* `id` = idAtelier

`BEGIN`

`SELECT * FROM candidat_atelier
WHERE idCandidat = noma and idAtelier = id;`

`END`

C'est la procédure qui qui vérifie qu'un utilisateur n'est pas déjà candidat afin de déterminer si oui ou non il peut déposer sa candidature.

## modifRole

### Paramètres
* `admin` = administration
* `noma` = matricule

`BEGIN`

`UPDATE user SET administration = admin 
WHERE matricule = noma;`

`END`

C'est la procédure qui permet de modifier le status d'un utilisateur. Elle est utilisée dans la page admin pour mettre un utilisateur en tant qu'administrateur ou juste un simple utilisateur.

## checkUserIdee

### Paramètres
* `idIde` = idIdee
* `idUser` = idUserVote

`BEGIN` 

`SELECT idVote from vote 
WHERE idIdee = idIde AND idUserVote = idUser;`

`END`

Cette procédure permet de vérifier qu'un utilisateur n'a pas donné son vote sur une idée.

## modifEtatVote

### Paramètres
* `etat` = valeurVote
* `idV` = idVote

`BEGIN`

`UPDATE vote SET valeurVote = etat
WHERE idVote = idV;`

`END`

Procédure qui change le vote de d'un utilisateur sur une idée.

## checkAtelierUser

### Paramètres
*  `id` = idAtelier
*  `noma` = matricule

`BEGIN`

`SELECT * FROM atelier
WHERE atelier.idAtelier = id and atelier.animateur = noma;`

`END`

Cette procédure permet de récupérer tous les ateliers dont l'utilisateur connecté est l'animateur.

# 3 paramètres nécessaires

## voteIdee

### Paramètres
* `idUser` = idUserVote
* `etat` = valeurVote
* `idIdee` = idIdee

`BEGIN` 

`INSERT INTO vote (idUserVote, valeurVote, idIdee) VALUES ( idUser, etat, idIdee);`

`END`

Procédure qui rajoute une entrée dans la table des votes. Elle ajoute le vote d'un utilisateur pour une idée.

# 4 paramètres nécessaires

## ajoutIdee 

### Paramètres
* `nom` = nomIdee
* `sujet` = sujetIdee
* `id` = userIdee
* `admin` = adminIdee

`BEGIN`

`INSERT INTO idee (nomIdee, sujetIdee, userIdee, adminIdee) VALUES (nom, sujet, id, admin );`

`END`

Cette procédure permet l'ajout d'une entrée dans la table des idées. 

# 5 paramètres nécessaires

## creationCompte

### Paramètres
* `noma` = matricule
* `Nom` = nom
* `Prenom` = prenom
* `email` = mail
* `mdp` = password

`BEGIN`

`INSERT INTO user(matricule, nom, prenom, mail, password) VALUES(noma, Nom, Prenom, email, mdp);`

`END`

C'est la procédure qui permet l'insertion d'un nouveau compte dans la base de données. Elle fait suite à la vérification de compte "checkInscription".

# 7 paramètres nécessaires

## ajoutAtelier

### Paramètres
* `Nom` = nom
* `Description` = description
* `Date` = date
* `Places` = nbrPlaces
* `Animateur` = animateur
* `Sujet` = sujet
* `Duree` = duree

`BEGIN`

`INSERT INTO atelier (nom, description, date, nbrPlaces, animateur, sujet,duree) VALUES (Nom, Description, Date, Places, Animateur, Sujet,Duree);`

`END`

Cette procédure va ajouter une nouvelle entrée dans la table des ateliers.

## modifAtelier

### Paramètres
* `nom` = nom
* `descr` = description
* `datee` = date
* `nb` = nbrPlaces
* `sujet` = sujet
* `duree` = duree
* `id` = idAtelier

`BEGIN`

`UPDATE atelier 
SET atelier.nom = nom, atelier.description = descr,  atelier.date = datee, atelier.nbrPlaces = nb, atelier.sujet =sujet, atelier.duree = duree 
WHERE atelier.idAtelier = id;`

`END`

Cette procédure nous permet de modifier une entrée déjà présente dans la table des ateliers. 