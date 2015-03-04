RSVP facilities allow users to indicate if they will (or will not) attend an event. The relevant settings can be found within the event editor:

![RSVP settings within the event editor (The Events Calendar)](http://files.codingkills.me/tribal/event-editor-rsvp-settings.png)

It is recommended that you make use of the Restrict to Logged In Users setting! Otherwise, you may receive spurious 'spam' submissions.

That said, you are not forced to restrict things in this way and you are more than welcome to let anonymous users RSVP if you wish to do so:

* Unlike authenticated users, however, they can only reply to confirm attendance, not to indicate their non-attendance
* There is no CAPTCHA form to help protect against spam submissions - but the necessary hooks are in place to implement this or some other similar device if needed

Things are kept as simple as possible for potential attendees:

![Frontend RSVP form](http://files.codingkills.me/tribal/rsvp-form-for-frontend-users.png)

In the case of authenticated users they can also change their mind and, for instance, indicate that they will attend something after initially marking that they would not be attending (and vice versa). If this flexibility is undesirable a simple customization can remove it.

## Customization

The template used to render the RSVP form follows the convention laid down by The Events Calendar in terms of being overrideable. 

In this case the original can be found in:

`plugins/event-rocket/templates/rsvp-form.php`

You may override it by creating an alternative within your theme directory:

`themes/YOUR_THEME/tribe-events/rsvp-form.php`

Changes you might implement may include:

* Removing the ability for users to change their mind about their attendance
* Adding additional fields to gather more information
* Implementing a CAPTCHA field to protect the form if you are opening it up to anonymous users

## API

Interacting with the RSVP system at code level is fairly easy. The best way to get to grips with it is, of course, grokking the code ... but here are a couple of examples of basic interaction:

``` php
// Get access to attendee data for a specific event
$current_event = get_the_ID();
$attendance    = eventrocket_rsvp()->attendance( $current_event );

// Check if the current user is attending
$this_user    = get_current_user_id();
$is_attending = $attendance->is_user_attending( $this_user );

// Do something with this information!
if ( $is_attending ) send_congratulatory_email();
```

You can even add users to the attendee list, if you need to build a mechanism that doesn't use the RSVP form:

``` php
// Collect your data, in this case from a user submitted form
$some_event = $_POST['event_id_to_use'];
$some_user  = $_POST['user_id_to_use'];

// In reality of course you would sanitize and validate before using those values
// ... in any case, first we obtain the attendance object for the event in question
$attendance = eventrocket_rsvp()->attendance( $some_event );

// Then we simply add the provided user ID to the list
$attendance->set_to_attend( $some_user );
```

How many have RSVP'd to a particular event?

``` php
$attendance = eventrocket_rsvp()->attendance( get_the_ID() );
print $attendance->count_total_responses();
```