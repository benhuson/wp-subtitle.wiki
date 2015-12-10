## Filters

### [wps_meta_box_title](https://github.com/benhuson/wp-subtitle/wiki/wps_meta_box_title)

Change the title of the Subtitle meta box when editing a post.

### [wps_subtitle](https://github.com/benhuson/wp-subtitle/wiki/wps_subtitle)

Filter the post subtitle.

### [wps_subtitle_field_description](https://github.com/benhuson/wp-subtitle/wiki/wps_subtitle_field_description)

Add descriptive text below the subtitle field when editing a post.

### [wps_subtitle_use_meta_box](https://github.com/benhuson/wp-subtitle/wiki/wps_subtitle_use_meta_box)

If using WordPress 3.5+ and WP Subtitle 2.2+, then the subtitle field in the admin is positioned below the main title field. If you would prefer to revert back to editing the subtitle field in a meta box you can use this filter to return false. This can be done for specific post types.

### wps_subtitle_field_placeholder

This allows you to add/change the placeholder text in the subtitle field.

#### Parameters

**$placeholder**  
_(string)_ Placeholder text.
Default: "Enter subtitle here"