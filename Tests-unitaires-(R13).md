# Test coté front du Javascript en Qunit
Nous avons décidé d'utilisé cette librairie étant donné que celle-ci se prêtait mieux à notre projet et était plus simple à implémenter.

Nous avons effectué des tests sur la fonctionnalité d'inscription où l'on test toutes les possibilités d'entrées de l'utilisateur:
*  le matricule:

Ces tests sont effectués en utilisant la fonction qui contient la REGEX:

`function validateMatricule(matricule) {
    if (matricule.length === 8) {
        let re = /HE\d\d\d\d\d\d/;
        return re.test(matricule);
    } else {
        return false;
    }
}`

Nous vérifions que celui-ci a la bonne longueur, le bon format grâce à la REGEX (c'est à dire qu'il commence bien par HE et suivi de 6 chiffres):

`QUnit.test('Test regex matricule correct et longueur correct', function (assert) {
    assert.equal(validateMatricule('HE201587'), true);
});

QUnit.test('Test regex matricule incorrect', function (assert) {
    assert.equal(validateMatricule('HERT2049'), false);
});

QUnit.test('Test regex matricule trop long', function (assert) {
    assert.equal(validateMatricule('HE20158790'), false);
});

QUnit.test('Test regex matricule trop court', function (assert) {
    assert.equal(validateMatricule('HE2940'), false);
});`
*  l'email:

Ces tests sont effectués en utilisant la fonction qui contient la REGEX:

`function validateEmail(email) {
    let re = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
    return re.test(email);
}`

Nous vérifions que celui-ci possède un format correspondant à un email grâce à la REGEX (c'est à dire qu'il commence par des lettre ou chiffres suivis d'un @ et qui finis par un .be ou .fr ou .com ,...):

`QUnit.test('Test mail incorrect', function (assert) {
    assert.equal(validateEmail('remy.vase@hotmail.'), false);
});

QUnit.test('Test mail correct', function (assert) {
    assert.equal(validateEmail('remy.vase@hotmail.com'), true);
});`

*  la comparaison de mots de passes

Ces tests sont effectués en utilisant la fonction de comparaison de mot de passe:

`function compareMdp(premierMdp, deuxiemeMdp) {
    if (premierMdp === deuxiemeMdp) {
        return true;
    } else {
        return false;
    }
}`

Nous vérifions que les mots de passes entrés sont identiques:

`QUnit.test('Les deux mots de passes sont identiques', function (assert) {
    assert.equal(compareMdp('test1234', 'test1234'), true);
});

QUnit.test('Les deux mots de passes ne sont pas identiques', function (assert) {
    assert.equal(compareMdp('test1234', 'test12345'), false);
});`

Vous pouvez lancer les tests en lançant le projet en local et en accédant à l'URL suivante sur un navigateur web: 

"C:/wamp64/www/ProjetWeb2019-2020/SITE/Test/test.html"

# Test coté back end du php en phpUnit

Nous avons décidé d'utilisé cette librairie étant donné que celle-ci se prêtait mieux à notre projet et était plus simple à implémenté.

Ces différentes fonctionnalités sont testés en utilisant les requêtes préparé dans le fichier [dbAccess.php](https://github.com/ATHOOS/ProjetWeb2019-2020/blob/master/SITE/assets/php/dbAccess.php)

Nous avons effectué des tests sur la fonctionnalité d'inscription où l'on test toutes les possibilités d'entrées de l'utilisateur: [inscriptionTest.php](https://github.com/ATHOOS/ProjetWeb2019-2020/blob/master/SITE/Test/inscriptionTest.php)

Nous avons effectué des tests sur la fonctionnalité de connexion où l'on test toutes les possibilités d'entrées de l'utilisateur: [ConnexionTest.php](https://github.com/ATHOOS/ProjetWeb2019-2020/blob/master/SITE/Test/ConnexionTest.php)

Nous avons effectué des tests sur la fonctionnalité de modification d'atelier qui est possible si nous sommes créateur de celui-ci: [atelieUserTest.php](https://github.com/ATHOOS/ProjetWeb2019-2020/blob/master/SITE/Test/atelierUserTest.php)

Afin d'exécuter les test il faut avoir PHP 7.3 installer sur sa machine et [phpUnit](https://phpunit.de/getting-started/phpunit-9.html) ou alors en exécutant la commande suivante: "composer require --dev phpunit/phpunit" dans le dossier racine du projet 

Et exécuter les commandes suivante en invite de commande:

"./vendor/bin/phpunit SITE\Test\inscriptionTest.php"

"./vendor/bin/phpunit SITE\Test\ConnexionTest.php"

"./vendor/bin/phpunit SITE\Test\atelierUserTest.php"






