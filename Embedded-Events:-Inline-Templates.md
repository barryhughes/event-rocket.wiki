When working with [the `[event_embed]` shortcode](https://github.com/barryhughes/event-rocket/wiki/Embed-Events) it is possible to define inline templates, such as this:

```
[event_embed category="latest,public"]
    {title} {excerpt} {start_date}
[/event_embed]
```

In the above example, the shortcode output will consist of the event title, excerpt and start date and this will be repeated for each event matching the criteria provided in the parameters (all events categorized under both "latest" and "public", in this case).

What's particularly neat about inline templates is they let you embed dynamic event data into paragraphs within other posts and pages:

```
Remember! Doors open at [event_embed event="some-fancy-conference"] {start_time} on {start_date} [/event_embed] so don't be late!
```

That could live in a static page but, should the event subsequently be updated and re-scheduled, there will be no need to go back and manually update it as the correct start time/date will be pulled in dynamically (but beware caching!).

This is a very simply system and the template tags are all parameterless - in other words, they are simple placeholders.

* `{url}` displays the single event URL
* `{link}` is an alias of `{url}`
* `{title}` displays the event title
* `{name}` is an alias of `{title}`
* `{content}` displays the content (the event description)
* `{description}` is an alias of `{content}`
* `{excerpt}` is used to pull in the excerpt, following normal WordPress rules
* `{thumbnail}` pulls in the post thumbnail/featured image, if there is one
* `{start_date}` retrieves the event start date (formatted as per WordPress settings)
* `{start_time}` as above, but displays the start time
* `{end_date}` the event end date
* `{end_time}` the event end time

If you are a developer seeking a more comprehensive system then you will be happy to know it is easy to customize and extend! Read on...

### Advanced customizations

Each placeholder has a handler function - often an existing WordPress function - and this is defined in an array, essentially as follows:

``` php
$placeholders = array(
	'{title}' => 'get_the_title',
	'{name}' => 'get_the_title',
	/* ... and more ... */
);
```

You can modify this array and either change the handler functions or add new placeholders by using the `eventrocket_embedded_event_placeholders` filter hook. You don't even need to stick to the convention of using curly braces, you might define a completely new placeholder like `<!random_number!>` (probably you would not, but this is really just to illustrate the process):

``` php
add_filter( 'eventrocket_embedded_event_placeholders', 'my_new_inline_template_tag' );

function my_new_inline_template_tag( $placeholders ) {
    $placeholders['<!random_number!>'] = 'my_inline_template_tag_handler';
    return $placeholders;
}

function my_inline_template_tag_handler() {
    return rand( 0, 1000000 );
}
```

It's also worth noting that you can use shortcodes within your inline template (and the `$post` global will be set appropriately so they will "know" which event is being displayed).

Finally, you can add wrappers or anything else with the `eventrocket_embedded_event_output` filter hook. This lets you take the parsed output for each event and modify it to your heart's content.

### Shortcodes

In the case of `[event_embed]` you can indeed use shortcodes within the shortcode. Assuming you have a plugin which adds the `[ninjahtml]` shortcode, for example, you could do this:

```
[event_embed]
    {title} is taking place at {start_time} on {start_date} ...
    check this out [ninjahtml]
[/event_embed]
```

