Used to output the subtitle within a post loop in a template. Outputs an empty string if no subtitle set.

### Usage

`<?php the_subtitle( $before, $after, $echo ); ?>`

### Parameters

**$before**  
_(string) (optional)_ Text to place before the subtitle.  
Default: _None_

**$after**  
_(string) (optional)_ Text to place after the subtitle.  
Default: _None_

**$echo**  
_(boolean) (optional)_ Display the subtitle (`TRUE`) or return it for use in PHP (`FALSE`).  
Default: `TRUE`

### Example

`<?php the_subtitle( '<h2>', '</h2>' ); ?>`

Displays the subtitle in an H2 tag.