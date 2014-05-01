Most of the modules comprising Event Rocket are automatically enabled. However, that may not be desirable in every case - the more experimental modules in particular may need to be deactivated in some situations and this is possible by making use of the module manager.

```php
add_action( 'eventrocket_modules_preload', function() { 
    EventRocketModules::disable( '404_laser' ); 
} );
```

Conversely it may be desirable to forcibly enable some modules that are not enabled by default (or not _normally_ enabled by default):

```php
add_action( 'eventrocket_modules_preload', function() { 
    EventRocketModules::enable( 'jettison' ); 
} );
```