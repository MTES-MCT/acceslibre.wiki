L'application est hébergée sur la plateforme [Scalingo](https://scalingo.com/).

# Environnement de Production

## Configuration préliminaire

Il faut installer l'outil en ligne de commande `scalingo`. Vous trouverez les instructions [ici](https://doc.scalingo.com/cli).

Une fois l'installation effectuée, vous pouvez ajouter votre clé publique SSH :

```
$ scalingo keys-add <user> ~/.ssh/id_rsa.pub
```

Note: replacez `<user>` par le nom que vous voulez donner à votre clé sur Scalingo.

Vous pouvez maintenant vous authentifier en ligne de commande :

```
$ scalingo login
```

Ensuite, il faut ajouter le remote git suivant :

```
git remote add scalingo git@ssh.osc-fr1.scalingo.com:access4all.git
```

Enfin, il faut positionner les variables d'environnement applicatives :

```
$ scalingo -a access4all env-set SECRET_KEY="<insérez la valeur ici>"
$ scalingo -a access4all env-set SENTRY_DSN="<insérer la valeur ici>"
$ scalingo -a access4all env-set EMAIL_HOST="<insérez la valeur ici>"
$ scalingo -a access4all env-set EMAIL_PORT=<insérez la valeur ici>
$ scalingo -a access4all env-set EMAIL_HOST_USER="<insérez la valeur ici>"
$ scalingo -a access4all env-set EMAIL_HOST_PASSWORD="<insérez la valeur ici>"
```

Vous pouvez alternativement fournir ou éditer ces variables d'environnement depuis [l'interface Web de Scalingo](https://my.osc-fr1.scalingo.com/), dans la section *Environment* de l'application cible.

Au besoin, redémarrez le conteneur applicatif pour prendre en compte une éventuelle modification :

```
$ scalingo --app access4all restart
```

## Activer l'extension postgis

Les instructions de mise en place et d'activation postgis sont disponibles [à cette adresse](https://doc.scalingo.com/languages/python/django/geodjango).

## Déployer l'application

### Sur l'environnement de recette

Le déploiement sur l'environnement de recette s'effectue automatiquement depuis master à chaque fois qu'il est mis à jour, ou alors au moyen des commandes git suivantes :

```
$ git checkout master
$ git pull
$ git push scalingo master
```

### Sur l'environnement de production

**Le déploiement en production s'effectue manuellement**, toujours depuis la branche `master` :

```
$ git co master
$ git pull
$ git co production
$ git pull
$ git rebase master
$ git pull --rebase
$ git push
```

# Environnement de Recette

La procédure de mise en place de l'environnement de recette est essentiellement similaire à celle de production. Il faut ajouter le remote git correspondant :

```
$ git remote add recette git@ssh.osc-fr1.scalingo.com:recette-access4all.git
```

Un déploiement manuel depuis votre ligne de commande locale s'effectue alors de la façon suivante :

```
$ git push recette master
```

## Importation des données de production

Pour que la recette soit simplifiée au maximum, l'environnement expose les données de production ; ainsi, chaque testeur retrouve son compte, ses ERP, la liste des communes, etc.

Pour (ré)initialiser la base de données de recette avec les données de production, procédez comme suit 👍 

1. Récupérez un dump des données de production (voir consignes section suivante)
1. Activez temporairement les connexions entrantes de la base postgres de recette depuis le dashboard addon Scalingo
1. Importez le dans la base de recette au moyen de la commande suivante :
    ```
    $ pg_restore --clean --if-exists --no-owner --no-privileges --dbname \
      "postgres://recette_acc_5380:<passwd>@recette-acc-5380.postgresql.dbs.scalingo.com:32560/recette_acc_5380?sslmode=prefer" \
      docs/backups/20210201230000_access4all_8677.pgsql
    ```
1. Désactivez les connexions entrantes de la base postgres de recette depuis le dashboard addon Scalingo

# Autres astuces

## Dump manuel de la base de données de production

La [procédure](https://doc.scalingo.com/databases/postgresql/dump-restore) est décrite dans la documentation de Scalingo.

## Restaurer la base depuis backup Scalingo

Téléchargez un backup [ici](https://db-osc-fr1.scalingo.com/dashboard/5e3400ce987e0b6ac394c116/backups), puis :

```
$ tar xvzf 20200326230000_access4all_8677.tar.gz
$ pg_restore --clean --if-exists --no-owner --no-privileges --dbname $DATABASE_URL 20200326230000_access4all_8677.pgsql
```

### Réinitialisation complète de la base et réimport d'un dump de données

Il peut parfois arriver de rencontrer des erreurs si vous tentez de restaurer un dump dont le schéma diffère de vos encours de développement. Par exemple :

```
...
pg_restore: while PROCESSING TOC:
pg_restore: from TOC entry 5; 3079 32768 EXTENSION postgis (no owner)
pg_restore: error: could not execute query: ERROR:  cannot drop extension postgis because other objects depend on it
DETAIL:  column geom of table public.erp_commune depends on type public.geometry
...
pg_restore: warning: errors ignored on restore: 1
```

En pareil cas, une solution rapide et efficace est de supprimer complètement votre base de développement locale, de la recréer et d'y réimporter un dump de données comme montré précédemment :

```
$ sudo -u postgres dropdb access4all
$ sudo -u postgres createdb access4all
$ pg_restore --clean --if-exists --no-owner --no-privileges --dbname $DATABASE_URL docs/backups/20200505092251_access4all_8677.pgsql
```

```
# Docker
$ docker-compose exec -T database pg_restore --clean --if-exists --no-owner --no-privileges -U access4all --dbname access4all < 20210224230000_access4all_8677.pgsql
```

Enfin, n'oubliez pas de rejouer d'éventuelles migrations non appliquées vis à vis de vos encours de développement :

```
$ python manage.py migrate
```