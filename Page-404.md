La 404 est une page comme les autres (voir [Single page creation](https://github.com/vdilly/rabbit_gridsome/wiki/Single-page-creation))

On retire simplement YOAST de cette page dans f_supports.php :
```php
  // Remove Yoast sur la page 404
  function remove_post_meta_boxes() {
    if( isset( $_GET['post'] ) && get_page_template_slug($_GET['post']) == '404.php' ) {
      remove_meta_box( 'wpseo_meta', 'page', 'normal' );
    }
  }
  add_action( 'add_meta_boxes', 'remove_post_meta_boxes');
```