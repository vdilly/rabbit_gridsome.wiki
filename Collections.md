Il nous faut :
* Une page spécifique à laquelle on pourra attribuer un template précis [voir Single page creation](https://github.com/vdilly/rabbit_gridsome/wiki/Single-page-creation)
* Récupérer côté gridsome la liste des éléments en les paginant
* Gérer le cas des différentes taxonomies

# Wordpress
On ne va pas utiliser les archives buildt-in de Wordpress, ça n'apporte aucun avantage. On va [créer une single-page spécifique](https://github.com/vdilly/rabbit_gridsome/wiki/Single-page-creation).
On lui crée un champ ACF si beosin, pour par exemple créer un champ de thumbnail par défaut.

# Gridsome
## [Créer la route](https://github.com/vdilly/rabbit_gridsome/wiki/Single-page-creation#cr%C3%A9er-la-route)
## Créer les routes d'une taxonomie
/!\ pour l'instant ça marche pas, voir https://github.com/gridsome/gridsome/issues/899
Par exemple les tags d'un blog, dans server/pages.js :
```js
const {
    data: { allWordPressPostTag: allWordPressPostTag }
  } = await graphql(`
    {
      allWordPressPostTag {
        edges {
          node {
            id
            slug
          }
        }
      }
    }
  `);
```

Puis on agrémente notre code déjà crée pour la route de la page archive.
Pour chaque tag, on crée la route avec le format d'url que l'on veut, on redirige vers Blog.vue avec en passant le tag en contexte. On oublie pas de passer le node.id correspondant à la page d'archive elle même.

```js
// Blog
    if (node.template == "blog.php") {
      createPage({
        path: `/blog`,
        component: `./src/templates/Blog.vue`,
        context: {
          template: "blog",
          id: node.id
        }
      });

      allWordPressPostTag.edges.forEach(function(edge) {
        createPage({
          path: `/blog/tag/${edge.node.slug}`,
          component: `./src/templates/Blog.vue`,
          context: {
            pageIs: "blog",
            id: node.id,
            tag: edge.node
          }
        });
      });
    }
```
## Récupérer les données
On a besoin ici des données de notre page blog, et de la liste des articles avec les métas permettant de paginer (buildt in graphql).
On a aussi besoin de la liste de tags, avec pour chaque tag, la liste des posts qui lui est associé (liste qui doit aussi être paginée).
Les taxonomies ont une propriété "belongsTo" qui rempli ce rôle et qu'on peut paginer. [Plus d'infos](https://gridsome.org/docs/pagination/#paginated-taxonomy-pages).
On va utiliser un fragment pour éviter de répéter notre query sur WordpressPost :

```graphql
query($page: Int, $id: ID) {
  metadata{
    siteUrl
  }
  blog: wordPressPage(id: $id){
    title
    content
    yoastMeta{
      yoastWpseoTitle
      yoastWpseoMetadesc
    }
  }
  articles: allWordPressPost(perPage: 12, page: $page) @paginate {
    pageInfo{
      totalPages
      currentPage
    }
    edges {
      node {
        ...Teaser
      }
    }
  }
  tags: allWordPressPostTag {
    edges {
      node {
        slug
        belongsTo(perPage: 12, page: $page) @paginate {
          pageInfo {
            totalPages
            currentPage
          }
          edges {
            node {
              ...on WordPressPost{
                ...Teaser
              }
            }
          }
        }
      }
    }
  }
}
fragment Teaser on WordPressPost{
  slug
  sticky
  title
  date
  tags{
    slug
    title
  }
  excerpt
  content
}
```

Dans nos computed, on a besoin d'une liste d'article qui va dépendre de la présence d'un tag dans notre $context, mais aussi d'un pageInfo (pour la pagination) qui dépendra de ce tag.
* Si pas de tag => on retourne la liste de tous les posts et le pageInfo de allWordpressPost
* Si un tag => on retourne la liste des "belongsTo" de ce tag et le pageInfo de ce tag précis

```js
  computed: {
    blog() {
      return this.$page.blog;
    },
    tagList() {
      return this.$page.tags.edges;
    },
    urlTag() {
      const urlTag = this.$context.tag;
      return urlTag
        ? this.tagList.find(el => el.node.slug == urlTag.slug).node
        : null;
    },
    articleList() {
      const articleList = this.$page.articles.edges;
      if (!this.urlTag) return articleList;
      return this.urlTag.belongsTo.edges;
    },
    pageInfo() {
      if (!this.urlTag) return this.$page.articles.pageInfo;
      return this.urlTag.belongsTo.pageInfo;
    }
  },
```

## Pagination
On utilise un [composant buildt in gridsome](https://gridsome.org/docs/pagination/#pager-component)
```html
<Pager :info="pageInfo" />
```
On a aussi besoin du script /js/plugins/domChange qui permet d'écouter les changements de node sans rechargement de page (notamment pour le lazyImg). La pagination ne recharge pas la page, on va donc écouter les mutations de type node sur la liste des articles. Pour ça on attache simplement un attribut `[domChange]` au ul.