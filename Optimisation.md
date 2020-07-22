# Critical CSS
[Plugin officiel](https://github.com/gridsome/gridsome/tree/master/packages/plugin-critical)

# Lazy Images
Lazy images gérées via un script `/plugins/lazyImg/lazyImg`.

Gère les img et bg-img

On passe en src un placeholder tout petit, qu'on étire à la taille de l'image finale (à mettre à la main dans le cas des images, pour les BG c'est définit en CSS) avec un filtre blur.
On utilise un IntersectionObserver pour load les 2 images.

EG img : 
```html
      <img
        lazy="img"
        lazy-src="https://images.pexels.com/photos/1953451/pexels-photo-1953451.jpeg?auto=compress&cs=tinysrgb&dpr=3&h=750&w=1260"
        src="https://images.pexels.com/photos/1953451/pexels-photo-1953451.jpeg?auto=compress&cs=tinysrgb&dpr=3&h=32&w=63"
        height="1260"
        width="750"
        alt
      />
```

EG BG: 
```html
    <div
      class="teaser-blog__bg"
      lazy="bg"
      :lazy-src="size(thumbnail, 'mobile')"
      :style="`background-image: url(${size(thumbnail, 'lazy')});`"
    ></div>
```

# FOAM Tree : optimise assets
source: https://www.codegram.com/blog/improving-a-gridsome-website-performance/
On utilise un plugin pour analyser les dépendances de webpack, et voir ce qui prends le plus de place.
Dans gridsome.config.js :

```js
const BundleAnalyzerPlugin = require("webpack-bundle-analyzer")
  .BundleAnalyzerPlugin;

module.exports = {
  // ...
  chainWebpack: config => {
    config
      .plugin('BundleAnalyzerPlugin')
      .use(BundleAnalyzerPlugin, [{ analyzerMode: 'static' }])
  }
}
```
ça va output un fichier html dans /dist qui propose une vue du Foam tree.