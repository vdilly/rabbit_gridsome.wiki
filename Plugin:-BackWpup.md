# Backup Wordpress
## Plugin Backwpup
On l'utilise pour créer des backup qu'on hébergera sur dropbox.
Pour ça on crée une tâche :
* Dans général, éléments de la tâche : BDD + files + liste des extensions
* Dans générals, destination : vers dropbox
* Plannification : lancement cron Wordpress
* dans Fichiers: On exclue wp-admin et includes (fichiers d'installation de base)
* Extensions: on nomme le fichier Pluginlist.txt
* Vers dropbox : on configure l'authentification et on met dossier de destination /Monprojet/, on conserve que 5 fichiers dans ce dossier

Cette tâche peut être lancée manuellement.
/!\ elle ne sera pas lancée automatiquement la nuit, car le cron de WP a besoin de traffic pour être lancé. Vu que notre front est ailleurs, la tâche se lancera ue s'il y a du traffic dans le BO. Ce qui nous arrange, car si pas de traffic BO = pas de modification à backup, on économise des traitements inutiles.

## Mettre à jour le repo Github
- Dans l'admin, télécharger un Backup de WP
- Remplacer les fichier/dossiers suivants :
  * tous les fichiers.php à la racine sauf wp-config.php
  * pluginList.txt
  * .htaccess
  * /wp-content
- commit ces changements