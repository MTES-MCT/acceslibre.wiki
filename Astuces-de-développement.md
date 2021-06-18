### Shell interactif

```
$ ./manage.py shell_plus
```

Pour activer le rechargement automatique :

```
%load_ext autoreload
%autoreload 2
```

### Astuce Postgres

#### Lancer psql en local

```
$ sudo -u postgres psql
```

#### Supprimer et recréer la base puis importer un dump

```
$ psql -U postgres -c "drop database access4all;"
$ psql -U postgres < bin/create_db.sql
$ pg_restore --clean --if-exists --no-owner --no-privileges \
  --dbname "postgres://access4all:access4all@localhost/access4all" \
  <path to dump.pgsql>
$ ./manage.py migrate
```