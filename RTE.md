# Get gutenberg blocks instead of html string
/!\ pour l'instant ça marche pas , la structure est pas ouf pour du vue.
https://wpscholar.com/blog/add-gutenberg-blocks-to-wp-rest-api/

## Images
Pour l'instant les aliases ne fonctionnent pas dans le RTE avec cloudinary. La taille à la mano fonctionne bien en revanche, pas de traitement particulier donc.

## Liens
On utilise une fonction qui parse les liens WP et les transforme en liens vers le bon nom de domaine. On se base sur les valeurs de GRIDSOME_WP_URL et GRIDSOME_SITE_URL dans .env.

## Override un block 
Exemple pour le slider 
```php 
  function gallery_render( $attr, $content ) {
    $image_ids = $attr["ids"];
    $output = '';
    $nav = '';
    foreach($image_ids as $index => $attachment_id) {
      $index ++;
      $img_src = esc_url(  wp_get_attachment_image_url( $attachment_id, "mobile" ) );
      $output .= '<li class="slider__item"><div class="teaser-slide" style="background-image: url('.$img_src.');"></div></li>';
      $nav .= '<li class="slider__dot-item"><button title="Aller à la slide '.$index.'" data-to-slide="'.$index.'" class="slider__dot-btn"></button></li>';
    }
    $output = '<div class="wp-block-gallery" data-slide="1"><div class="slider__wrapper">
        <div class="slider__shadow"">
          <div class="slider__overflow">
            <ul class="slider translateX unstyled">
              '.$output.'
            </ul>
          </div>
        </div>
        <div class="slider__navigation">
          <ul class="slider__dot unstyled">
            '.$nav.'
          </ul>
        </div>
      </div></div>';
      wp_enqueue_script('wp-gallery', get_template_directory_uri().'/js/vendor/wp-gallery.js', [], '1.0', true); 
    return $output;
  }
  function register_gallery() {
    register_block_type( 'core/gallery', array(
      'render_callback' => 'gallery_render',
    ) );
  }
  add_action( 'init', 'register_gallery' );
```