
# @Edit.Toolbar(...) Method in Razor / .net
[//]: # "The title should say if it's an event/method/property, the name, + the Technology like Razor, JavaScript, jQuery"

## Purpose / Description
[//]: # "short description / purpose, 2-3 lines"
Technically the entire Edit-UI is JavaScript based, so all the buttons, events etc. are client side scripts. Writing this JS would be complicated to say the least, so the `Edit.Toolbar(...)` provides the Razor-Template an intelligent, fast way to generate what's necessary. 

## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"

Here's a quick example of using the `Edit` object in a Razor template: 

```html
<h1>
    @Content.Title 
    @Edit.Toolbar(Content)
</h1>
<div>...</div>
```
This example shows the title and will add the standard editing-buttons for the `Content` item.

Here's a different example, how to create an _add new item_ button to create a new BlogPost-item.

```c#
@* this will show an "add" button if the current user is an editor *@
@Edit.Toolbar(actions: "new", contentType: "BlogPost")

@* this will show an "edit and remove" button for the current item *@
@Edit.Toolbar(Content, actions: "edit,remove")

```
As you can see, the `actions: "new"` tells the toolbar to only show this one button, while the `contentType: "BlogPost"` says what content-type this new item should be. 

## How it works
[//]: # "Some explanations on the functionality"
This command is part of the [Edit](Razor-Edit) object and used in Razor templates. It provides a simple API to generate in-page buttons if the current user is an editor. 

It also checks if edit should be enabled (based on security specs) and will then generate some HTML/JavaScript at that location. 

## Common Tasks
Here are a few snippets that you'll typically need, saving you from reading all the docs in common scenarios:

1. `Edit.Toolbar(employee)` creates a default toolbar for the content-item `employee` with all default buttons like edit, change-view, more, etc.
2. `Edit.Toolbar(employee, actions: "edit")` creates a toolbar for the item `employee` but only with the `edit`-button.
3. `Edit.Toolbar(employee, actions: "edit,add,remove")` creates a toolbar with three buttons `edit`, `add`, `remove`
4. `Edit.Toolbar(actions: "new", contentType: "BlogPost")` creates a toolbar with one button, namely `new` which will open a new `BlogPost` form.
4. `Edit.Toolbar(actions: "new", contentType: "BlogPost", prefill: new { Title = "new title" })` creates a toolbar with one button, namely `new` which will open a new `BlogPost` form, and prefills the `Title` field.

TODO TODO MORE SIMPLE EXAMPLES

## Edit.Toolbar API
The `Edit.Toolbar()` has these parameters 

1. `target` a [DynamicEntity][DynamicEntity] content-item, _optional_  
this is a content item which will be affected by the toolbar
2. `actions` string, _optional, must be named_  
this is a comma-separated string overriding the default buttons which the toolbar will create, containing [command names](Html-Js-Commands). 
3. `contentType` string, _optional, must be named_  
this is necessary if you want a _new_ button which would open the dialog to create a new item, and you don't have a target-item which already tells the system what type to use. This allows you to create a button for a new "Category" and another button for a new "BlogPost" etc.
4. `prefill` object, _optional, must be named_  
allows a _new_ dialog to receive values as a prefill, for example to already specify a date, title, category, etc.
1. `toolbar` object, _optional, must be named_ (v08.06+)  
a full toolbar configuration object - see the [JS documentation for Toolbar](Html-Toolbars-and-Buttons). If you use this, you cannot also specify _actions_, _contentType_ or _prefill_ as those would want to configure the same information. 
1. `settings` object, _optional, must be named_ (v08.06+)  
the settings used by a toolbar like alignment - see the [JS documentation for settings](Html-Js-Toolbar-Settings)

## The Toolbar Actions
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

## More About the Prefill
Basically this is a .net object which will be serialized to JSON and used to prefill a new item. Usually you'll just create a new, anonymous object like `new { Title = "xyz", Date = ... }`.

example
```cs
@Edit.Toolbar(actions: "new", 
  contentType: "${10:BlogPost}", 
  prefill: new { Title = "Hello", Color = "red" } )
```

TODO: get more examples with prefilling
* a page-id
* a related entity (like a category)
* a date

### Limitations in Prefil as of 08.05
* adding multiple related entities in the same field (like prefilling multiple categories) isn't supported yet

## Styling the Toolbar
As of now there are only limited stying functions: 
### Floating the Toolbar
This happens automatically, if a surrounding HTML-tag has a class "sc-element". [more...][float-toolbar]

## What Really Happens with the toolbar
As previously noted, the toolbar actually puts some html/js into the page, which the javascript [$2sxc][$2sxc] object will pick up and work with. Quite a lot happens on the client, and that will be documented some other day. Here just the short version:

1. js runs, picks up Toolbars
2. jc reviews DOM to see what context it's in (either the module-instance or an inner-content)
3. js generates buttons
4. if a button is clicked, an action-manager then executes the correct action on the correct item 

## Notes and Clarifications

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

* todo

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
[$2sxc]: JavaScript-$2sxc