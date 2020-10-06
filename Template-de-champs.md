# Templates de champs
## Wordpress
* Créer un groupe de champ ACF, nommé "Template: ..." 
* Ne pas créer de groupe global, Gridsome en créera un automatiquement, mettre juste la liste des champs à la racine
* Pour l'utiliser : créer un champ Clone, choisir "tous les champs du template", pas de remplacement de value.

## Gridsome server
* Créer un fichier schema-template.js en remplaçant template par le nom du template
Exemple de schéma pour un template SBS :
On crée 2 variables à la racine des WordpressPage qui utilisent ce template SBS.
```js
  actions.addSchemaTypes(`
      type WordPressPage implements Node @infer{
        aboutContenu: SBS
        crossreading: SBS
      }
      type SBS{
        image: WordPressAttachment
        titre: String
        texte: String
        liens: Liens
      }
      type Liens {
        title: String
        url: String
        target: String
      }
    `);

  actions.addSchemaResolvers({
    WordPressPage: {
      async aboutContenu(obj) {
        return obj.acf.contenu;
      },
      async crossreading(obj) {
        return obj.acf.crossreading;
      },
    },
  });
```

A noter :
* Crossreading est utilisé sur plusieurs pages, donc le nom est générique
* le contenu de la page apropos est unique à cette page, les autre page n'ont pas leur contenu en SBS, donc la variable est spé AboutContenu

## GraphQL
Coté graphql on peut maintenant utiliser les framgent, et on évite les champs nuls.