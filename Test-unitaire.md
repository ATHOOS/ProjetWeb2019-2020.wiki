# Test coté front du Javascript en Qunit
Nous avons décidé d'utilisé cette librairie étant donné que celle-ci se prêtait mieux à notre projet et était plus simple à implémenté.

Nous avons effectué des tests sur la fonctionnalité d'inscription où l'on test toutes les possibilités d'entrées de l'utilisateur:
*  le matricule:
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
*  l'email
*  la comparaison de mot de passe

# Test coté back end du php en phpUnit