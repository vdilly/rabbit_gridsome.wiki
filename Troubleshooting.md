## Webpack build en mode dev 
Dans gridsome.config :
```js
module.exports = {
  ...
  configureWebpack: {
    mode: "development"
  },
```

## Failed to execute 'appendChild' on 'Node'
Intervient au reload d'une page, souvent du à un problème avec le DOM.
Related issue : https://github.com/gridsome/gridsome/issues/249
Vérifier : 
* pas de <p v-html , mettre une div 
* pas de body tag