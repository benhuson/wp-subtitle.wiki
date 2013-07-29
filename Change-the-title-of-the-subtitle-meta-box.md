With the `wps_meta_box_title` filter you can change the title of the subtitle meta box that is displayed in the admin.

##### Example:

```php
<?php
function my_wps_meta_box_title( $title ) {
	return __( 'My Subtitle Box Heading' );
}
add_filter( 'wps_meta_box_title', 'my_wps_meta_box_title' );
?>
```