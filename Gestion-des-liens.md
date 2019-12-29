# parseWpUrl()
Une fonction globale est disponible et remplace toutes les WP_URL par SITE_URL (env. variable)
```
GRIDSOME_SITE_URL=http://localhost:8080
GRIDSOME_WP_URL=http://wordpress.local

GRIDSOME_WP_PROD_URL=
GRIDSOME_WP_PREPROD_URL=
GRIDSOME_WP_PERSO_URL=https://vdillyprod.tech/rabbit/admin
GRIDSOME_WP_LOCAL_URL=http://wordpress.local
```
Les liens établis en BO ne changent pas lorsqu'on migre la BDD. Donc si un liens a été mis en local et un en preprod, il faudra tester les 2 urls et les remplacer par la prod, d'où le besoin de stocker toutes les URL WP utilisées au cours du projet.

# Wordpress

Dans wordpress il faut gérer la structure des permalinks pour rajouter /blog/ devant les articles par exemple.
Attention si un changement de permalink a été effectué, il faut passer en revu tous les liens internes dans WP.