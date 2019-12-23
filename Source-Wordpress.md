# Wordpress headless as source
## Single page creation
Création d'une page unique, avec son propre template et ses propres champs. Par exemple, une page about :
### Wordpress
**1. Créer le template pour le BO**

Dans le dossier thème, créer un fichier `about.php` et y écrire la ligne suivante : 

```php
<?php /* Template Name: About */ ?> 
```

**2. Créer les champs custom**

Via ACF, créer une groupe de champs à intégrer aux page remplissant la condition modèle = About

**3. Créer la page en BO**

Dans le BO, créer une page, lui attribuer le modèle About et remplir quelques champs

### Gridsome

1. Créer un fichier src/pages/About.vue 
2. Récupérer les données (exemple)
**Prérequis:** ACF to REST API, Yoast to REST API pour avoir tous les champs needed

Dans le fichier About.vue, créer une <page-query></page-query>
```graphql
{
  about: allWordPressPage(filter: {template: {eq: "about.php"}}) {
    edges {
      node {
        slug
        acf{titre}
        yoastMeta{
          yoastWpseoTitle
        }
      }
    }
  }
}
```

Puis dans computed :
```js
  computed: {
    home(){
      return this.$page.about.edges[0].node;
    }
  },
```