# TODO PROJET RABBIT

## Installation dev

### Repo

- [ ]  Créer 2 repo github (front et wp)
- [ ]  Cloner front https://github.com/vdilly/rabbit-nuxt et push repo
- [ ]  DL [https://github.com/vdilly/rabbit_wordpress](https://github.com/vdilly/rabbit_wordpress) et push repo

### Wordpress hébergé

- [ ]  Créer dossier ftp public_html hostinger
- [ ]  Git ftp du Wordpress + git ftp init

```
[git-ftp]
	url = <ftp://45.87.81.20:21>
	remote-root = /domains/vdillyprod.tech/public_html/[monprojet]
	user = u691284750
	password = ***************
	syncroot = .

```

- [ ]  Créer BDD dans hostinger, log dans keepass
- [ ]  Importer la BDD rabbit2/__INIT
- [ ]  changer dans la table wp_options
- [ ]  Accéder au site pour config wp-config distant
- [ ]  dans le BO param/general/permaliens et enregistrer (pour activer API)
- [ ]  Changer le mdp admin, log dans keepass
- [ ]  Extraire __INIT/uploads sur le ftp dans wp-content/uploads

### Front local

- [ ]  npm install
- [ ]  .env
    - [ ]  Changer WP_API_URL pour l’url du wp qu’on vient de deploy
    - [ ]  Changer site name

```toml
NODE_ENV="prod"
DEV_TOOLS="true"

WP_API_URL_dis="https://vdillyprod.tech/rabbit2/wp-json"
WP_API_URL="http://rabbit.local/wp-json"
SITE_URL="http://localhost:3000"
SITE_NAME=""

WP_URL="https://vdillyprod.tech/rabbit2"
WP_RABBIT1_URL="https://vdillyprod.tech/rabbit/admin"
WP_LOCAL_URL="http://rabbit.local"
IMAGE_URL="https://vdillyprod.tech/rabbit2"

Partie mailjet :
ADMIN_EMAIL="vdilly.prod@gmail.com"
CONTACT_SENDER="vdilly.prod@gmail.com"
MAILJET_PUBLIC_KEY=""
MAILJET_PRIVATE_KEY=""
```

- [ ]  netlify.toml
    - [ ]  Même valeurs que .env
    - [ ]  Edit SITE_URL pour le build global et le develop deploy
    site.netlify.app
    develop—site.netlify.app
- [ ]  /static/_redirects le /admin

### Front Netlify

- [ ]  Créer un compte netlify [vdilly.prod+client@gmail.com](mailto:vdilly.prod+client@gmail.com), log keepass
- [ ]  Netlify: créer site via github
- [ ]  Editer le nom du site.netlify.app

### Formulaire Mailjet

- [ ]  Créer un compte mailjet [vdilly.prod+client@gmail.com](mailto:vdilly.prod+client@gmail.com)
- [ ]  Renseigner la clé public et privée dans .env et .toml

---

## Développement

- [ ]  Retirer les pages unused du BO (about, blog, services…) et vider les blocs de Rabbit de la HP etc
- [ ]  Dans AllBlocs.vue retirer tous les imports, on les ajoute un à un à la main selon ce qu’on a besoin (c’est pour l’optimisation)

---

## Mise en prod

### Divers

- [ ]  ADMIN_EMAIL ⇒ email du receiver des form chez le client
- [ ]  CONTACT_SENDER ⇒ ??? Faut une adresse côté client validée sur mailjet ?

### BO

- [ ]  [[Configurer le hook WP](https://github.com/lukethacoder/wp-webhook-netlify-deploy#where-do-i-get-the-field-data-from)](https://github.com/lukethacoder/wp-webhook-netlify-deploy#where-do-i-get-the-field-data-from)
- [ ]  Désactiver easy populate post et virer les contenus de tests article et pages
- [ ]  Changer le log de connexion editor pour la boîte
- [ ]  Vérifier que le BO est épuré comme il faut pour l'éditor

************************************Paramètres globaux************************************

- [ ]  Image article par défaut
- [ ]  Image meta par défaut
- [ ]  Retirer les data structured
- [ ]  Nom du site meta

**********Pages**********

- [ ]  Page/HP retirer meta title et description de rabbit
- [ ]  Retirer la page showcase blocs, page de test et sous pages
- [ ]  Retirer page services, a propos, blog, articles, contact si elles ont pas été utilisées

### SEO

- [ ]  nuxt.config.js retirer le disallow des robots
- [ ]  Faire une passe sur chaque page avec SEOVISU
- [ ]  SEO checker de tout le site Ahref
- [ ]  Favicon
- [ ]  Optimisation lighthouse de la HP

### Analitycs

- [ ]  Voir avec le client ce qu’on met en place, quel reporting il veut, s’il a besoin d’aide etc

### Obligé

- [ ]  Mentions légales
    - [ ]  M’intégrer dans les mentions
- [ ]  Politiques de conf

### Nom de domaine

- [ ]  Rediriger la zone DNS du provider vers Netlify
- [ ]  Changer le site_url dans le toml