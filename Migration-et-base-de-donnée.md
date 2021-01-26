## Générer et appliquer les migrations du modèle de données

Générer les migrations :

```
$ python manage.py makemigrations
```

Appliquer les migrations :

```
$ python manage.py migrate
```

Vous devez relancer le serveur pour que les changements soient pris en compte.

## Réinitialiser les migrations

Une commande spécifique est disponible :

```
$ python manage.py reset_migrations
```

## Réinitialiser la base de données

:warning: Attention, cela supprimera toutes les données dans la base.

```
$ python manage.py flush
```

## Générer les graphes du modèle de données

Il est possible de générer les diagrammes de la structure du modèle de données métier Acceslibre en installant [GraphViz](https://www.graphviz.org/) sur votre machine et en exécutant la commande dédiée :

```
$ sudo apt install graphviz
$ ./makegraphs.sh
```

Les diagrammes au format PNG sont générés dans le répertoire `graphs` à la racine du dépôt.
