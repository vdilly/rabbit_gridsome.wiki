# Desactiver le comportement de WP
## Retirer toutes les sizes d'images
Dans réglages/médias, passer toutes les values à 0

![](https://1.bp.blogspot.com/-4nlQdxQCTqU/XJ24ZzKh6bI/AAAAAAAAPm0/HGr3ZDswXuwaGu7evvkIDdF3fkpvcdxJQCLcBGAs/s0-e365/media-settings.png)

dans functions.php :
```php
  function remove_all_image_sizes() {
    foreach ( get_intermediate_image_sizes() as $size ) {
      remove_image_size( $size );
    }
  }
  add_action('init', 'remove_all_image_sizes');
```

# Installer la gestion via cloudinary
[Full tutoriel](https://support.cloudinary.com/hc/en-us/articles/360013354191-Associating-Your-WordPress-Media-Library-with-Cloudinary-via-the-Plugin)
* Installer le plugin Cloudinary
* Configurer la clé d'api dans les settings
* Si des images existent déjà, les uploads sur cloudinary via la media library (tout sélection / upload to cloudinary)
* Vérifier dans la library que les images ont bien l'url de cloudinary

# Mixins de resize
On test que l'image vient bien d'un cloudinary, car l'upload n'est pas automatique.
