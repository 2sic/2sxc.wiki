[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# Edit / @Edit Object in Razor / .net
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
1. Creates a Toolbar with `Edit.Toolbar(...)` - read about it on [Razor Edit.Toolbar](Razor-Edit.Toolbar).
    1. with  a content-item + optional specs as to which buttons
    2. without a content-item, but then needs to know what it's targeting (like the content-type)
1. Or creates Context-Information for other edit-functionality with `Edit.ContextAttributes(...)` (this is advanced, and currently only needed for [inner-content][inner-content]) - read about it on [Razor Edit.ContextAttributes](Razor-Edit.ContextAttributes)
1. create any attribute on the condition that the user may edit the page, using `Edit.Attribute(name, string|object)` for use in things like `<div class="..." @Edit.Attribute("data-enable-edit", "true") >...</div>`

## Notes and Clarifications
### Object and Interfaces
The Edit-Object is of type `ToSic.SexyContent.Edit.InPageEditingSystem.IInPageEditingSystem`. 

## Read also
[//]: # "Additional links - often within this documentation, but can also go elsewhere"

...

## Demo App and further links
[//]: # "Apps which provide sample code using this"

You should find some code examples in this demo App
* [Blog App](http://2sxc.org/en/apps/app/dnn-blog-app-for-dnn-dotnetnuke)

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

