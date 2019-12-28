# Wordpress
Il est possible de créer des pages d'options globales différentes (header, footer etc ...) mais leurs propriétés sont partagées, il faut donc créer des noms de champs uniques. On peut simplement préfixer (header_logo, footer_logo ...)

# Router les options dans graphql
Les options sont accessible dans une seule entrée de collection.
```js
    const { data } = await axios.get(
      process.env.GRIDSOME_WP_URL + "/wp-json/acf/v3/options/option/"
    );

    const collection = actions.addCollection({
      typeName: "AcfOption"
    });
    collection.addNode(data.acf);
```