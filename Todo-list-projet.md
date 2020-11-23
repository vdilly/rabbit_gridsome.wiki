## Installation
### Repo
- [ ] Créer 2 repo github (front et wp)
- [ ] Cloner gridsome git@github.com:vdilly/rabbit_gridsome.git et push repo
- [ ] DL https://github.com/vdilly/rabbit_wordpress et push repo
### Hosting
- [ ] Créer dossier ftp public_html hostinger
- [ ] Git ftp du Wordpress + git ftp init
```
[git-ftp]
	url = ftp://45.13.252.14:21
	remote-root = /domains/vdillyprod.tech/public_html/[monprojet]
	user = u691284750
	password = ***************
	syncroot = .
```
- [ ] Créer BDD dans hostinger, log dans keepass
- [ ] Importer la BDD rabbit
- [ ] changer dans la table wp_options
- [ ] Accéder au site pour config wp-config distant
- [ ] dans le BO param/general/permaliens et enregistrer (pour activer API)
- [ ] Changer le mdp admin, log dans keepass
### Front
- [ ] npm install
- [ ] .env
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
- [ ] netlify.toml, même valeur sauf
```GRIDSOME_SITE_URL = "https://monprojet.vdillyprod.tech"```
- [ ] /static/_redirects le /admin
- [ ] Changer sitename dans gridsome.config.js
### Build Netlify
- [ ] Créer un compte netlify pour le client
- [ ] Netlify: créer site via github
- [ ] Editer le nom du site
- [ ] Custom domain: monprojet.vdillyprod.tech
- [ ] Trigger verify dns configuration dans https (etape 3 du dashboard)
- [ ] Hostinger: domain/zone dns => Cname : monprojet => monprojet.netlify.com
- [ ] [Configurer le hook WP](https://github.com/lukethacoder/wp-webhook-netlify-deploy#where-do-i-get-the-field-data-from)
### Plugins
#### BackWpup
- [ ] Liaison Dropbox, configurer le répertoire
#### Cloudinary
- [ ] Activer l'extension et renseigner la clé d'api
- [ ] Check si les img sont bien uploadées
#### Formulaire de contact de base
- [ ] Créer un compte usebasin pour le client
- [ ] Le renseigner dans action en BO
### RGPD
- [ ] Change site name dans index.html
### Analytics
- [ ] Créer un compte analytics et mettre à jour le UA dans index.html
## Mise en prod
### BO
- [ ] Changer le log de connexion editor pour la boîte
- [ ] Vérifier que le BO est épuré comme il faut pour l'éditor
### SEO
- [ ] gridsome.config.js retirer le disallow des robots
- [ ] Faire une passe sur chaque page voir si on a bien le title/description
- [ ] Check le sitemap
- [ ] Image par défaut des socials Yoast
- [ ] Title et desc HP
- [ ] Favicon
### Obligé
- [ ] Mentions légales
### Nom de domaine
- [ ] Rediriger la zone DNS du provider vers Netlify
- [ ] Changer le site_url dans le toml


