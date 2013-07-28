### the_subtitle()

Used to output the subtitle within a post loop in a template.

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
_(Boolean) (optional)_ Display the subtitle (`TRUE`) or return it for use in PHP (`FALSE`).  
Default: `TRUE`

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
_(Boolean) (optional)_ Display the subtitle (`TRUE`) or return it for use in PHP (`FALSE`).  
Default: `TRUE`