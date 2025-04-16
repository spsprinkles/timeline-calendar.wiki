# Timeline Structure
After adding the web part to a page you'll see some of it's basic structural elements. Above the timeline itself is the legend with the filterable **Categories** that you configure. On the left of the timeline are _optional_ **Rows** (or swim lanes) that you can configure. **Left-clicking** on either a _category_ or a _row_ will filter that content out of the timeline until you re-click to add it back. **Right-clicking** on either a _category_ or a _row_ will focus on just that item, filtering out the other categories or rows. You can even click and drag a _row_ up/down to reorder it, but note that this reordering only affects you and is _not_ saved for the next time you view the Timeline. The vertical red line indicates the _current_ date & time and can be removed as discussed later in the **Advanced Features** section. Scrolling your mouse wheel will zoom the timeline in/out and the months/day axis will _automatically_ adjust to best display within the available space. You can also configuring the scrolling experience via the advanced options.

![image](https://github.com/user-attachments/assets/11c8cef5-d196-408d-a146-efa662676b13)

As with any web part in SharePoint, clicking on the edit icon (shown outside of the web part after clicking _within_ the web part to enable that surrounding interface) will open a properties pane on the right side of the screen.  This pane is organized into multiple "pages" with each page containing various settings/options.  Beginning with **Page 1**:

# Basic Settings
Here you configure the Categories, Rows, and Lists which combined produce the timeline visualization.

## Categories
Entries you define here will be shown within the legend above the Timeline, unless you uncheck the _Visible_ box.  All options within the _Basic Settings_ area provide a similarly structured interface, so it's helpful to learn the basics of this component.  The _numbered dropdowns_ on the left enable you to _reorder_ the entries.  Field names marked with a red asterisk* indicate the field is required.  If such a field does not contain a valid entry, changes to that row will not be saved.  This will be indicated by the circle "**i**" icon (at the far right of the row) turning **red**, and when clicked it will reveal details of the problematic fields.  Existing rows can be deleted by clicking on the "**X**" icon at the far right of the row and new rows can be added by clicking on the "**+**" icon within the grey-colored row at the bottom of the table.

> [!IMPORTANT]
> If your calendar/list sources have a field that contains the category value assigned to each event/item, the Category Name you enter will need to match the text within that category field.

![image](https://github.com/user-attachments/assets/57b2cc76-62fe-4b34-93fe-6be9993b11d3)

Below is an example screenshot showing the error details when field values are invalid (in row 2):

![image](https://github.com/user-attachments/assets/7bded9af-58e8-47ba-b582-750a0a7c2f38)

The **Advanced Edit** option provides a CSS editor to customize the styles applied to a specific category. The editor provides IntelliSense features which show you the available CSS styles as you begin typing or after you press `Ctrl+Space`. The ".CategoryClassName" that's shown by default does not need to be modified because it is dynamically changed at runtime. If you want to apply custom styles across _all_ of your categories, refer to the **Advanced Features** section below to learn about adding custom CSS _to the page_ (rather than to individual categories). Note that if the code editor has an error it will be indicated by a red squiggly line as identified in the below screenshot. When errors like this are present, any changes you've made may _not_ be saved.

![image](https://github.com/user-attachments/assets/9895aaf9-b436-46fa-9755-03359742881f)

> [!WARNING]
> For the code editor to load you must be able to access either the https://cdnjs.cloudflare.com or https://cdn.jsdelivr.net domains. For example, either [this file from CloudFlare](https://cdnjs.cloudflare.com/ajax/libs/monaco-editor/0.47.0/min/vs/loader.min.js) or [this file from jsDelivr](https://cdn.jsdelivr.net/npm/monaco-editor@0.47.0/package.json) must be able to load in your browser. In the DoD365-Sec tenant this is not a requirement.

## Rows/Swimlanes
The _Row name_ that's entered is shown as the _display name_ of the row in the far left section of the Timeline as well as in the box that appears below the Timeline when a row is "toggled off".

![image](https://github.com/user-attachments/assets/f0f826fc-69f8-4ad7-a18a-b831852507ff)

The _display name_ of the row can be changed using the **Advanced Edit** option which provides an HTML editor that you can use to enter any valid HTML.  The following default template is provided which injects the value of the _Row name_ in place of the {{name}} text.

```html
<!-- Two curly braces indicates a property/field value will be injected -->
<div>{{name}}</div>
```

You can customize this default template or completely replace it with your own custom HTML. For example, to **bold** the name of the row and add a small sub/tag line _below_ the row's name, the following HTML can be used.

```html
<!-- Two curly braces indicates a property/field value will be injected -->
<div><b>{{name}}</b></div>
<div><small>Sub/tag line here</small>
```
 
To have a completely different, **bolded** display name shown with an image below the text, the following example can be used:

```html
<div><b>Configuration events</b></div>  
<div><img src="/_layouts/images/components.gif" style="width:34px"></div>  
```

> [!NOTE]
> Any \<script\> element that is added for the purpose of trying to inject JavaScript will be ignored/not processed.

As of **v0.6.0**, the _CSS Class_ field is available for you to specify a valid CSS class name that will be assigned to the row. Referring to the **Advanced Features** section below to add custom CSS _to the page_, you can add a CSS class definition with your specified name and include any styles you desire for that specific row. This can be useful, for example, if you want to color an entire row differently from the others.

# Data Source Settings
As of **v0.6.0**, the _existing_ SharePoint lists configurations were moved into this section along with a _newly_ added Outlook calendars configuration.

## SharePoint Lists (and calendars)
Configure these options to specify the SharePoint lists (and legacy/classic calendars) you want to render in the timeline.

> [!TIP]
> For large lists (5,000+ items), you may need to index to your end date field to avoid list view threshold problems

<table>
<tr>
<th>Field</th>
<th>Explaination</th>
</tr>
<tr>
<td>

Site URL

</td>
<td>

Defaults to the current site but can be changed to any site within your home tenant. This should be a link to just _the site itself_, without any _/Lists_ or _/SitePages_ text after the site portion of the URL.

> [!NOTE]
> Connecting to OneDrive site URLs is _not_ supported

</td>
</tr>
<tr>
<td>List</td>
<td>

After entering a valid Site URL that you have read access to, the **List** field will auto-populate with lists and calendars you have read access to.  Within the **Calendars** grouping at the top you'll find SharePoint calendars that were created with the legacy/classic calendar list template. Modern lists, even ones that have a "calendar" view, will appear within the **Lists** grouping.

> [!NOTE]
> As of **v.0.5.3**, all SharePoint list types should be available to select, including "Custom Grid"

</td>
</tr>
<tr>
<td>View</td>
<td>

After selecting a value for the List field, this **View** field will auto-populate with public views available in that list. This field is optional and leaving it blank will cause all events/items from the list to be queried.  To only query a subset of the items from the specified list, you can select one of the available public views. An advanced option is also available should you either (1) not have any views available, or (2) desire to write the raw CAML query yourself.

</td>
</tr>
<tr>
<td>Event Title</td>
<td>

After selecting a value for the List field, the **Event Title** field will auto-populate with applicable fields to select.  Choose the field that contains the title of the items you want displayed within the Timeline. Note that only certain field types can be selected including _Single line of text_, _Choice_ (single selection), _Lookup_, _User_, and _Calculated_ fields. As of **v0.6.3**, the _Name_ field from document libraries can be selected.

> [!NOTE]
> As of **v0.6.0**, the _tooltip_ for this and the following dropdowns will show the _internal name_ of the field in parenthesis if it's different from the display name. For example: "Event Title (Title)"

For ideas on using a Calculated column/field to change the event title, click to expand these sections below:

<details>

<summary><b>Customize/Override Displayed Event Title</b></summary>

<blockquote>

A calculated column can be used display additional information within your event title. It can also be used to render HTML in case you want to selectively change the font color of the title based on some field value. For example, say you have a list like this:

![image](https://github.com/user-attachments/assets/001afe17-808c-4760-bc3f-c273a4879cfd)

The "Title with Status" field is a **Calculated** column that has the following formula which looks at the Status value and outputs the Title wrapped in a <span> element with some CSS to color the text.

> =IF(Status="Completed","<span style='color:blue;'>"&Title&"</span>",IF(Status="Lagging","<span style='color:orange'>"&Title&"</span>",Title))

Then in the **Configure SharePoint Lists** section of the web part you would select to use that field as the _Event Title_.

![image](https://github.com/user-attachments/assets/9bfa06f1-71b3-4ec6-a7d3-794b5306cdcf)

That results in the following display for the events:

![image](https://github.com/user-attachments/assets/9489f91a-0664-4ba9-9329-0b5674321173)

</blockquote>

</details>

<details>

<summary><b>Render an Image with the Event's Title Based on Another Field's Value</b></summary>

<blockquote>

A calculated column can be used render an image with the event's title based on the value of another field. Say you want to render the unit's logo before the event name on the timeline and you have a required choice field named **Unit** that allows a _single_ section with options like:

* 114 SC Bn
* 21 SC Bde
* HHC21SCBde
 
Create your unit images to match those names (for example "114 SC Bn**.png**" or **.jpg** but make sure all are the same file extension) and store them all in the same place. It doesn't matter where, but take note of the location and folder you put them in. Lets say you put them all in the **/sites/SomeSite/SiteAssets/UnitLogos/** folder location. You can now create a calculated column and use the below formula example.

> =CONCATENATE("\<img src='**/sites/SomeSite/SiteAssets/UnitLogos/**", [**Unit**],"**.png**' width='**20**' height='**20**'>", [**Title**])

Change the **bolded** items to match your details and then in the Timeline Calendar web part select this calculated column as your Title field in the configure SharePoint Lists area.

You can make these formulas very complicated and do other things such as show event text as ~~striked out~~ or with alternative colors based on the value of several different fields. For example, with fields named _Key Event, Event Type, Unit Category, Modified_, and _Duration_, you could have a formula such as:

> =IF([Key Event]="Yes",CONCATENANTE("\<img src='/sites/SomeSite/SiteAssets/Icons/KeyEvents.png' width='20' height='20'/>","\<b>",[Title],"\</b>"),IF([Event Type]="Canceled",CONCATENANTE("\<s>",[Title],"\</s>"),IF([Event Type]="Tentative",CONCATENATE([Title]," (T)"),IF(AND([Event Type]="Changed",[Modified] > (TODAY()-10)),CONCATENANTE("\<img src='/sites/SomeSite/SiteAssets/Icons/EventChanged.png' width='20' height='20'/>","\<span style='color:green'>",[Title],"\</span>"),IF([Duration]=0,CONCATENANTE("\<img src='/sites/SomeSite/SiteAssets/Icons/",[Unit Category],".png' width='20' height='20'/>",[Title]),[Title]
)))))

With this you could get results such as the following:

![image](https://github.com/user-attachments/assets/8bebf92f-4ea1-43bb-8639-fa4d578f8075)

</details>

</td>
</tr>
<tr>
<td>Start Date</td>
<td>

After selecting a value for the List field, the **Start Date** field will auto-populate with applicable fields to select. Choose the field that contains the **Start Date** of the items you want displayed within the Timeline. Note that only _Date and Time_ field types can be selected.

> [!NOTE]
> The timeline calendar converts dates/times to render them in the time zone set on your computer. As a result, you may see events showing with a different time than what you see when viewing the source SharePoint list/calendar. This is due to SharePoint using the time zone set in the site's regional settings.

</td>
</tr>
<tr>
<td>End Date</td>
<td>

After selecting a value for the List field, the **End Date** field will auto-populate with applicable fields to select. This field is _optional_ to account for certain scenarios in which lists may only have a single date for items to be plotted (as a point) on the Timeline.  If applicable, choose the field that contains the **End Date** of the items you want displayed within the Timeline. Note that only _Date and Time_ field types can be selected.

</td>
</tr>
<tr>
<td>Category</td>
<td>

After selecting a value for the List field, the **Category** field will auto-populate with applicable fields to select. Although this field is technically optional, in most cases you should select a valid in order to assign a **Category** (and thus a color) to events/items on the Timeline.  There are different options available as shown by the title of the groupings:

**Category Field**<br>
Selecting a field will use the _value_ of that field to assign the category to each event/item queried from the list.  For example, legacy/classic calendars have a "Category" field with choice options including Anniversary, Business, and Meeting. By selecting this category field, events that were tagged with the _Meeting_ option will have the "Meeting" category colored applied to them.

> [!NOTE]
> Only certain field types can be selected including _Single line of text, Choice, Lookup, User_, and _Calculated_ fields. As of **v0.6.0**, this was expanded to include the multi-select version of these fields in addition to the _Managed Metadata_ field.

**Static Category**<br>
When you want all items queried from the list, for the specified view, to have the same category [color] applied to them, use this section to specify the desired category.

</td>
</tr>
<td>Row/Swimlane</td>
<td>

After selecting a value for the List field, the Row/Swimlane field will auto-populate with applicable fields to select. There are different options available as shown by the title of the groupings:

**Row/Swimlane Field**<br>
Selecting a field will use the _value_ of that field to assign the event/item to the identified row by matching on the _Row name_ value. For example, lets assume you have a choice field called "Organization" with options of _AFRICOM, EUCOM_, and _DoD_. By selecting this row/swimlane field, events that were tagged with the _EUCOM_ option will appear within the row/swimlane that has a "EUCOM" Row _name value_.

> [!NOTE]
> As of **v0.5.3**, you can select _multi-value_ Choice, Lookup, and User fields as well as Single line of text and Calculated fields.

**Static Row/Swimlane**<br>
When you want all items queried from the list, for the specified view, to appear within the same row, use this section to specify the desired row.

</td>
</tr>
<tr>
<td>Advanced</td>
<td>

Provides a JSON editor that lets you configure additional properties/behaviors that do not have a visual user interface for them. The following are the only accepted properties:

> [!WARNING]
> Only valid JSON is accepted; when errors (identified with a red squiggly line) are present, any changes you've made will not be saved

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
<td>

**visible**

</td>
<td>Boolean</td>
<td>

_true_

</td>
<td>

If set to _false_, the specified list & view will _not_ be queried for events/items.

</td>
</tr>
<tr>
<td>

**camlFilter**

</td>
<td>String</td>
<td>

_null_

</td>
<td>

In situations where you cannot create a view for the subset of data you want out of a list/calendar (such as in cases when you only have read access), you can specify the underlying [CAML query](https://learn.microsoft.com/en-us/sharepoint/dev/schema/query-schema) that should be used to query the list. For example:
> \<Eq>\<FieldRef Name='Post_x0020_in_x0020_LRC'/>\<Value Type='Text'>Yes\</Value>\</Eq>"

</td>
</tr>
<tr>
<td>

**dateInUtc**

</td>
<td>Boolean</td>
<td>

_true_

</td>
<td>

By default, SharePoint will return date fields in ISO 8601 UTC format (ex: "2023-10-31T08:30:00Z") which ensures the original time [zone] is factored in when converting the date/time to that of the current user's machine. If this property is set to _false_, SharePoint will not return dates in UTC/Zulu time (ex: "2023-10-31 08:30:00") which can result in different event times as the date/time value is treated as already being in the current user's time zone.

</td>
</tr>
<tr>
<td>

**extendEndTimeAllDay**

</td>
<td>Boolean</td>
<td>

_true_

</td>
<td>

Added as of **v0.6.0**, by default this affects lists (not classic calendars) by causing the _End Date_ field's value to be set to the _end_ of the day. The rational for this is that if you have a two day event (for example), you expect the event to last for the entire end of the last day. If no time value is specified for the end date, SharePoint returns that date value as the _start_ of the day, and thus the timeline would not show the event as lasting that entire day. If you want to use the exact date/time value that SharePoint provides, set this property to _false_.

</td>
</tr>
<tr>
<td>

**multipleCategories**

</td>
<td>String</td>
<td>

_"useFirst"_

</td>
<td>

Added as of **v0.6.0**, by default this causes the _first_ value of a _multi-select_ category field to be used in assigning the category to the item. The alternate value is _"useLast"_.

</td>
</tr>
<tr>
<td>

**fieldValueMappings**

</td>
<td>Object</td>
<td>

_null_

</td>
<td>

Added as of **v0.6.3**, by default there are no mappings. To map/change the value of fields to a different value, you can specify an object with properties for the _field name_ to map ("Category" in the below example) with an object value that defines the desired mappings. The following example specifies mappings for the _Category_ field so that the "Admin Event", "Cdr Priority", and "Free Day" values are instead shown with more desired values:

```json
"fieldValueMappings": {
   "Category": {
      "Admin Event": "Administrative",
      "Cdr Priority": "Unit Function",
      "Free Day": "Holiday"
   }
}
```

</td>
</tr>
<tr>
<td>

**showFolderView**

</td>
<td>Boolean</td>
<td>

_false_

</td>
<td>

Added as of **v0.6.3**, by default document library events when clicked will open the display form. For scenarios where folders or document sets are used, setting this to _true_ will instead open the folder view that shows the files contained within the folder/document set.

</td>
</tr>
<tr>
<td>

**limitHolidayToRow**

</td>
<td>Boolean</td>
<td>

_false_

</td>
<td>

Added as of **v0.6.3** in which the default behavior was changed to now render holiday category events as background event bars across all rows even when a row is specified. This behavior can be altered by setting the value to _true_ to force the holiday event background bars to be scoped to the specified row.

</td>
</tr>
</table>

## Outlook Calendars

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
categories/any(c:c eq '<b>Green</b>')
</td>
<td>
Queries only events tagged with the category name: <b>Green</b>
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

<pre lang="json">"fieldValueMappings": {&#13;   "showAs": {&#13;      "oof": "Out of Office",&#13;      "free": "Free",&#13;      "busy": "Busy"&#13;   },&#13;   "categories": {&#13;      "Blue category": "Admin",&#13;      "Green category": "Meeting"&#13;   }&#13;}</pre>

> [!NOTE]
> These mappings also apply to the field values when displayed in the tooltip.

</td>
</tr>
</table>

### Charm/Icon field

One final aspect of the Outlook Calendars feature to understand is the "Charm/Icon" field. This is a special field that was internally created (via this web part) to make it easier to access this value (it is not listed in the [event resource type](https://learn.microsoft.com/en-us/graph/api/resources/event) documentation). Furthermore, this field can _only_ be set using **Outlook Online/OWA** as it has not yet been incorporated into the Outlook _desktop_ client. It is set by clicking on the "event charm" icon shown to the left of the title field.

![image](https://github.com/user-attachments/assets/5c0f27dd-70b8-44bf-b4be-1f1498f8ca62)

The majority of the bottom row's icons have been crossed out because the value of these icons is _not_ returned by the Graph API (which is used by the timeline to query the data). Furthermore, there are _additional_ icons/charms that do not appear in the _visible selector_ list (shown above). For these icons their value must be **typed** into the title field for them to be selected. The following chart identifies the available icons with their associated Graph API value. You can use the advanced **fieldValueMappings** property (explained above) to map these values to more preferred values to display in the timeline. Note that when values in the below table are shown **bolded**, they do _not_ exactly match the display name. If indicated in the "Shown in Picker" column below that the icon is _not_ shown within the _visible selector_ (the above screenshot), it must be **typed** into the title field to be selected.

| Icon | Display/Typed Name | Graph API Value | Shown in Picker |
| ---- | ------------------ | --------------- | --------------- |
| ![image](https://github.com/user-attachments/assets/2da614f8-8dd5-4781-a09d-59f7fa08d73f) | Cat | Cat | |
| ![image](https://github.com/user-attachments/assets/028ef85e-9852-4286-8d1f-5c7c079feb27) | Dog | Dog | |
| ![image](https://github.com/user-attachments/assets/651c91d5-d60d-417a-bcbc-bfebfbbca467) | Plane | Plane | ✅ |
| ![image](https://github.com/user-attachments/assets/66f0de42-15ed-4025-a88d-c448e2e2c808) | **Note** | **Document1** | ✅ |
| ![image](https://github.com/user-attachments/assets/ab89ad11-8282-4dd9-beb0-612d45589a52) | **First aid** | **FirstAid** | ✅ |
| ![image](https://github.com/user-attachments/assets/102d869d-7e4b-4023-9b9b-53045e1e7540) | Trophy | Trophy | ✅ |
| ![image](https://github.com/user-attachments/assets/3b9c2125-ae3a-4176-b5ad-af8e2b94715d) | Home | Home | ✅ |
| ![image](https://github.com/user-attachments/assets/f2e51125-7e84-4316-8303-5cbf6e36a65e) | Pill | Pill | ✅ |
| ![image](https://github.com/user-attachments/assets/1dd61084-0e8b-40bb-942f-6ed99d006f5b) | Luggage | Luggage | ✅ |
| ![image](https://github.com/user-attachments/assets/8c7e22fe-9c2f-4711-a225-96bdd68e9364) | Cup | Cup | |
| ![image](https://github.com/user-attachments/assets/d996d6c6-2f29-427a-a3a0-918b3d024f17) | Group | Group | ✅ |
| ![image](https://github.com/user-attachments/assets/8858169e-bb4c-4693-ba6a-6ac2c4ab3d3e) | Timer | Timer | ✅ |
| ![image](https://github.com/user-attachments/assets/6dd9dac0-6261-425a-9b4b-3a6b228e25fc) | Music | Music | ✅ |
| ![image](https://github.com/user-attachments/assets/8f90b857-d97d-402e-b590-e3ddeb9acd9e) | Shopping | Shopping | |
| ![image](https://github.com/user-attachments/assets/5e4c3c81-783f-45e3-9126-e281685b1f84) | Car | Car | ✅ |
| ![image](https://github.com/user-attachments/assets/678366d2-eafc-4fbd-905f-d021367e321b) | Star | Star | ✅ |
| ![image](https://github.com/user-attachments/assets/3292c1c7-6ceb-4414-8f3d-cfa1de3da25a) | **Document** | **Document2** | |
| ![image](https://github.com/user-attachments/assets/4a5cd6b7-abcb-4805-9263-f78d67ea5882) | Person | Person | ✅ |
| ![image](https://github.com/user-attachments/assets/f0a60286-2311-4868-9e8f-6b1734857430) | Balloon | Balloon | ✅ |
| ![image](https://github.com/user-attachments/assets/4a0efcf1-d04e-408b-b43f-8ec6159ae3dc) | **Fork knife** | **ForkKnife** | ✅ |
| ![image](https://github.com/user-attachments/assets/6c42d88e-1c0f-4d4f-bcee-9c2cc22a2dd6) | Heart | Heart | ✅ |
| ![image](https://github.com/user-attachments/assets/a742b7d8-e295-4611-b392-e5aeefe35a5b) | Soccer | Soccer | ✅ |
| ![image](https://github.com/user-attachments/assets/c569365a-2554-4a5e-8e56-79bd4b23e823) | Movie | Movie | ✅ |
| ![image](https://github.com/user-attachments/assets/a41aa008-86a3-4057-969f-b0e61e8af3cf) | Chart | Chart | |
| ![image](https://github.com/user-attachments/assets/94f985fb-fdad-421b-9f05-fff58c9f94c3) | Books | Books | ✅ |
| ![image](https://github.com/user-attachments/assets/6d4cdc6a-7c25-4f7c-a234-acd333717097) | Cake | Cake | ✅ |
| ![image](https://github.com/user-attachments/assets/57f1a668-9b44-424e-8069-b0c1826156e8) | **TV** | **Tv** | ✅ |
| ![image](https://github.com/user-attachments/assets/6436d3a0-c238-42f2-94fa-3132e69678d6) | Travel | Travel | |
| ![image](https://github.com/user-attachments/assets/404a42a2-2cea-4c74-ae4f-d93528fd40a0) | **Package delivery** | **PackageDelivery** | ✅ |
| ![image](https://github.com/user-attachments/assets/d9c92c7b-0a2b-40ca-a0b4-2103a6600eb6) | Promotion | Promotion | |
| ![image](https://github.com/user-attachments/assets/028cfd14-cdf3-427b-a409-cc086f3202f0) | Event | Event | ✅ |
| ![image](https://github.com/user-attachments/assets/b0248c53-01f2-4532-8784-1255b8a27e60) | Hotel | Hotel | |
| ![image](https://github.com/user-attachments/assets/13b7fd2e-07e3-42f1-89f5-e45845d95e0b) | **Credit card** | **CreditCard** | ✅ |

## Visualization Settings
The options presented in this section affect how the Timeline is rendered/visualized and can be easily toggled on/off. Note that the "_Set a fixed height to available page size_" option may need to be enabled if you set the "verticalScroll" JSON visualization property to true.

## Date Settings
These final options control the initial view of the Timeline when first rendered on the page as well as the "bounds" for how far to the left (past) and right (future) users can pan/zoom.

# Advanced Features

Within **Page 2** of the settings panel you'll find several advanced settings available.

> [!WARNING]
> For the code editor to load you must be able to access either the https://cdnjs.cloudflare.com or https://cdn.jsdelivr.net domains. For example, either [this file from CloudFlare](https://cdnjs.cloudflare.com/ajax/libs/monaco-editor/0.47.0/min/vs/loader.min.js) or [this file from jsDelivr](https://cdn.jsdelivr.net/npm/monaco-editor@0.47.0/package.json) must be able to load in your browser. In the DoD365-Sec tenant this is not a requirement.

## Edit Timeline visualization properties

The Timeline Calendar uses the vis.js visualization module to render the base timeline. You can refer to the vis.js [Timeline configuration options](https://visjs.github.io/vis-timeline/docs/timeline/#Configuration_Options) page for all available options, but note that only _String, Number, Boolean_, and _Object_ entries are valid JSON property values.  As an example, here's just a small portion of the properties you can define/change:

```json
{
  "showCurrentTime": true,
  "orientation": {
      "axis": "both"
  },
  "verticalScroll": true,
  "zoomKey": "ctrlKey"
}
```

## Customize the hover-over tooltip
When hovering your mouse over events/items on the Timeline, a tooltip is displayed showing certain field/column values from the underlying list/calendar.  This tooltip can be customized and uses the [Handlebars Language](https://handlebarsjs.com/guide/#language-features) for processing the HTML template.  The main point to understand is that field values are dynamically inserted into the tooltip when surrounded by _double_ curly braces.  For fields (like Description) that have HTML content, you must use _three_ curly braces to prevent escaping HTML characters.  Additionally, the _internal name_ of the field must be used which may not match the display name you see within SharePoint or Outlook.

As shown within the default template that appears when clicking to edit the tooltip, there are also some special "handlers" available for processing field values:

| Handler | Description |
| ------- | ----------- |
| date | Formats a date field value in the format "2023-10-31 08:30:00" |
| limit | Shortens _potentially_ long text to prevent the tooltip from growing too large |
| yesNo | Available in **v0.5.3**: Formats a "1" and "0" response from a Yes/No field as "Yes" and "No" |

As of **v0.6.0**, you can find the _internal name_ of your SharePoint fields by hovering over the fields within the dropdown lists. If the internal name does not match the display name, it will be shown in parenthesis after the display name. For example: Swimlane (Organization)

![image](https://github.com/user-attachments/assets/896fe1b4-ff19-4dd8-b989-49bd4d732d61)

If the field you need to find is not showing up (or you are running less than v0.6.0), you can also use the SharePoint REST API to find the internal name. Simply use the following URL format, replacing the **bold placeholders**, and access the URL in your browser.

> https://**{Site URL}**/_api/lists/getByTitle('**Display name of list**')/fields/getByTitle('**Display name of field**')/InternalName

You'll see a text/XML response showing the **internal name** of the field you specified ("Organization" in the below example).

> \<d:InternalName xmlns:d="//schemas.microsoft.com/ado/2007/08/dataservices" xmlns:m="//schemas.microsoft.com/ado/2007/08/dataservices/metadata" xmlns:georss="//www.georss.org/georss" xmlns:gml="//www.opengis.net/gml">**Organization**\</d:InternalName>

For Outlook calendars (added in **v0.6.0**), several [event resource type](https://learn.microsoft.com/en-us/graph/api/resources/event) properties have automatically been mapped to fields specified in the default tooltip template to make it easier to integrate with SharePoint calendar data sources. The following table lists these mappings.

| Outlook/Event Property | Tooltip Template Value |
| ---------------------- | ---------------------- |
| location | Location |
| categories | Category |
| body | Description |
| organizer | Author |
| createdDateTime | Created |
| lastModifiedDateTime | Modified |

## Add custom CSS overrides
The final configuration option enables you to add any custom CSS you want to alter how things are rendered.  For example, if you want the display name box content for each row to be centered instead of left justified, rather than duplicating the CSS to do that within each row’s advanced settings area, you can instead write your own CSS override as shown in this default/initial example.

```css
.vis-labelset .vis-label {
    text-align: center;
}
```

To change the color of the background _weekend_ boxes, you can override the CSS using this example:

```css
.vis-item.weekend {
  background-color:#ebebeb;
  border:#ebebeb;
}
```

For ideas on leveraging the custom CSS overrides section, click to expand these sections below:

<details>

<summary><b>Common CSS classes you may want to override</b></summary>

<blockquote>

**Current time vertical bar**

To change the color of the "current time" vertical bar, you can override this CSS class:

```css
.vis-current-time {
  width:4px;
  background-color: orange;
}
```

***
**Allow holiday text to overflow**

By default, the text entered for a holiday may not be fully visible depending on your zoom level. For example, the "Veteran's Day" text for this holiday row is cut off.<br>
![image](https://github.com/user-attachments/assets/59b3200f-4674-4572-9c66-acdc8e8a71e0)

You can allow holiday text to overflow outside of it's bar by using this CSS override:

```css
.vis-item.vis-background .vis-item-overflow {
  overflow: visible;
}
```

However, note that if you have another holiday shortly after another one, this will cause their text to overflow on top of each other:<br>
![image](https://github.com/user-attachments/assets/9bcb89b7-d33d-41a2-afb6-f74a408a2b58)

If enabling this holiday text overflow, you may also need to add this CSS to ensure the holiday text is rendered on top of weekend bars:

```css
/* Force the background holiday items to appear on top */
.vis-item.vis-background.Holiday {
  z-index: 1;
}
```

***
**Rotate holiday text**

Instead of using the above overflow options, you may choose to have the holiday text be rotated so it reads vertically. However, just as with the above, you will also see event text overlapping the vertical holiday text. Note that this CSS example assumes "Holiday" is your CSS class name:

```css
div.vis-background div.Holiday {
  writing-mode: vertical-rl;
  text-orientation: mixed;
  /* Optional changes */
  border:3px solid black;
}
```

![image](https://github.com/user-attachments/assets/104485c5-27f4-4f9d-8a05-8dc2f7870609)

***
**Alternating row/swimlane colors**

This will make your rows/swimlanes have alternating background colors, similar to an Excel table:

```css
.vis-panel .vis-content .vis-labelset .vis-label:nth-child(even),  
.vis-panel .vis-content .vis-itemset .vis-foreground .vis-group:nth-child(even) {  
  background-color: bisque;  
}
```

***
**Apply specific background colors to rows/swimlanes**

In order to apply _specific_ background colors, you first need to open the Configure Rows/Swimlanes pane and enter a name for the _CSS Class_ to apply to the row:<br>
![image](https://github.com/user-attachments/assets/f92db24a-fbf8-4797-b28c-2294273fc4b9)

Then within the _custom CSS overrides_ area you can define this CSS class (note there is the dot before the class name):

```css
.lightYellowRow {
  background-color:khaki;
}
```

This will result in applying that background color to the specified rows(s):<br>
![image](https://github.com/user-attachments/assets/2bd849ee-74de-420d-99dd-257a76722ce2)

</blockquote>

</details>

<details>

<summary><b>Apply a "dark theme"</b></summary>

<blockquote>

You can use the following as a starter point for changing the Timeline Calendar to display in more of a "dark theme":

```css
/* Legend Boxes - Text Color */
.legendBox.vis-item.vis-range {
  color: gray;
}

/* Date Header - Text Color */
.vis-time-axis .vis-text{
  color: white;
}

/* Date Header - Make Weekend Text Color Lighter */
.vis-time-axis .vis-text.vis-saturday,
.vis-time-axis .vis-text.vis-sunday {
  color: gray;
}

/* Grid - Background Color of Entire Timeline */
div.vis-timeline div.vis-panel.vis-background:first-child {
  background-color:black;
}
/* (Alternate method) Grid - Background Color Including Date Header */
/*.vis-time-axis {
  background-color: black;
}*/

/* Row Header - Text and Background */
.vis-labelset .vis-label { 
  color: white; 
  background-color: black;
}

/* Grid - Vertical Lines */
.vis-time-axis .vis-grid.vis-minor { 
  border-color: rgb(100, 100, 100); 
} 

/* Grid - Change Timeline Calendar Weekend Background Color */
.vis-item.weekend {
  background-color: gray;
}
/* or instead of the above, use this alternative */
/*************************************************/
/* Grid - Set Timeline Calendar Weekend Background Color */
/*.vis-item.weekend {
  background-color: rgb(0, 0, 0, 0);
}*/
/* Grid - Set vis.js Weekend Background Color */
/*.vis-time-axis .vis-grid.vis-saturday,
.vis-time-axis .vis-grid.vis-sunday {
  background: gray;
}*/
/*************************************************/

/* Use only if you want to overwrite the text of all events */
/*.vis-item-content {
  color: gray
}*/

/* Event Points/Dots - Text Color */
/* Only works when "Single day events show as a point/dot" setting is On */
.vis-timeline .vis-item.vis-point { 
  color: white; 
}

/* Set all vertical divider lines to same color */
.vis-timeline, .vis-panel.vis-bottom, .vis-panel.vis-center, .vis-panel.vis-left, .vis-panel.vis-right, .vis-panel.vis-top {
    border-color: dimgray;
}
```

</blockquote>

</details>

<details>

<summary><b>Vertically center the row/swimlane text</b></summary>

<blockquote>

By default, the text/name of rows/swimlanes aligns _to the top_. To _vertically center_ this text you can override this CSS class:

```css
.vis-left .vis-labelset .vis-label {  
  display:flex;  
  align-items:center;  
}
```

Which will result in this:<br>
![image](https://github.com/user-attachments/assets/390b7900-b065-48af-99eb-6c2763fa5fd7)

</blockquote>

</details>

<details>

<summary><b>Use an icon instead of a dot for single-day events</b></summary>

<blockquote>

By default, single-day events will render with a dot colored by the applicable category. To change this dot to an icon you can override this CSS class (replace the _/_layouts/images/star.png_ URL with your own if needed):

```css
/* Use a star instead of a circle/dot for "Category 2" events */  
.vis-item.Category2.vis-dot {  
  background: url("/_layouts/images/star.png") no-repeat;  
  background-color: transparent;  
  border-color: transparent;  
  border-radius: 0px;  
  border: 0px;  
  padding: 0;  
  width: 15px;  
  height: 15px;  
}  
```

</blockquote>

</details>

# "About" section/page

The final **Page 3** of the settings panel doesn't actually provide any _configurable_ settings, but instead provides information about the web part that can be useful for troubleshooting as shown below. As of **v0.6.0**, it also includes a listing of [tenant approved] "Graph API Scopes" that can be useful in troubleshooting the Outlook calendar integration functionality. Ideally you would see something like the following which indicates the _minimum_ needed scopes/permissions to enable full functionality within the Timeline Calendar:

<blockquote>

**Reference & Support**

Shares links to this GitHub repo and more.

**Web Part Version**

Current version of the loaded web part

**Web Part Instance ID**

GUID of this loaded web part instance

**Author**

Details for the current author(s).

**Graph API Scopes (Tenant Approved)**

Calendars.Read.Shared, Group.Read.All, User.Read, User.Read.All

</blockquote>