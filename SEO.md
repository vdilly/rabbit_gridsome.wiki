# Wordpress
Plugins requis :
* ACF Content Analysis for Yoast SEO
* Yoast SEO
* Yoast to REST API 1.4.2 (impossible de le retrouver, je l'ai en local)

# Query

```graphql
```

Dans computed :
```js
    seo() {
      return this.$page.blog.yoastMeta;
    }
```