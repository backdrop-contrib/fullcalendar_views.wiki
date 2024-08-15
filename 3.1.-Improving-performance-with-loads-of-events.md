When you have lots of events, the first page load can get a little slow. By default all events are added as a JS setting. This works well with a moderate amount of events, or if the view is filtered to a date range, anyway.
But if you have loads of events, it can be beneficial to only load the ones, the current calendar page needs.

This is when the "Fullcalendar Feed" display comes handy.

First start with a view of type "Fullcalendar NG", filter by your event node type, add your date field, but do not configure the calendar display to use any fields (leave all empty).
Then you add a display of "Fullcalendar feed", give it a path like "my-calendar-feed.json", format should be Fullcalendar JSON. For this display override the Fullcalendar setting to actually *use* the date and title field. Make sure, it's an override and doesn't also set the page display to feed.

Now also *override* the Filter - add an exposed filter for the *start date* - Type is "select", "Filter granularity" is minute, expose as single filter. Now the important part: in the views dialog expand the "More" fieldset and set the "Filter identifier" to "date".

Now also add a filter for the end date (value2). Again, "Date selection" as select, "Filter granularity" as "Minute", set as exposed, expand the "More section" and set the Filter identifier to "end".

You may ask, what we're doing here, an exposed filter for a JSON feed?
It's as simple as that: Fullcalendar adapts its GET request to the feed to add start and end (what the calendar currently displays) as params, and views exposed handles these GET params as exposed filter values, so only sends the requested dates as JSON feed.

So far, the two display aren't connected, yet. Let's do so: grab the feed path (in our example /my-calendar-feed.json), switch over to the page display, open the "Fullcalendar NG" setting and insert the feed path to the "Additional event source URLs". Remember, the "Date field" of the page display should be "None (empty calendar). The actual data get fetched on-the-fly by the calendar.

That's it.