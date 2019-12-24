Il nous faut :
* Une page spécifique à laquelle on pourra attribuer un template précis [voir Single page creation](https://github.com/vdilly/rabbit_gridsome/wiki/Single-page-creation)
* Récupérer côté gridsome la liste des éléments en les paginant
* Gérer le cas des différentes taxonomies

# Wordpress
On ne va pas utiliser les archives buildt-in de Wordpress, ça n'apporte aucun avantage. On va [créer une single-page spécifique](https://github.com/vdilly/rabbit_gridsome/wiki/Single-page-creation)

# Gridsome
## [Créer la route](https://github.com/vdilly/rabbit_gridsome/wiki/Single-page-creation#cr%C3%A9er-la-route)
## Créer les routes d'une taxonomie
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
On a besoin ici des données de notre page blog, et de la liste des articles avec les métas permettant de paginer (buildt in graphql)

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
    }
  }
}
```

Dans nos computed, on va filtrer la liste des articles en fonction de la présence ou non d'un tag dans le context (provenant de gridsome.server). Si un tag est présent, on filtre l'array en retournant que les objets qui comportent le slug du tag dans leur liste de tag.

```js
  computed: {
    articleList() {
      const _this = this,
        articleList = this.$page.articles.edges,
        tag = this.$context.tag;

      if (!tag) return articleList;
      return articleList.filter(function({ node: { tags } }) {
        return tags.find(el => el.slug == tag.slug) ? true : false;
      });
    },
    blog() {
      return this.$page.blog;
    }
  },
```

## Pagination
On utilise un [composant buildt in gridsome](https://gridsome.org/docs/pagination/#pager-component)
```html
<Pager :info="$page.articles.pageInfo" />
```
