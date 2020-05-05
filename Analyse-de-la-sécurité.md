# Sécurité côté serveur
Nous sommes parti sur l'hébergement qu'OVH propose. En effet l'hébergement OVH est plus sécurisé et a une plus haute disponibilité qu'un serveur VPS que nous aurions pu développer nous-même.

# Sécurité logicielle

Concernant les failles XSS, nous avons utilisé la fonction `htmlspecialchars` afin d'empêcher l'injection de code au sein d'un nos formulaires. `htmlspecialchar` va lire tout les caractères présents comme étant des caractères et non comme pouvant être du code. Par exemple si l'on insère `<b>Bonjour</b>` dans notre formulaire le serveur traitera l'input sans `htmlspecialchar` comme ceci : **Bonjour**. Tandis qu'avec `htmlspecialchar` le serveur verra `<b>Bonjour</b>`. 

Au niveau de l'injection SQL, nous avons décidé de créer un fichier appelé dbAccess.php. Ce fichier a le même principe qu'une API. Grâce au dbAccess, on effectue tous nos appels vers les procédures créées dans la base de données en leur passant simplement les paramètres qu'elles ont besoin. En somme, nous préparons la requête avant de l'exécuter pour empêcher un utilisateur mal intentionné de modifier cette requête.

# Sécurité de la base de données

Avec l'hébergement OVH que nous avons choisi d'utiliser, la sécurité de la base de données est également gérée par OVH. Cependant nous avons pu observer qu'OVH ne permet pas tout et ne nous donne pas un serveur MySQL dédié, mais nous autorise l'accès à une seule base de données. OVH ne permet pas la création de plusieurs utilisateurs, il n'y a qu'un seul utilisateur.

Finalement au niveau de la disponibilité et des backups, OVH est encore la solution. OVH propose une disponibilité des services web à près de 99.9% et offre aussi un service de backup journalier qui permet un retour en arrière rapide dans le cas d'une panne ou d'une attaque.