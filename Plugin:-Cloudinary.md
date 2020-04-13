## Description
Images via CDN. On utilise le free plan, /!\ le scale est vite cher. A utiliser sur de petits projets, sans vidéos de pref, pas de blog, vraiment du vitrine. 
Faudrait encore faire des test concrets pour voir la masse.
## Installation
* Installer le plugin wp
* Créer un compte vdilly.prod+monprojet@gmail.com sur cloudinary
* supprimer le dossier sample
* Entrer la clé privée dans la config du plugin wp
## Functions.php
Rabbit prévoit de retirer tous les alias d'image :
```
 function remove_all_image_sizes() {
    foreach ( get_intermediate_image_sizes() as $size ) {
      remove_image_size( $size );
    }
  }
  add_action('init', 'remove_all_image_sizes');
```