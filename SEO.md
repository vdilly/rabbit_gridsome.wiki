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
<!DOCTYPE html>
<html ${htmlAttrs}>

<head>
  <!-- Global site tag (gtag.js) - Google Analytics -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=UA-155176140-1"></script>
  <script>
    window.dataLayer = window.dataLayer || [];

    function gtag() {
      dataLayer.push(arguments);
    }
    gtag('js', new Date());

    gtag('config', 'UA-155176140-1');
  </script>
  ${head}
</head>

<body ${bodyAttrs}>
  ${app}
  ${scripts}
</body>

</html>
```
