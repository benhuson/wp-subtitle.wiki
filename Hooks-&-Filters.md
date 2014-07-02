## Filters

### wps_meta_box_title

Change the title of the Subtitle meta box when editing a post.

#### Parameters

**$title**  
_(string)_ The title of the meta box.  
Default: "Subtitle"

**$post_type**  
_(string) (optional)_ Post type.  
Default: The post type being filtered.

#### Example

[View example](https://github.com/benhuson/wp-subtitle/wiki/Change-the-title-of-the-subtitle-meta-box)

### wps_subtitle

Filter the post subtitle.

_Parameters:_
* **$subtitle** _string_ The subtitle.
* **$post** _object_ Post object.

### wps_subtitle_field_description

Add descriptive text below the subtitle field when editing a post.

_Parameters:_
* **$description** _string_ The description.
* **$post** _object_ Post object.

[View example](https://github.com/benhuson/wp-subtitle/wiki/Add-a-description-below-the-subtitle-field)

### wps_subtitle_use_meta_box

If using WordPress 3.5+ and WP Subtitle 2.2+, then the subtitle field in the admin is positioned below the main title field. If you would prefer to revert back to editing the subtitle field in a meta box you can use this filter to return false. This can be done for specific post types.

_Parameters:_
* **$bool** _bool_ Use the meta box?
* **$post** _string_ Post type.

[View example](https://github.com/benhuson/wp-subtitle/wiki/Use-a-meta-box-for-editing-the-subtitle-rather-than-newer-admin-field-below-main-post-title)