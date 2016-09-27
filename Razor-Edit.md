[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# Helper: Edit Object in Razor / .net
[//]: # "The title should say if it's an event/method/property, the name, + the Technology like Razor, JavaScript, jQuery"

## Purpose / Description
[//]: # "short description / purpose, 2-3 lines"
Technically the entire Edit-UI is JavaScript based, so all the buttons, events etc. are client side scripts. Writing this JS would be complicated to say the least, so the `Edit` object provides the Razor-Template an intelligent, fast way to generate what's necessary. 


## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"

Here's a quick example of using the `Edit` object in a Razor template: 

```Razor
    <h1>
        Content.Title 
        @Edit.Toolbar(Content)
    </h1>
    <div>...</div>
```
This example shows the title and will add the standard editing-buttons for the `Content` item.

Here's a different example, how to create an _add new item_ button to create a new BlogPost-item.

```Razor
@* this will show an "add" button if the current user is an editor *@
@Edit.Toolbar(actions: "new", contentType: "BlogPost")
```
As you can see, the `actions: "new"` tells the toolbar to only show this one button, while the `contentType: "BlogPost"` says what content-type this new item should be. 

## How it works
[//]: # "Some explanations on the functionality"
The `Edit`-object is always available in all Razor-templates and either...

1. Tells you if it's edit-mode or not: `Edit.Enabled`
1. Creates a Toolbar with `Edit.Toolbar(...)`
    1. with  a content-item + optional specs as to which buttons
    2. without a content-item, but then needs to know what it's targeting (like the content-type)
2. Or creates Context-Information for other edit-functionality with `Edit.ContextAttributes(...)` (this is advanced, and currently only needed for [inner-content][inner-content])

## Working with Toolbars
The `Edit.Toolbar()` has 3 parameters

1. `target` [DynamicEntity][DynamicEntity], optional  
this is a content item which will be toolbared
2. `actions` string, optional  
this is a comma-separated string overriding the default buttons which the toolbar will create. TODO
3. `contentType` string, optional  
this is necessary if you want a _new_ button which would open the dialog to create a new item, and you don't have a target-item which already tells the system what type to use. This allows you to create a button for a new "Category" and another button for a new "BlogPost" etc.
4. `prefill` object, optional  
allows a _new_ dialog to receive values as a prefill, for example to already specify a date, title, category, etc.

### The Toolbar Actions
_Note:_ at the moment, the buttons are grouped into bundles like

1. initial buttons
2. list buttons
3. template / view buttons
4. app buttons

This grouping is currently static and cannot be changed. Because of this, just using `actions: "develop"` won't show anything, because it's hidden till the `more` button was clicked a few times. So if you want any advanced buttons, for now you'll also need to supply the `more` as well, like `actions: "develop,more"`. This will be optimized some day.

The actions can be a combination of known button-names. Here's the current [JavaScript catalog of buttons][actions-source]: 


1. `app-import` to open the install-app dialog
1. `edit` to edit the current item, only makes sense when a `target` is specified
1.  `new` open a dialog to create a new item, requires a `target` or usually a `contentType` to be specified
1. `add` opens a dialog to create a new item just like new, but will add it below the current item in the current view-instance. This only makes sense when templating a list as [content and not as data][template-content-data]
1. `metadata` - special, not supported in the C# API yet - will follow
1. `remove` will remove (not delete) this item from the content-list. This only makes sense when templating a list as [content and not as data][template-content-data]
1. `moveup` will move the current item up one position in the [content list][template-content-data]
1. `movedown` will move the current item down one position in the [content list][template-content-data]
1. `sort` will open the sort dialog of the [content list][template-content-data]
1. `publish` will optionally show the publish-button, but only if the current item is not published.
1. `replace` will open a dialog to replace the current item in the 
[content list][template-content-data] with another item
1. `layout` open the inline-box to change the layout / view of this 
1. `develop` opens the template-source editor
1. `contenttype` opens the config-dialog to manage/change the fields of this content-type
1. `contentitems` opens the table of all items of the current content-type
1. `app` opens the app config dialog
1. `zone` opens the overall config, usually to manage all the apps in this portal (aka Zone)
1. `more` shows the "..." button which rotates to view other toolbar modes. 

### More About the Prefill
Basically this is a .net object which will be serialized to JSON and used to prefill a new item. Usually you'll just create a new, anonymous object like `new { Title = "xyz", Date = ... }`.

TODO: get some examples with prefilling
* a text value
* a page-id
* a related entity (like a category)
* a date

### Floating the Toolbar
This happens automatically, if a surrounding HTML-tag has a class "sc-element". [more][float-toolbar]...

## Notes and Clarifications
### Object and Interfaces
Basically the Edit-Object is of type `ToSic.SexyContent.Edit.InPageEditingSystem.IInPageEditingSystem`. 

### Enforced Parameter Naming
To promote long term API stability, we require all parameters except for the first content-item `target` to be named when used. 

```html
    <!-- this will work -->
    @Edit.Toolbar(target: postItem, actions: "add,edit,more")
    @Edit.Toolbar(postItem, actions: "add")

    <!-- this won't work -->
    @Edit.Toolbar(postItem, "add")

    <!-- this will work -->
    @Edit.Toolbar(actions: "new", contentType: "BlogPost")

    <!-- this won't -->
    @Edit.Toolbar("new", "BlogPost")
```

### Older @Content.Toolbar Syntax Is Deprecated
_Note_: there was an older `@SomeContentItem.Toolbar` syntax and this still works, but we ran into architecture issues, so we decided to place all advanced functions into the `Edit.Toolbar(...)` method. This is the way to go from now on, the old syntax will continue to work but is not recommended any more. 

## Read also
[//]: # "Additional links - often within this documentation, but can also go elsewhere"

* [InstancePurpose][InstancePurpose] - which tells you why the current code is running so you could change the data added
* [CustomizeData][CustomizeData]

## Demo App and further links
[//]: # "Apps which provide sample code using this"

You should find some code examples in this demo App
* [FAQ with Categories](http://2sxc.org/en/apps/app/faq-with-categories-and-6-views)

More links: [Description of the feature on 2sxc docs](http://2sxc.org/en/Docs-Manuals/Feature/feature/2683)

## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in 2sxc 8.4
2. 

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[inner-content]: http://2sxc.org/en/blog/post/designing-articles-with-inner-content-blocks-new-in-8-4-like-modules-inside-modules
[DynamicEntity]: Dynamic-Entity
[actions-source]: https://github.com/2sic/2sxc/blob/master/src/inpage/2sxc._actions.js
[template-content-data]: http://2sxc.org/en/blog/post/12-differences-when-templating-data-instead-of-content
[float-toolbar]: http://2sxc.org/en/Docs-Manuals/Feature/feature/2875

