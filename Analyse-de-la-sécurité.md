# Sécurité côté serveur
Nous sommes parti sur l'hébergement qu'OVH propose. En effet l'hébergement OVH est plus sécurisé et a une plus haute disponibilité qu'un serveur VPS que nous aurions pu développer nous-même.

# Sécurité logicielle

Concernant les failles XSS, nous avons utilisé la fonction `htmlspecialchars` afin d'empêcher l'injection de code au sein d'un nos formulaires. `htmlspecialchar` va lire tout les caractères présents comme étant des caractères et non comme pouvant être du code. Par exemple si l'on insère `<b>Bonjour</b>` dans notre formulaire le serveur traitera l'input sans `htmlspecialchar` comme ceci : **Bonjour**. Tandis qu'avec `htmlspecialchar` le serveur verra `<b>Bonjour</b>`. 