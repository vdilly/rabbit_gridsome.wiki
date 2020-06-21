# Spécifier la structure d'un champ ACF qui peut être nul (clone, flexible content...)

On ne peut pas modifier le type ACF directement, on va modifier le type Page, et créer notre variable ACF à la racine de la page à la place. Chaque subfield doit être détaillé, attention aux subfields géré par WP genre image. Un type existe déjà, en l'occurence WordPressAttachment, sans ça on a que l'id de l'image.
```js
    actions.addSchemaTypes(`
      type WordPressPage implements Node @infer{
        bloc1: Bloc
        bloc2: Bloc
        bloc3: Bloc
      }
      type Bloc{
        titre: String
        description: String
        image: image: WordPressAttachment
        bouton: BlocBouton
      }
      type BlocBouton{
        title: String
        url: String
        target: String
      }
    `);
```
On aura besoin d'un resolver pour lui dire que cette variable est reliée à la variable ACF.
```js
    actions.addSchemaResolvers({
      WordPressPage: {
        async bloc1(obj) {
          return obj.acf.bloc1;
        },
        async bloc2(obj) {
          return obj.acf.bloc2;
        },
        async bloc3(obj) {
          return obj.acf.bloc3;
        },
      },
    });
```
# Champs pouvant être nuls
Par exemple sur des champs de formulaire, on prévoit des champs requis. Mais si aucun champ n'est requis sur tout le site, la propriété "requis" n'est pas connue par Graphql. Il faut donc donner un soin particulier à la création des types.
Pour l'instant, dans tous les cas il faut recréer une nouvelle variable à la racine si on veut juste surcharger un champ, car on peut pas récup les champ acf existant et rajouter un champ. Il surcharge tout l'acf doncon devrait redéfinir tous les champs possible à la main => reloo. Donc on crée une autre variable à la racine, et un resolver qui renvoie la bonne value.

Dans cet exemple, c'est la solution reloo, on redéfinit tout(car c'est un truc qui devrait pas bouger entre chaque projet) :
Dans cette requête, acf.fields.requis n'existe pas est créé une erreur. Mais en stipulant précisément nos schémas, on arrive à un form.fields.requis qui lui a conscience que "requis" peut être null.
```graphql
    form {
      formTitle
      fields{
        requis
      }
    }
    acf {
      fields {
        requis
      }
    }
```

On va simplement créer nos différents Type, et expliciter les variables qu'il contient.
On devra aussi créer un résolver pour notre nouvelle propriété "form" sur le type WordpressPage. Le résolver est simple: on lui passe l'objet ACF de WordpressPage (Form héritera automatiquement des propriétés qu'il a en commun avec ACF).
```js
actions.addSchemaTypes(`
      type WordPressPage implements Node @infer{
        form: Form
      }
      type Form {
        ...
        fields: [FormFields]
      }
      type FormFields {
        ...
        requis: Boolean
      }
   ...
`)

```
# Exemple de resolver custom nested
```js
actions.addSchemaTypes(`
      type WordPressPage implements Node @infer{
        form: Form
      }
      type Form {
        ...
        fields: [FormFields]
      }
      type FormFields {
        ...
        requis: Boolean
      }
   ...
`)

actions.addSchemaResolvers({
      WordPressPage: {
        async form(obj) {
          return obj.acf;
        }
      },
      Form: {
        async fields(acf) {
          return acf.fields;
        }
      },
      FormFields: {
        async requis(field) {
          return field.requis ? field.requis : null;
        }
      }
...
})
```
Un résolver a comme premier argument le résultat du résolver de son parent. Ce qui veut dire qu'on a une hyérarchie qui se crée facilement :

* Page a un type Form, je le résoud en lui passant le champ acf complet
* Form hérite de toutes les variables d'acf qui matchent ses propriétés. Si on a donné les mêmes noms que les champs acf, il héritera de toutes les propriétés présentes dans ACF.
* On crée une surcharge de la propriété "requis" dans Form, et là on le résout comme on veut.

# Récursive
Pour l'instant c'est pas géré par gridsome j'ai l'impression, sinon cette ressource est bien [https://github.com/graphql/graphql-spec/issues/91](https://github.com/graphql/graphql-spec/issues/91)

# ACF options (nan en fait ça amrche pas, je le garde comme exemple)
Acf option quand il est importé dans WP gère mal les relations d'objets. Là où le plugin de WP fait bien la liaison via le post type, acf option remonte juste un objet article WP par défaut.
On va donc spécifier les types des relations dans acf, exemple pour une liste de logos qui sont censé être une remontée client: 
```js
    actions.addSchemaTypes(`
      type AcfOption implements Node @infer{
        trust: FooterTrust
      }
      type FooterTrust{
        titre: String,
        logos: [WordPressClient]
      }
    `);
```
# Créer un field en allant chercher une relation
```js
      WordPressCategorieChantier: {
        async pImg(obj, args, context) {
          let node = context.store
            .getCollection("AcfCategoryProjet")
            .findNode({ id: obj.id });
          if (!node.image) return null;

          return {
            mobile: node.image.sizes.mobile,
            full: "full",
            lazyPlaceholder: function() {
              return Jimp.read(encodeURI(node.image.sizes.mobile))
                .then(image => {
                  image = image.resize(20, Jimp.AUTO);
                  image = image.blur(1);
                  image = image.getBase64Async(Jimp.MIME_JPEG);
                  return image;
                })
                .catch(err => {
                  console.log(err);
                });
            }
          };
        }
      }
```