### [the_subtitle()](https://github.com/benhuson/wp-subtitle/wiki/the_subtitle)

Used to output the subtitle within a post loop in a template. Outputs an empty string if no subtitle set.

#### Usage

`<?php the_subtitle( $before, $after, $echo ); ?>`

#### Parameters

**$before**  
_(string) (optional)_ Text to place before the subtitle.  
Default: _None_

**$after**  
_(string) (optional)_ Text to place after the subtitle.  
Default: _None_

**$echo**  
_(boolean) (optional)_ Display the subtitle (`TRUE`) or return it for use in PHP (`FALSE`).  
Default: `TRUE`

#### Example

`<?php the_subtitle( '<h2>', '</h2>' ); ?>`

Displays the subtitle in an H2 tag.

### get_the_subtitle()

Used to get the subtitle value for a specific post.

#### Usage

`<?php get_the_subtitle( $post, $before, $after, $echo ); ?>`

#### Parameters

**$post**  
_(int|object) (optional)_ Post ID or object.  
Default: _None_ Uses the current post.

**$before**  
_(string) (optional)_ Text to place before the subtitle.  
Default: _None_

**$after**  
_(string) (optional)_ Text to place after the subtitle.  
Default: _None_

**$echo**  
_(boolean) (optional)_ Display the subtitle (`TRUE`) or return it for use in PHP (`FALSE`).  
Default: `TRUE`

#### Example

`<?php $subtitle = get_the_subtitle( null, '', '', false ); ?>`

Set the $subtitle variable to the subtitle of the current post.

`<?php $subtitle = get_the_subtitle( 10, '<h3>', '</h3>', false ); ?>`

Set the $subtitle variable to the subtitle of post with ID 10 in an H3 tag.