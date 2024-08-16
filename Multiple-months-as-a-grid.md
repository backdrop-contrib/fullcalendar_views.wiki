If you want to give people a larger overview over your (upcoming) events, there's the Fullcalendar Multi-Month Grid view mode.

To use that, you'll need a custom module to override some of the options. But it's not much code.

Looking at foobar.module:

```php
<?php
/**
 * Implements HOOK_views_pre_render().
 */
function foobar_views_pre_render(&$view) {
  // Our view's machine name is "my_calendar", adapt to yours.
  if ($view->name == 'my_calendar') {
    // @see https://fullcalendar.io/docs/multimonth-grid
    $options = array(
      // Also override the toolbar above.
      'headerToolbar' => array(
        'left' => 'multiMonthFourMonth,dayGridMonth',
        'center' => 'title',
        'right' => 'prev,next',
      ),
      'initialView' => 'multiMonthFourMonth',
      'views' => array(
        'multiMonthFourMonth' => array(
          'type' => 'multiMonth',
          'duration' => array('months' => 4),
          'buttonText' => t('4 months'),
        ),
      ),
    );
    // Attach our setting to override defaults, using the fullcalendar_views
    // module API.
    backdrop_add_js(array('fullcalendar_views_custom' => $options), 'setting');
  }
}
```
We customized the year view, as the full year (January to December) isn't what we need.

Above code results in this calendar display:

