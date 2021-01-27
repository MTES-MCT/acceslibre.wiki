Installez [homebrew](https://brew.sh/), puis :

```
$ brew install python@3.8 pipenv gdal
```

Vous devriez obtenir une notice spécifiant le chemin vers l'executable Python installé :

```
Python has been installed as
  /usr/local/opt/python@3.8/bin/python3
````

Créez un virtualenv avec cette version spécifique de Python :

```
$ pipenv --python /usr/local/opt/python@3.8/bin/python3
```

Configurez votre fichier `.env` comme spécifié dans le [README](https://github.com/MTES-MCT/acceslibre/blob/master/README.md), puis activez le virtualenv et installez les paquets :

```
$ pipenv shell
$ pipenv install
```

Installer [Postgres.app](https://postgresapp.com/), sans oublier de linker les exécutables :

```
$ sudo mkdir -p /etc/paths.d
$ echo /Applications/Postgres.app/Contents/Versions/latest/bin | sudo tee /etc/paths.d/postgresapp
```

Executez les commandes d'initialisation SQL :

```
$ psql postgres -f bin/create_db.sql
$ echo "ALTER ROLE access4all SUPERUSER;" | psql postgres
```

Idéalement, récupérez un dump de la base de données de production via l'interface Scalingo et importez-le :

```
$ pg_restore --clean --if-exists --no-owner --no-privileges --dbname $DATABASE_URL 20201111163942_access4all_8677.pgsql
```

Si vous préférez partir d'une base vierge, ne pas oublier d'appliquer les migrations initiales :

```
$ ./manage.py migrate
```

Vous pouvez maintenant lancer le serveur de développement :

```
$ npm run start:both
```