# Workflow de développement

1. Créer une PR
2. Review
3. Quand validée, la PR est mergée sur la branche `master`, qui est alors automatiquement déployée sur le serveur de recette ([recette-access4all.osc-fr1.scalingo.io](https://recette-access4all.osc-fr1.scalingo.io/))
5. Une fois la recette effectuée et validée, on merge master dans la branche `production`, qui sera à sont tour automatiquement déployée en production ([acceslibre.beta.gouv.fr](http://acceslibre.beta.gouv.fr/))