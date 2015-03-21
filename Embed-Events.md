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
* nothing_found_text
* nothing_found_template
* cache

It's a flexible and adapatable system that can even be used to effectively build up new "event views" with minimal effort.

### Date and time parameters

If you are interested in a specific date range you can optionally use the `from` and `to` parameters. In general it's recommended to use formatting like this:

* `2015-12-31` dates by themselves
* `2016-02-28 12:00:00` full dates and times when needed

However, it is in fact a lot more flexible than that and can accept a wide range of different formats and even relative terms like these:

* `now`
* `tomorrow`
* `yesterday`

That's simply because, behind the scenes, PHP's marvellous [strtotime()](http://php.net/manual/en/function.strtotime.php) function is being used - so, if in doubt about what you can do here, please do consult the PHP manual for [strtotime()](http://php.net/manual/en/function.strtotime.php) first of all!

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

### More complicated category queries

This is all well and good, but what if you want to retrieve events that are categorized with both "family-friendly" *and* "dolphin-related"?

`[event_embed categories="family-friendly, dolphin-related"]`

The above will retrieve upcoming events that are categorized as either "family-friendly", or "dolphin-related", or both. If you want to tighten this up and only retrieve events categorized with **both** those terms you can use the `+` operator:

`[event_embed categories="family-friendly + dolphin-related"]`

You can extend this with additional "or" clauses, for instance:

`[event_embed categories="family-friendly + dolphin-related, dance-music"]`

This will look for any events that:

* Have "family-friendly" **and** "dolphin-related" applied to them
* _Or,_ those events that live in the "dance-music" category

You can as before mix and match slugs and IDs - and you can have multiple, separate joins:

`[event_embed categories="action + horror, horror + female-lead, -1"]`

In the above example we're looking out for events categorized in:

* "action" **and** "horror"
* _Or,_ "horror" **and** "female-lead"
* _Or,_ those events not in category 1

Last but not least - and possibly most useful if you use a negative operator - you can set the overall logic to "AND". This means the query will try to apply all the category (and tag) terms, positive or negative, that you apply:

`[event_embed category="western" slug="weepy" logic="and"]`

Above, we are telling the system to query for events categorized in "western" that also are tagged with "weepy" (not either/or).

**Caution!** When you start combining positive terms, negative terms, "and" `+` operators and overall "and logic" a complex stew begins to form ... use at your own risk (or, at least, think hard about whether or not it is really necessary - and if the results are not as you expect, again, please think hard before posting for help in case it's actually doing what you've asked it to do).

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

### Caching

If you have a situation where you are using `[event_embed]` multiple times in a single page, or with a complex set of category and tag parameters, or you are simply seeking to reduce the overall footprint, you can do so with caching.

This is convenient where you have a page with dynamic elements that can't easily be cached at a higher level, yet where you can make savings along the way (such as by caching the output of each `[event_embed]` shortcode).

`[event_embed cache="auto"]`

In the above example (it would also work to use `cache="on"`) the output of the shortcode will be cached for the default period - 2hrs. When that period expires, it will query afresh.

If you want to specify some other time limit you can do so:

`[event_embed cache="3600"]`

If you provide a number, it is interpreted as the number of seconds for which the output should be cached.

It may seem obvious to many, but do bear in mind that until the cache is invalidated (ie, until the hour/two hour/whatever the caching period is expires) the output of the shortcode will stay the same. So, if you are using caching and you then add events that you expect will show up in the shortcode output but don't see them ... that is probably why ;-)
 
### Using `[event_embed]` programmatically

All in all, this is a fairly flexible and easy to use means of querying for events. You won't necessarily want to restrict yourself to accessing it via shortcodes - and you don't have to.

Though you could of course use WordPress's [do_shortcode()](http://codex.wordpress.org/Function_Reference/do_shortcode) function in order to use it programmatically, you can in fact circumvent the Shortcode API altogether and use a much cleaner approach.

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