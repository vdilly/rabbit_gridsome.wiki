# Meta tags
On se concentre sur l'essentiel :
* Titre (+RS)
* Description (+RS)
* Canonical
* Robots (en dur, à voir pour surcharger...)
* type de card des RS
* Image pour chaque RS
## Wordpress
Plugins requis :
* ACF Content Analysis for Yoast SEO
* Yoast SEO
* Yoast to REST API 1.4.2 (impossible de le retrouver, je l'ai en local)

**Requis: ** Renseigner l'image par défaut des RS dans les réglages généraux de Yoast

## Mixin partagé
Dans page.js, une méthode seoBuilder permet de construire les méta données à part des données de YOAST. Elle comprend également 2 arguments, le titre du post et son content qui constituent des fallback au cas où rien n'est renseigné dans Yoast.

## Query
à faire sur chaque page
```graphql
blog: wordPressPage(id: $id){
    title
    content
    yoastMeta {
      yoastWpseoTitle
      yoastWpseoMetadesc
      yoastWpseoCanonical
      yoastWpseoFacebookType
      yoastWpseoFacebookTitle
      yoastWpseoFacebookDescription
      yoastWpseoFacebookImage
      yoastWpseoTwitterTitle
      yoastWpseoTwitterDescription
      yoastWpseoTwitterImage
      yoastWpseoSocialDefaults {
        ogDefaultImage
        twitterCardType
      }
    }
  }
```

Dans computed :
```js
  computed: {
    seo() {
      return this.seoBuilder(this.$page.blog.yoastMeta, this.title, "");
    }
```

Et les métaInfos :

```js
metaInfo() {
    return {
      title: this.seo.title,
      link: this.seo.link,
      meta: this.seo.meta
    };
  }
```

## Gridsome config
Editer le title template dans la config pour retirer le siteName qui se prepend en double :
```js

module.exports = {
  siteName: "Rabbit",
  titleTemplate: "%s",
```

# Sitemap
[Voir plugin ici](https://gridsome.org/plugins/@gridsome/plugin-sitemap)

# Robots.txt
[Voir plugin ici](https://www.npmjs.com/package/gridsome-plugin-robots-txt)

# Favicon
[Documentation officielle](https://gridsome.org/docs/config/#icon)

# Schema.org (balisage)
[Utiliser l'helper](https://www.google.com/webmasters/markup-helper/?hl=fr)

Ajouter sur une page donnée :
```js
export default {
  metaInfo: {
    script: [
      { innerHTML: '{"@context":"https://schema.org","@type":"Organization","url":"http://www.example.com","name":"Unlimited Ball Bearings Corp.","contactPoint":{"@type":"ContactPoint","telephone":"+1-401-555-1212","contactType":"Customer service"}}', type: 'application/ld+json' }
    ]
  }
}
```

# Analytics
A mettre dans index.html
```html
<!-- Cookie Consent by https://www.FreePrivacyPolicy.com -->
    <script type="text/javascript" src="//www.FreePrivacyPolicy.com/cookie-consent/releases/3.0.0/cookie-consent.js"></script>
    <script type="text/javascript">
        document.addEventListener('DOMContentLoaded', function() {
            cookieconsent.run({
                "notice_banner_type": "simple",
                "consent_type": "express",
                "palette": "light",
                "change_preferences_selector": "#changePreferences",
                "language": "fr",
                "website_name": "Rabbit"
            });
        });
    </script>

    <!-- GTAG -->
    <script type="text/plain" cookie-consent="tracking" async src="https://www.googletagmanager.com/gtag/js?id=UA-155176140-1"></script>
    <script type="text/plain" cookie-consent="tracking">
        window.dataLayer = window.dataLayer || []; function gtag() { dataLayer.push(arguments); } gtag('js', new Date()); gtag('config', 'UA-155176140-1', { 'anonymize_ip': true });
    </script>
    <!-- end of GTAG-->
    <!-- End Cookie Consent -->
```
Import: le anonymize_ip pour le RGPD 
Cette balise est entourée du script de cookie géré via [FreePrivacyPolicy](https://www.FreePrivacyPolicy.com).
Ce service permets d'inclure une bannière de cookie facilement, et de gérer les scripts à exécuter en fonction des choix de l'user. 