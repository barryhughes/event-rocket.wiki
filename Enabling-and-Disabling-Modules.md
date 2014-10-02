*Important! This is no longer available as of 2.0*

Previously it was possible to disable unwanted modules with a short snippet like this:

```php
add_action( 'eventrocket_modules_preload', function() { 
    EventRocketModules::disable( '404_laser' ); 
} );
```

That is no longer possible. The 2.0 release saw a reduction in the number of capabilities (some were effectively rolled into The Events Calendar itself) and to keep things simple module management was also removed.