With the `wps_meta_box_title` filter you can change the title of the subtitle meta box that is displayed in the admin.

##### Examples

Simple filter usage:

```php
<?php
function my_wps_meta_box_title( $title ) {
	return __( 'My Subtitle Box Heading' );
}
add_filter( 'wps_meta_box_title', 'my_wps_meta_box_title' );
?>
```

Advanced filter usage to show a different title for a post type called 'property':

```php
<?php
function my_wps_meta_box_title( $title, $post_type ) {
	if ( 'property' == $post_type ) {
		$title = __( 'Property Location' );
	}
	return $title;
}
add_filter( 'wps_meta_box_title', 'my_wps_meta_box_title', 10, 2 );
?>
```