On installe Simple custom post type order qui permet de mettre à jour l'attribut "menu_order" des custom post type.

Et on expose cette variable dans l'api JSON pour chaque custom post type voulu.
Ce code est déjà présent dans Rabbit, il suffit de dupliquer la fonction register_rest_field pour chaque CPT. 
```php
/**
   * Sort Custom post type by menu-order
  */
  /**
   * Expose menu_order to rest api
   */
  add_action( 'rest_api_init', 'add_custom_fields' );
  function add_custom_fields() {
    register_rest_field('projets', 'menu_order', 
      array(
        'get_callback'    => 'get_custom_fields', // custom function name 
        'update_callback' => null,
        'schema'          => null,
        )
    );
  }
  function get_custom_fields( $object, $field_name, $request ) {
    if($object['menu_order']){
      return $object['menu_order'];
    }else{
      return ;
    }
  }
```