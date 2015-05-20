## Filters

### wps_meta_box_title

Change the title of the Subtitle meta box when editing a post.

#### Parameters

**$title**  
_(string)_ The title of the meta box.  
Default: "Subtitle"

**$post_type**  
_(string) (optional)_ The post type being filtered.

#### Example

[View example](https://github.com/benhuson/wp-subtitle/wiki/Change-the-title-of-the-subtitle-meta-box)

### wps_subtitle

Filter the post subtitle.

#### Parameters

**$subtitle**  
_(string)_ The subtitle.  
Default: The subtitle text.

**$post**  
_(object) (optional)_ The post object being filtered.

### wps_subtitle_field_description

Add descriptive text below the subtitle field when editing a post.

#### Parameters

**$description**  
_(string)_ The description.  
Default: "".

**$post**  
_(object) (optional)_ The post object being filtered.

#### Example

[View example](https://github.com/benhuson/wp-subtitle/wiki/Add-a-description-below-the-subtitle-field)

### wps_subtitle_use_meta_box

If using WordPress 3.5+ and WP Subtitle 2.2+, then the subtitle field in the admin is positioned below the main title field. If you would prefer to revert back to editing the subtitle field in a meta box you can use this filter to return false. This can be done for specific post types.

#### Parameters

**$use_meta_box**  
_(boolean)_ Use the meta box?  
Default: _false_

**$post_type**  
_(string) (optional)_ The post type being filtered.

#### Example

[View example](https://github.com/benhuson/wp-subtitle/wiki/Use-a-meta-box-for-editing-the-subtitle-rather-than-newer-admin-field-below-main-post-title)

### wps_subtitle_field_placeholder

This allows you to add/change the placeholder text in the subtitle field.

#### Parameters

**$placeholder**  
_(string)_ Placeholder text.
Default: "Enter subtitle here"