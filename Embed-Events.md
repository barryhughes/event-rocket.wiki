Sometimes it is handy to embed one or more events in arbitrary posts and pages.

Event Rocket makes this easier by providing the `[event_embed]` shortcode - it's not _just_ a shortcode, though: the same system can also be accessed programmatically from within a theme functions file or some other piece of code like a plugin.

Regardless of whether it is used as a shortcode or a "template tag", it accepts the following parameters:

* event (or events)
* venue (or venues)
* organizer (or organizers)
* category (or categories)
* tag (or tags)
* logic
* from
* to
* limit
* template
* nothing_found_test
* nothing_found_template
* cache

It's a flexible and adapatable system that can even be used to effectively build up new "event views" with minimal effort.

### Specifying events, categories and tags

The event, category and tag parameters accept both post (or term) IDs and slugs. So for example this will work:

`[event_embed event="10"]`

And so will this:

`[event_embed event="my-test-event"]`

You can also combine multiple different IDs or slugs - all of these examples are valid:

* `[event_embed event="5,10,15"]`
* `[event_embed event="test-event-1,test-event-2"]`
* `[event_embed event="6,9,test-event,10"]`

Of course if you are specifying multiple events it may make more sense to use an `events` parameter, rather than `event` - that's completely possible:

`[event_embed events="7,8,9,some-event-or-other,20"]`

And the same thing is essentially true of categories and tags - please see these examples:

* `[event_embed tag="5, 9, my-tag"]`
* `[event_embed categories="78,90,category-slug,51"]`

Last but not least, it is possible to identify events, categories or tags for _exclusion_ - simply by using the `-` symbol:

`[event_embed category="20" event="-10"]`

This would include events from whichever category has an ID of 20 but _exclude_ event 10, if it otherwise happened to be a part of the result set. This also works with slugs:

`[event_embed tags="fresh,music" events="-one-off-event,-weekly-staff-meeting"]`

It is also possible to whittle the result set down to only include events at a specific venue (or arranged by a specific organizer):

`[event_embed venue="the-plaza" organizer="2505"]`

Like the above parameters, slugs and IDs can be used interchangeably. Also like the above, it is possible to apply a negative operator in order to exclude results where there is a link with a particular organizer or venue:

`[event_embed organizers="-billy-the-fish,-6011"]`

In that example we ignore any events organized by Billy the Fish or whomever has been assigned post ID 6011.

### How are events displayed?

The plugin provides a very basic template which is used by default. However, it is also possible to specify a template with the template parameter:

`[event_embed category="hot-events" template="single-event"]`

This would attempt to use a template named _single-event.php_ and would use any such template that lives in the child theme - if there is a child theme - or else the parent/regular theme or else it will look and see if The Events Calendar itself contains such a template.

Sometimes you may want to do something more exotic. An absolute filepath can be passed to accommodate this:

`[event_embed tag="fresh" template="/var/www/custom-stuff/some-template.php"]`

It is also possible to define inline templates in this style:

```
[event_embed tag="featured" category="-private"]
    {title} on {start_date}
[/event_embed]
```

This approach is less flexible than using an actual PHP template but may also be much more convenient. For full details of available template tags/placeholders, [please see here](https://github.com/barryhughes/event-rocket/wiki/Embedded-Events:-Inline-Templates).

### What if there are no events?

If `[event_embed]` queries for events and none are returned then, by default, it will display nothing. It might be nice to add some text, though, and this can be done via the `nothing_found_text` parameter:

```
[event_embed tag="special" nothing_found_text="Sorry, there are no upcoming special events"]
```

If you need to take things a step further you can specify an actual template:

```
[event_embed tag="special" nothing_found_template="event-embed-404"]
```

In the above case, it will hunt for a file called _event-embed-404.php_ within your theme's _tribe-events_ subdirectory. If you prefer, you can pass in an absolute filepath to some location outside of your theme.

### Using `[event_embed]` programmatically

All in all, this is a fairly flexible and easy to use means of querying for events. You won't necessarily want to restrict yourself to accessing it via shortcodes - and you don't have to.

Though you could of course use WordPresa's [do_shortcode()](http://codex.wordpress.org/Function_Reference/do_shortcode) function in order to use it programmatically, you can in fact circumvent the Shortcode API altogether and use a much cleaner approach.

The following examples show how it's done:

``` php
// Retrieve the HTML but don't display
$html = event_embed()->get( array( 
    'from' => '2014-01-01', 
    'to'   => '2014-12-31' 
) );

// You can now process the $html in some way
// (or just save it for later...)
$html = strtoupper( $html );

// Then print it out
echo $html;

// ... or, if all you want is to print the results 
// straight away you can do this (using PHP 5.4 
// syntax in this example)
event_embed()->render( [
    'from' => '2014-01-01', 
    'to'   => '2014-12-31' 
] );

// Last but not least, perhaps you want to get
// your hands on the event posts themselves (again,
// 5.4 syntax in use here - but you could of course
// use old-school array notation)
$event_posts = event_embed()->obtain( [
    'categories' => 'youth + all-ages, -unsupervised'
] );

// Now you can iterate through the results and do
// whatever you like with them
foreach ( $event_posts as $single_event ) {
    /* ... funky stuff goes here ... */
}
```

Which approach you use, if you want to take a programmatic approach, is completely up to you and the circumstances you find yourself in :-)