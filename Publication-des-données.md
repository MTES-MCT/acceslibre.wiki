### Génération du schema
Commande Django `./manage.py generate_schema`

Copier le schema généré /erp/export/static/schema.json sur le repo [acceslibre-schema](https://github.com/MTES-MCT/acceslibre-schema) et [suivre les instructions du wiki](https://github.com/MTES-MCT/acceslibre-schema/wiki) pour publier/mettre à jour le schema

### Export OpenData
* Automatique: En production une fois par jour (via le scheduler)

* Manuellement:  
  Commande Django `./manage.py export_to_datagouv`  
  Se rendre sur la page du dataset: https://www.data.gouv.fr/fr/admin/dataset/60a528e8b656ce01b4c0c0a6/  
  Cliquer sur le jeu de données -> Editer -> Remplacer le jeu de données (attention, le nom du fichier sera utilisé comme nom du jeu de données