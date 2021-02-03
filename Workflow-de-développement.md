Une fois le sprint planning effectué et les cartes positionnées dans le backlog de sprint [sur Trello](https://trello.com/b/dNS4qAzA/acceslibre-tech) :

1. Prendre une carte dans la colonne *Sprint*
1. La déplacer dans *Doing*
1. Créer une PR, demander une revue technique
1. Quand revue technique OK, la PR est mergée sur la branche `master`, qui est alors automatiquement déployée sur le serveur de recette ([recette-access4all.osc-fr1.scalingo.io](https://recette-access4all.osc-fr1.scalingo.io/))
1. Déplacer la carte dans la colonne *À valider*
1. Une fois la recette effectuée et validée, un intra ajoute un commentaire sur la carte correspondante avec "Validé, bon pour mise en production" (il ou elle peut éventuellement faire des retours complémentaires)
1. On merge alors master dans la branche `production`, qui est à son tour automatiquement déployée en production ([acceslibre.beta.gouv.fr](http://acceslibre.beta.gouv.fr/))
1. Déplacer la carte dans *Done*