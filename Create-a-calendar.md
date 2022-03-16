First create a content type with a date field. Supported field types are core Date module fields, Repeating Dates, or Resource Timeslots.

Then create a new view (on /admin/structure/views/add), for example a page. Choose your content type with date field.

As Display format choose "Fullcalendar NG". Items to display - "unlimited", uncheck "Use a pager".

![create-a-page](https://user-images.githubusercontent.com/842066/158637613-46451cbc-f971-4a54-a182-1e2ebbe91b80.png)

Continue and configure.

Now add your date field to the list of fields. The field formatting or label can safely be ignored - they don't play any role with the "Fullcalendar NG" setting.

Next you open the settings dialog for this format and map the fields in the available select lists. Most commonly that's the date field and the title.

![field-mapping](https://user-images.githubusercontent.com/842066/158639177-fae26573-b584-4773-b342-1fd83270337e.png)

Save the settings and update the preview, and there's your calendar.

But what's that? The title of the event looks odd (has escaped markup) and there's eventually a warning: "The "Multiple field setting" for the field_datedate field is currently to display all in one row, which is not recommended."

Easy to fix:

1. Edit the title field and uncheck "Link this field to the original piece of content", apply
2. Edit the date field and under "Multiple field settings" uncheck "Display all values in the same row", apply

That's it.

![first-calendar](https://user-images.githubusercontent.com/842066/158638590-67fa5117-59e1-4780-bef7-c0d87e7b81e8.png)