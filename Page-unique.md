Création d'une page unique, avec son propre template et ses propres champs. Par exemple, une page about :
# Wordpress
## Créer le template pour le BO

Dans le dossier thème, créer un fichier `about.php` et y écrire la ligne suivante : 

```php
<?php /* Template Name: About */ ?> 
```

## Créer les champs custom

Via ACF, créer une groupe de champs à intégrer aux page remplissant la condition modèle = About

## Créer la page en BO

Dans le BO, créer une page, lui attribuer le modèle About et remplir quelques champs

# Gridsome

## Créer la route
Dans /server/pages.js, créer une condition dans la boucle de création de pages. On récupère le slug de WP pour créer la route.
```js
allWordPressPage.edges.forEach(function({ node }) {
    if (node.template == "about.php") {
      createPage({
        path: `/${node.slug}`,
        component: `./src/templates/About.vue`,
        context: {
          template: "about",
        ariane: [
          {
            label: "Blog",
            link: "/blog"
          },
          {
            label: node.title,
            link: `/blog/${node.slug}`
          }
        ],
          id: node.id
        }
      });
    }
```
## Récupérer les données (exemple)
**Prérequis:** ACF to REST API, Yoast to REST API pour avoir tous les champs needed

Dans le fichier About.vue, créer une <page-query></page-query> , grâce à l'ID passé en context dans le point précédent, on peut query une single page :
```graphql
query($id: ID){
  about: wordPressPage(id: $id){
    title
    content
    acf{}
    yoastMeta{
      yoastWpseoTitle
      yoastWpseoMetadesc
    }
  }
}
```

Puis dans computed :
```js
  computed: {
    about(){
      return this.$page.about.edges[0].node;
    }
  },
```

## Elements communs

### Mixins page
Voir doc Mixin page
```js
import pageMixin from "~/js/mixins/page";
export default {
  mixins: [pageMixin],
```
