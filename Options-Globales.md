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

# Cas des menus

Ne pas oublier de déclarer le type du menu dans l'api schéma
```js

    // Type Menu
    actions.addSchemaTypes(`
      type AcfOption implements Node @infer{
        header_menu: [MenuEntry]
      }
      type MenuEntry{
        acf_fc_layout: String
        label_is_link: Boolean
        label: String
        liens: Liens
        submenu : [SubMenuEntry]
      }
      type SubMenuEntry{
        liens: Liens
      }
      type Liens {
        title: String
        url: String
        target: String
      }
    `);

    actions.addSchemaResolvers({
      AcfOption: {
        async header_menu(obj) {
          return obj.header_menu;
        }
      },
```