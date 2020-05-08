## Github

- Créer un projet [monprojet] et un autre projet [monprojet_wp]

## Local

- Créer un dossier [monsite]/front et /wordpress en local
- DL https://github.com/vdilly/rabbit_wordpress dans /wordpress
- DL de rabbit (branche wordpress) dans /front : 
```git@github.com:vdilly/rabbit_gridsome.git ```
- Dans /front :
Supprimer le dosier git, puis :
```
git init
git add .
git commit -m "Init"
git remote add origin git@github.com:vdilly/[monprojet].git
git push -u origin master
```
- même opération pour /wordpress sur le repo [monprojet_wp]

## VSCode
- Créer un Workspace contenant le dossier /front et /wordpress
- L'enregistrer à la racine de /monprojet en local

## WP hosting
- Créer un dossier /monsite dans public_html du ftp hostinger. 
- Configurer git ftp de /wordpress pour livrer dans ce ftp /monsite :
```
[git-ftp]
	url = ftp://45.13.252.14:21
	remote-root = /domains/vdillyprod.tech/public_html/[monprojet]
	user = u691284750
	password = ***************
[git-ftp]
	url = ftp://45.13.252.14:21
	remote-root = /domains/vdillyprod.tech/public_html/monsite
	user = u691284750
	password = Ub120210121992**
	syncroot = .
```
- Livrer le Wordpress sur le ftp :
```git ftp init```
Cette opération prend du temps, mais ça ne nous empêche pas de continuer l'installation.
- Créer un sous domaine dans hostinger :
- Créer une BDD dans hostinger : [panel hostinger](https://hpanel.hostinger.com/hosting/vdillyprod.tech/databases/my-sql-databases)
- Dans Keepass, créer une entrée Monprojet, et créer les logs de la BDD (nom bdd, user, mdp, host)
- importer l'image boilerplate de la BDD (qui se trouve dans /wordpress en local)
- dans la table wp_options changer les urls de wp pour ce /monsite :
remplacer ``https://vdillyprod.tech/rabbit/admin`` par ``https://vdillyprod.tech/monprojet`` dans les deux entrées "siteurl" et "home"

*Pour cette étape, il faut que le GIT FTP INIT soit terminé, si ce n'est pas le cas, passer à l'étape suivante et revenir ici une fois finis :*
- Modifier wp-config distant pour pointer sur cette BDD crée (infos rentrées dans keepass). Pour ça il suffit d'accéder au site ( www.vdillyprod.tech/monprojet), le prompt devrait se lancer tout seul
- Une fois correctement installé, dans le WP, aller dans parametres / Général et /permaliens et cliquer sur enregistrer (pour activer l'api WP correctement)
- Il est conseillé de changer également le mdp Admin, et de le noter dans keepass

## Gridsome

- npm install
- Copier coller .env + adapter les valeurs :

```
GRIDSOME_SITE_URL=http://localhost:8080  (adresse du site, ici pour le local)
GRIDSOME_WP_URL : https://vdillyprod.tech/monprojet  (adresse du vrai WP)
GRIDSOME_WP_PROD_URL=    (laisser vide pour l'instant)
GRIDSOME_WP_PREPROD_URL=    (laisser vide pour l'instant)

Ces valeurs servent au find & replace des url provenant de la BDD WP (fonction parseWpUrl dans gridsome)
GRIDSOME_WP_PERSO_URL=https://vdillyprod.tech/monprojet
GRIDSOME_WP_LOCAL_URL=http://wordpress.local
GRIDSOME_WP_FRAMEWORK_URL=https://vdillyprod.tech/rabbit/admin
```
- Adapter ces mêmes valeurs dans netlify.toml, sauf pour :
```GRIDSOME_SITE_URL = "https://vdillyprod.tech/monprojet"   (adresse du site final, qui sera changé plus tard si on lui branche un autre nom de domaine)```
- dans /static/_redirects , changer l'adresse du Back-office : 
```/admin  https://vdillyprod.tech/monprojet ```
- Changer le sitename dans gridsome.config.js

## Build Netlify

- Sur netlify crer un site via le repo github
- Build le site
- Editer le nom du site sur Netlify (monprojet.netlify.com par exemple)
- Etape 2 dashboard: Custom domain: monprojet.vdillyprod.tech
- Etape 3 dashboard Trigger verify dns configuration dans https
- brancher le sous domaine de Hostinger à Netlify (sur hostinger /domain/zoneDNS, ajouter un CNAME)
Hôte: monprojet
Pointe vers: monprojet.netlify.com

## Configuration des Plugins wordpress
[Liste des plugins WP](https://github.com/vdilly/rabbit_gridsome/wiki/Plugins-Wordpress)


## Indexation
Ne pas oublier que par défaut, l'indexation du site est désacivée dans robots.txt
Penser aussi à changer l'image par défaut des RS SEO

## API tiers

### Gtag
Commenter le GTAG qu'il y a dans index.html (il est branché sur mon site)

### Cloudinary
Créer un compte `vdilly.prod+nomduprojet@gmail.com`
Dans WP : lier la clé d'api + Maj les images :

Aller dans la bibliothèque, selectionner toutes les images puis `Migrate away from Cloudinary`, ensuite resélectionner le tout puis `Migrate to Cloudinary` (ça ajoute les images de l'ancien cloudinary vers le nouveau fraichement configuré)
