*Important! This note has been kept in place for users of 1.5.0 and 1.5.1, but this functionality has been removed from 2.0 as it now exists within The Events Calendar/Events Calendar PRO*

As of the 1.5.0 release Event Rocket will replace the default maps that show on single event (and venue) pages with its own.

The rationale for this is that, at least up until The Events Calendar 3.6, embedded maps rely on the venue's street address. Event Rocket though supports precise editing of the venue coordinates - but if default maps are used this is only evident within map view itself ... which isn't ideal. By swapping out The Events Calendar's own embedded maps with a newer approach, though, we can ensure the exact coordinates are used.

This may not always be desirable and they can be turned off with:

```
add_filter( 'eventrocket_replace_embedded_maps', '__return_false' );
```

Commonly people may need to tweak the dimensions of the map. This may be achieved with any of these three filters (the final one allowing themers to do more than merely change the dimensions, as it relates to the map container's inline style attribute):

* `eventrocket_embedded_map_height`
* `eventrocket_embedded_map_width`
* `eventrocket_embedded_map_style`

It's also possible to override the embedded map template completely - just name your custom template _embedded_map.php_ and place it in your theme's _tribe-events/eventrocket_ directory (you'll need to create this if it does not already exist). For example:

`wp-content/themes/twentytwentytwo/tribe-events/eventrocket/embedded_map.php`

If you do this please bear in mind that Event Rocket's embedded map system relies on embedded map containers having an ID in the following pattern:

`eventrocket_map_0`

(This new system theoretically supports multiple maps per page - hence the 0 is used to identify the first embedded map on the page and, conventionally, this will be the only embedded map if it is a single event or venue page.)

Last but by no means least, if collisions take place with another theme/plugin that also uses the Google Maps API, you can tell Event Rocket to stop loading the Google Maps API with:

`add_filter( 'eventrocket_gps_add_gmap_api', '__return_false' );`

If that is put in place, however, no guarantees can be provided that it will work as expected.