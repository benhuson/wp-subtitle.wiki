You can use the WordPress [add_post_type_support()](http://codex.wordpress.org/Function_Reference/add_post_type_support) method to add subtitle support for a custom post type.

The following shows an example of how to add support for an 'event' post type:

```php
<?php
function add_wps_subtitle_event_support() {
	add_post_type_support( 'event', 'wps_subtitle' );
}
add_action( 'init', 'add_wps_subtitle_event_support' );
?>
```