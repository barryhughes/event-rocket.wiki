It is possible to embed any of The Events Calendar/Events Calendar PRO's widgets within a page or post:

* List widget `[event_rocket_list]` (if you are only using core)
* Countdown widget `[event_rocket_countdown]` (PRO users only)
* Featured venue widget `[event_rocket_venue]` (PRO users only)
* Calendar widget `[event_rocket_calendar]` (PRO users only)
* Advanced list widget `[event_rocket_list]` (PRO users only, supersedes core version of the widget)

The idea isn't new and there are pre-existing plugins out there which also serve to wrap up widgets within shortcodes. These are specific to The Events Calendar/Events Calendar PRO, however, and so are arguably more finely tuned for the purpose.

For example, specifying the ID of the venue or event you are interested in when working with `[event_rocket_countdown]` or `[event_rocket_venue]` is as easy as supplying a value within an `id` attribute:

```
[event_rocket_venue id="560"]
```

More crucially, for PRO users, when working with the `[event_rocket_list]` and `[event_rocket_calendar]` shortcodes it may be desirable to narrow the results down to a specific category or tag (or a combination of categories and tags). Event Rocket handles this nicely via `category` and `tag` attributes (and, in a similar fashion to the [[Embed Events]] shortcode, you can mix and match those attributes with their plural equivalents - and use IDs and slugs interchangeably):

```
[event_rocket_calendar categories="holiday, music, 5611" tag="featured"]
```

One notable departure from the [[Embed Events]] shortcode is that you cannot specify negatives (ie categories to _exclude)_ - simply because the underlying widget itself does not support this.

