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

> ℹ️ If your calendar/list sources have a field that contains the category value assigned to each event/item, the Category Name you enter will need to match the text within that category field.

![image](https://github.com/user-attachments/assets/57b2cc76-62fe-4b34-93fe-6be9993b11d3)

Below is an example screenshot showing the error details when field values are invalid (in row 2):

![image](https://github.com/user-attachments/assets/7bded9af-58e8-47ba-b582-750a0a7c2f38)

The **Advanced Edit** option provides a CSS editor to customize the styles applied to a specific category. The editor provides IntelliSense features which show you the available CSS styles as you begin typing or after you press `Ctrl+Space`. The ".CategoryClassName" that's shown by default does not need to be modified because it is dynamically changed at runtime. If you want to apply custom styles across _all_ of your categories, refer to the **Advanced Features** section below to learn about adding custom CSS _to the page_ (rather than to individual categories). Note that if the code editor has an error it will be indicated by a red squiggly line as identified in the below screenshot. When errors like this are present, any changes you've made may _not_ be saved.

![image](https://github.com/user-attachments/assets/9895aaf9-b436-46fa-9755-03359742881f)

> ⚠️ For the code editor to load you must be able to access the cdn.jsdelivr.net domain. For example, this [monaco-editor page](https://cdn.jsdelivr.net/npm/monaco-editor@0.47.0/) needs to be accessible. In the DoD365-Sec tenant this is not a requirement.

### Rows/Swimlanes
The _Row name_ that's entered is shown as the _display name_ of the row in the far left section of the Timeline as well as in the box that appears below the Timeline when a row is "toggled off".

![image](https://github.com/user-attachments/assets/f0f826fc-69f8-4ad7-a18a-b831852507ff)

The _display name_ of the row can be changed using the **Advanced Edit** option which provides an HTML editor that you can use to enter any valid HTML.  The following default template is provided which injects the value of the _Row name_ in place of the {{name}} text.

    <!-- Two curly braces indicates a property/field value will be injected -->
    <div>{{name}}</div>`

You can customize this default template or completely replace it with your own custom HTML. For example, to **bold** the name of the row and add a small sub/tag line _below_ the row's name, the following HTML can be used.

    <!-- Two curly braces indicates a property/field value will be injected -->
    <div><b>{{name}}</b></div>
    <div><small>Sub/tag line here</small>
 
To have a completely different, **bolded** display name shown with an image below the text, the following example can be used:

    <div><b>Configuration events</b></div>  
    <div><img src="/_layouts/images/components.gif" style="width:34px"></div>  

> ℹ️ Any <script> element that is added for the purpose of trying to inject JavaScript will be ignored/not processed.

As of **v0.6.0**, the _CSS Class_ field is available for you to specify a valid CSS class name that will be assigned to the row. Referring to the **Advanced Features** section below to add custom CSS _to the page_, you can add a CSS class definition with your specified name and include any styles you desire for that specific row. This can be useful, for example, if you want to color an entire row differently from the others.

## Data Source Settings
As of **v0.6.0**, the _existing_ SharePoint lists configurations were moved into this section along with a _newly_ added Outlook calendars configuration.

### SharePoint Lists (and calendars)
Configure these options to specify the SharePoint lists (and legacy/classic calendars) you want to render in the timeline.

> ℹ️ For large lists (5,000+ items), you may need to index to your end date field to avoid list view threshold problems

{table placeholder}