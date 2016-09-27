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

```html
<h1>
    Content.Title 
    @Edit.Toolbar(Content)
</h1>
<div>...</div>
```
This example shows the title and will add the standard editing-buttons for the `Content` item.

Here's an [inner-content][inner-content] example: 
```html
<div class="app-blog-text sc-content-block-list" @Edit.ContextAttributes(post, field: "DesignedContent")>
    @foreach(var cb in @post.DesignedContent) {
        @cb.Render();
    }
</div>
```
In this example, the Edit.ContextAttributes will add some attributes with JSON, which will help the toolbars _inside_ that loop to correctly edit those items, and not the main item around it. 


## How it works
[//]: # "Some explanations on the functionality"
The `Edit`-object is always available in all Razor-templates and either...

1. Tells you if it's edit-mode or not: `Edit.Enabled`
1. Creates a Toolbar with `Edit.Toolbar(...)`
    1. with  a content-item + optional specs as to which buttons
    2. without a content-item, but then needs to know what it's targeting (like the content-type)
2. Or creates Context-Information for other edit-functionality with `Edit.ContextAttributes(...)` (this is advanced, and currently only needed for [inner-content][inner-content])

## Working with Toolbars
Read more on [Razor Edit.Toolbar](Razor-Edit.Toolbar).



## Using ContextAttributes
These context-attributes enhance an HTML-tag, so that buttons inside that tag can be in a different context than the original context. 

Here's a common example: imagine you have a 2sxc-instance (a module showing 2sxc-data) and all the buttons there know the App-ID, the Zone, the Content-Type etc. Inside this module, you can have multiple items but they all still work well in the original context (all items are in the same app, so an edit-dialog will also know the AppId). 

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

