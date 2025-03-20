# Introduction
In this article you'll learn to use the **Timeline Calendar** web part, including both it's _basic_ and _advanced_ features.

# Timeline Features
After adding the web part to a page you'll see some of it's basic structural elements. Above the timeline itself is the legend with the filterable **Categories** that you configure. On the left of the timeline are _optional_ **Rows** (or swim lanes) that you can configure. **Left-clicking** on either a _category_ or a _row_ will filter that content out of the timeline until you re-click to add it back. **Right-clicking** on either a _category_ or a _row_ will focus on just that item, filtering out the other categories or rows. You can even click and drag a _row_ up/down to reorder it, but note that this reordering only affects you and is _not_ saved for the next time you view the Timeline. The vertical red line indicates the _current_ date & time and can be removed as discussed later in the **Advanced Features** section. Scrolling your mouse wheel will zoom the timeline in/out and the months/day axis will _automatically_ adjust to best display within the available space. You can also configuring the scrolling experience via the advanced options.

![image](https://github.com/user-attachments/assets/11c8cef5-d196-408d-a146-efa662676b13)

As with any web part in SharePoint, clicking on the edit icon (shown outside of the web part after clicking _within_ the web part to enable that surrounding interface) will open a properties pane on the right side of the screen.  This pane is organized into multiple "pages" with each page containing various settings/options.  Beginning with **Page 1**:

## Basic Settings
Here you configure the Categories, Rows, and Lists which combined produce the timeline visualization.

### Categories
Entries you define here will be shown within the legend above the Timeline, unless you uncheck the _Visible_ box.  All options within the _Basic Settings_ area provide a similarly structured interface, so it's helpful to learn the basics of this component.  The _numbered dropdowns_ on the left enable you to _reorder_ the entries.  Field names marked with a red asterisk* indicate the field is required.  If such a field does not contain a valid entry, changes to that row will not be saved.  This will be indicated by the circle "**i**" icon (at the far right of the row) turning **red**, and when clicked it will reveal details of the problematic fields.  Existing rows can be deleted by clicking on the "**X**" icon at the far right of the row and new rows can be added by clicking on the "**+**" icon within the grey-colored row at the bottom of the table.

> [!IMPORTANT]
> If your calendar/list sources have a field that contains the category value assigned to each event/item, the Category Name you enter will need to match the text within that category field.

![image](https://github.com/user-attachments/assets/57b2cc76-62fe-4b34-93fe-6be9993b11d3)

Below is an example screenshot showing the error details when field values are invalid (in row 2):

![image](https://github.com/user-attachments/assets/7bded9af-58e8-47ba-b582-750a0a7c2f38)

The **Advanced Edit** option provides a CSS editor to customize the styles applied to a specific category. The editor provides IntelliSense features which show you the available CSS styles as you begin typing or after you press `Ctrl+Space`. The ".CategoryClassName" that's shown by default does not need to be modified because it is dynamically changed at runtime. If you want to apply custom styles across _all_ of your categories, refer to the **Advanced Features** section below to learn about adding custom CSS _to the page_ (rather than to individual categories). Note that if the code editor has an error it will be indicated by a red squiggly line as identified in the below screenshot. When errors like this are present, any changes you've made may _not_ be saved.

![image](https://github.com/user-attachments/assets/9895aaf9-b436-46fa-9755-03359742881f)

> [!WARNING]
> For the code editor to load you must be able to access the cdn.jsdelivr.net domain. For example, this [monaco-editor page](https://cdn.jsdelivr.net/npm/monaco-editor@0.47.0/) needs to be accessible. In the DoD365-Sec tenant this is not a requirement.

### Rows/Swimlanes
The _Row name_ that's entered is shown as the _display name_ of the row in the far left section of the Timeline as well as in the box that appears below the Timeline when a row is "toggled off".

![image](https://github.com/user-attachments/assets/f0f826fc-69f8-4ad7-a18a-b831852507ff)

The _display name_ of the row can be changed using the **Advanced Edit** option which provides an HTML editor that you can use to enter any valid HTML.  The following default template is provided which injects the value of the _Row name_ in place of the {{name}} text.

````
<!-- Two curly braces indicates a property/field value will be injected -->
<div>{{name}}</div>
````

You can customize this default template or completely replace it with your own custom HTML. For example, to **bold** the name of the row and add a small sub/tag line _below_ the row's name, the following HTML can be used.

````
<!-- Two curly braces indicates a property/field value will be injected -->
<div><b>{{name}}</b></div>
<div><small>Sub/tag line here</small>
````
 
To have a completely different, **bolded** display name shown with an image below the text, the following example can be used:

````
<div><b>Configuration events</b></div>  
<div><img src="/_layouts/images/components.gif" style="width:34px"></div>  
````

> [!NOTE]
> Any <script> element that is added for the purpose of trying to inject JavaScript will be ignored/not processed.

As of **v0.6.0**, the _CSS Class_ field is available for you to specify a valid CSS class name that will be assigned to the row. Referring to the **Advanced Features** section below to add custom CSS _to the page_, you can add a CSS class definition with your specified name and include any styles you desire for that specific row. This can be useful, for example, if you want to color an entire row differently from the others.

## Data Source Settings
As of **v0.6.0**, the _existing_ SharePoint lists configurations were moved into this section along with a _newly_ added Outlook calendars configuration.

### SharePoint Lists (and calendars)
Configure these options to specify the SharePoint lists (and legacy/classic calendars) you want to render in the timeline.

> [!TIP]
> For large lists (5,000+ items), you may need to index to your end date field to avoid list view threshold problems

| Field | Explanation |
| ----- | ----------- |
| Site URL | Defaults to the current site but can be changed to any site within your home tenant. This should be a link to just _the site itself_, without any _/Lists_ or _/SitePages_ text after the site portion of the URL.<br><br> ℹ️ Connecting to OneDrive site URLs is _not_ supported |
| List | After entering a valid Site URL that you have read access to, the **List** field will auto-populate with lists and calendars you have read access to.  Within the **Calendars** grouping at the top you'll find SharePoint calendars that were created with the legacy/classic calendar list template. Modern lists, even ones that have a "calendar" view, will appear within the **Lists** grouping.<br><br>ℹ️ As of v.0.5.3, all SharePoint list types should be available to select, including "Custom Grid" |
| View | After selecting a value for the List field, this **View** field will auto-populate with public views available in that list. This field is optional and leaving it blank will cause all events/items from the list to be queried.  To only query a subset of the items from the specified list, you can select one of the available public views. An advanced option is also available should you either (1) not have any views available, or (2) desire to write the raw CAML query yourself. |
| Event Title | After selecting a value for the List field, the **Event Title** field will auto-populate with applicable fields to select.  Choose the field that contains the title of the items you want displayed within the Timeline. Note that only certain field types can be selected including _Single line of text_, _Choice_ (single selection), _Lookup_, _User_, and _Calculated_ fields. As of **v0.6.3**, the _Name_ field from document libraries can be selected.<br><br>For ideas on using a Calculated field to change the event title, see these conversations:Customize/Override displayed Event TitlePulling image from event to display it as a small icon near event title on timeline view<br><br>ℹ️ As of **v0.6.0**, the _tooltip_ for this and the following dropdowns will show the _internal name_ of the field in parenthesis if it's different from the display name. For example: "Event Title (Title)" |
| Start Date | After selecting a value for the List field, the **Start Date** field will auto-populate with applicable fields to select. Choose the field that contains the **Start Date** of the items you want displayed within the Timeline. Note that only _Date and Time_ field types can be selected.<br><br>ℹ️ The timeline calendar converts dates/times to render them in the time zone set on your computer. As a result, you may see events showing with a different time than what you see when viewing the source SharePoint list/calendar. This is due to SharePoint using the time zone set in the site's regional settings. |
| End Date | After selecting a value for the List field, the **End Date** field will auto-populate with applicable fields to select. This field is _optional_ to account for certain scenarios in which lists may only have a single date for items to be plotted (as a point) on the Timeline.  If applicable, choose the field that contains the **End Date** of the items you want displayed within the Timeline. Note that only _Date and Time_ field types can be selected. |
| Category | After selecting a value for the List field, the **Category** field will auto-populate with applicable fields to select. Although this field is technically optional, in most cases you should select a valid in order to assign a **Category** (and thus a color) to events/items on the Timeline.  There are different options available as shown by the title of the groupings:<br><br>**Category Field**<br>Selecting a field will use the _value_ of that field to assign the category to each event/item queried from the list.  For example, legacy/classic calendars have a "Category" field with choice options including Anniversary, Business, and Meeting. By selecting this category field, events that were tagged with the _Meeting_ option will have the "Meeting" category colored applied to them.<br><br>ℹ️ Only certain field types can be selected including _Single line of text, Choice, Lookup, User_, and _Calculated_ fields. As of **v0.6.0**, this was expanded to include the multi-select version of these fields in addition to the _Managed Metadata_ field.<br><br>**Static Category**<br>When you want all items queried from the list, for the specified view, to have the same category [color] applied to them, use this section to specify the desired category. |
| Row/Swimlane | After selecting a value for the List field, the Row/Swimlane field will auto-populate with applicable fields to select. There are different options available as shown by the title of the groupings:<br><br>**Row/Swimlane Field**<br>Selecting a field will use the _value_ of that field to assign the event/item to the identified row by matching on the _Row name_ value. For example, lets assume you have a choice field called "Organization" with options of _AFRICOM, EUCOM_, and _DoD_. By selecting this row/swimlane field, events that were tagged with the _EUCOM_ option will appear within the row/swimlane that has a "EUCOM" Row _name value_.<br><br>ℹ️ As of v0.5.3, you can select _multi-value_ Choice, Lookup, and User fields as well as Single line of text and Calculated fields.<br><br>**Static Row/Swimlane**<br>When you want all items queried from the list, for the specified view, to appear within the same row, use this section to specify the desired row. |
| Advanced | Provides a JSON editor that lets you configure additional properties/behaviors that do not have a visual user interface for them. The following are the only accepted properties: |

| Name | Type | Default value | Description |
| ---- | ---- | ------------- | ----------- |
| **visible** | Boolean | _true_ | If set to _false_, the specified list & view will _not_ be queried for events/items. |
| **camlFilter** | String | _null_ | In situations where you cannot create a view for the subset of data you want out of a list/calendar (such as in cases when you only have read access), you can specify the underlying [CAML query](https://learn.microsoft.com/en-us/sharepoint/dev/schema/query-schema) that should be used to query the list. For example:<br>````"<Eq><FieldRef Name='Post_x0020_in_x0020_LRC'/><Value Type='Text'>Yes</Value></Eq>"```` |
| **dateInUtc** | Boolean | _true_ | By default, SharePoint will return date fields in ISO 8601 UTC format (ex: "2023-10-31T08:30:00Z") which ensures the original time [zone] is factored in when converting the date/time to that of the current user's machine. If this property is set to _false_, SharePoint will not return dates in UTC/Zulu time (ex: "2023-10-31 08:30:00") which can result in different event times as the date/time value is treated as already being in the current user's time zone. |
| **extendEndTimeAllDay** | Boolean | _true_ | Added as of **v0.6.0**, by default this affects lists (not classic calendars) by causing the _End Date_ field's value to be set to the _end_ of the day. The rational for this is that if you have a two day event (for example), you expect the event to last for the entire end of the last day. If no time value is specified for the end date, SharePoint returns that date value as the _start_ of the day, and thus the timeline would not show the event as lasting that entire day. If you want to use the exact date/time value that SharePoint provides, set this property to _false_.
| **multipleCategories** | String | _"useFirst"_ | Added as of **v0.6.0**, by default this causes the _first_ value of a _multi-select_ category field to be used in assigning the category to the item. The alternate value is _"useLast"_. |
| **fieldValueMappings** | Object | _null_ | Added as of **v0.6.3**, by default there are no mappings. To map/change the value of fields to a different value, you can specify an object with properties for the _field name_ to map ("Category" in the below example) with an object value that defines the desired mappings. The following example specifies mappings for the _Category_ field so that the "Admin Event", "Cdr Priority", and "Free Day" values are instead shown with more desired values:<br><pre lang="json">"fieldValueMappings": {&#13;   "Category": {&#13;      "Admin Event": "Administrative",&#13;      "Cdr Priority": "Unit Function",&#13;      "Free Day": "Holiday"&#13;   }&#13;}</pre> |
| **showFolderView** | Boolean | _false_ | Added as of **v0.6.3**, by default document library events when clicked will open the display form. For scenarios where folders or document sets are used, setting this to _true_ will instead open the folder view that shows the files contained within the folder/document set. |
| **limitHolidayToRow** | Boolean | _false_ | Added as of **v0.6.3** in which the default behavior was changed to now render holiday category events as background event bars across all rows even when a row is specified. This behavior can be altered by setting the value to _true_ to force the holiday event background bars to be scoped to the specified row. |

### Outlook Calendars

Added as of **v0.6.0**, configure these options to specify the Outlook (Exchange) calendars you want to render in the timeline. In order to use this Outlook integration feature, your tenant admins must first approve use of the Graph API permissions necessary to power this feature. Otherwise, you will see errors stating that Graph API permissions have not been approved. Additionally, due to security settings within DoD tenants, you may not be able to utilize this functionality while connected over a Flow 3/commercial network connection. Full functionality may only be possible while connected to NIPR or using VPN or AVD.

<table>
<tr>
<th>Field</th><th>Explaination</th>
</tr>
<tr>
<td>User/org Box/Group</td>
<td>

Search for the user, org box/shared mailbox, or Microsoft/Office 365 Group that you want to query calendar data from. You can search by the display name or email address. Once clicked on, this field will display a listing of groups you are a member of (if the _User.Read_ permission was approved by your tenant admins). This searching capability requires approval of at least the _User.Read.All_ & _Group.Read.All_ permissions. 

</td>
</tr>
<tr>
<td>Calendar</td>
<td>

After selecting a value for the above field, this field will auto-populate with the available calendars you have access to. If your tenant admins have not approved of the _Calendars.Read.Shared_ permission, then you will see an error message indicating so. However, if the Calendar dropdown field is populated, you can ignore this warning message and continue anyway.<br>
<img src="https://github.com/user-attachments/assets/493ff5d9-f871-48e6-a9b9-fd4c37b5dbc3">

</td>
</tr>
<tr>
<td>Filter Query</td>
<td>
Enter an <a target="_blank" href="https://learn.microsoft.com/en-us/graph/filter-query-parameter">OData filter</a> (which will be internally passed to the $filter query parameter) if you want to limit/filter the data returned. See the <a href="https://learn.microsoft.com/en-us/graph/api/resources/event" target="_blank">event resource type</a> documentation for details on the available properties. Here are some _example_ queries with a description of what they filter:<br>

<table style="width:90%">
<tr>
<th>Filter</th><th>Description</th>
</tr>
<tr>
<td>
categories/any(c:c eq '<b>Green category</b>')
</td>
<td>
Queries only events tagged with the category name: <b>Green category</b>
</td>
</tr>
<tr>
<td>
startswith(subject, '<b>Admin:</b>')
</td>
<td>
Queries only events that have a title starting with the text: <b>Admin:</b>
</td>
</tr>
<td>
contains(subject, '<b>project</b>')
</td>
<td>
Queries only events with a title containing the text: <b>project</b>
</td>
</tr>
<tr>
<td>

seriesMasterId eq null<br>
_or_<br>
type eq 'singleInstance'

</td>
<td>
Both of these filters do the same thing, query only "single instance"<br>
events which excludes recurring events
</td>
</tr>
</table>

> [!WARNING]
> Do **not** enter _$filter=_ as this is internally added for you. Instead, just enter the query value with the expression(s) you want.
> Additionally, using the **not()** operator results in a server error and thus cannot be used.

</td>
</tr>
<tr>
<td>Category</td>
<td>

The **Category** field will auto-populate with applicable fields to select. Although this field is technically optional, in most cases you should select a valid in order to assign a **Category** (and thus a color) to events/items on the Timeline. There are different options available as shown by the title of the groupings:

**Category Field**<br>
Selecting a field will use the _value_ of that field to assign the category to each event/item queried from the list.  For example, Outlook calendars have a "Categories" field with choice options including "Blue category", "Green category", etc. By selecting this category field, events that were tagged with the _Blue category_ option will have that category value applied to them.

> [!NOTE]
> Only certain fields from Outlook calendars can be selected including the _Categories, Show As_, and _Charm/Icon_ field.

Possible values for the _Show As_ field are listed in the [event resource type](https://learn.microsoft.com/en-us/graph/api/resources/event) documentation. You can use the _fieldValueMappings_ advanced configuration explained below to map (change) field values to more desired values for display in the timeline. This also applies to the "charmIcon" field that was internally created (not part of the event resource type) to get the value of this special field only accessible via Outlook Online/OWA.

**Static Category**<br>
When you want all events queried from the calendar to have the same category [color] applied to them, use this section to specify the 
desired category.

</td>
</tr>
<tr>
<td>Row/Swimlane</td>
<td>

The **Row/Swimlane** field will auto-populate with applicable fields to select. There are different options available as shown by the title of the groupings:

**Row/Swimlane Field**<br>
Selecting a field will use the _value_ of that field to assign the event to the identified row by matching on the _Row name_ value. For example, lets assume you select the "Show As" field and have added rows for "free", "busy", and "oof" (based on the values in the [event resource type](https://learn.microsoft.com/en-us/graph/api/resources/event) documentation). By selecting this field as the row/swimlane field, events that have a Show As field value of "Busy" will appear within the row/swimlane that has the "busy" _Row name_ value. Note the difference in capitalization is because the _internal_ value of the Show As field is not the same as what is displayed. You can use the _fieldValueMappings_ advanced configuration explained below to map (change) field values to more desired values for display in the timeline.

**Static Row/Swimlane**<br>
When you want all events queried from the calendar to appear within the same row, use this section to specify the desired row.

</td>
</tr>
<tr>
<td>Advanced</td>
<td>
Provides a JSON editor that lets you configure additional properties/behaviors that do not have a visual user interface for them.  The following are the only accepted properties:

> [!WARNING]
> Only valid JSON is accepted; when errors (identified with a red squiggly line) are present, any changes you've made will be saved

</td>
</tr>
</table>

<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Default value</th>
<th>Description</th>
</tr>
<tr>
<td><b>visible</b></td>
<td>Boolean</td>
<td><em>true</em></td>
<td>If set to false, the specified list & view will not be queried for events/items.</td>
</tr>
<tr>
<td><b>multipleCategories</b></td>
<td>String</td>
<td><em>"useFirst"</em></td>
<td>By default this causes the first value of a multi-select category field to be used in assigning the category to the item. The alternate value is "useLast".</td>
</tr>
<tr>
<td><b>fieldValueMappings</b></td>
<td>Object</td>
<td><em>null</em></td>
<td>

There are no mappings by default. To map/change the value of fields to a different value, you can specify an object with properties for the field name to map ("showAs" in the below example) with an object value that defines the desired mappings. The following example specifies mappings for the showAs field so that the internal "oof", "free", and "busy" values are instead shown with more desired values:

<pre lang="json">"fieldValueMappings": {&#13;   "showAs": {&#13;      "oof": "Out of Office",&#13;      "free": "Free",&#13;      "busy": "Busy"&#13;   }&#13;}</pre>

Adding to the above, another example below adds mappings for the categories field so that you "change" the colored categories (from M365 Group calendars) to match more desired values:

````
"fieldValueMappings": {
   "showAs": {
        "oof": "Out of Office",
        "free": "Free",
        "busy": "Busy"
    },
    "categories": {
        "Blue category": "Admin",
        "Green category": "Meeting"
    }
}
````

> [!NOTE]
> These mappings also apply to the field values when displayed in the tooltip.

</td>
</tr>
</table>

{placeholder}
<details>

<summary>Some Advanced editor properties:</summary>

### Header here

Details

</details>
