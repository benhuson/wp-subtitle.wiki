If using WordPress 3.5+ and WP Subtitle 2.2+, then the subtitle field in the admin is positioned below the main title field. If you would prefer to revert back to editing the subtitle field in a meta box you can use this filter to return false. This can be done for specific post types.

### Parameters

**$use_meta_box**  
_(boolean)_ Use the meta box?  
Default: _false_

**$post_type**  
_(string) (optional)_ The post type being filtered.

### Example

[View example](https://github.com/benhuson/wp-subtitle/wiki/Use-a-meta-box-for-editing-the-subtitle-rather-than-newer-admin-field-below-main-post-title)