# Edit / @Edit Object in Razor / .net

## Purpose / Description

Technically the entire Edit-UI is JavaScript based, so all the buttons, events etc. are client side scripts. Writing this JS would be complicated to say the least, so the `Edit` object provides the Razor-Template an intelligent, fast way to generate what's necessary.

## How to use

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
1. allows you to enable editing even if it's not available by default, using [`Edit.Enable`](razor-edit.enable)

## Notes and Clarifications

...

## Read also

...

## Demo App and further links

You should find some code examples in this demo App
* [Blog App](http://2sxc.org/en/apps/app/dnn-blog-app-for-dnn-dotnetnuke)

## History

1. Introduced in 2sxc 8.4
1. Enhanced with [Enable](razor-edit.enable) in 9.30

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[inner-content]: http://2sxc.org/en/blog/post/designing-articles-with-inner-content-blocks-new-in-8-4-like-modules-inside-modules
[DynamicEntity]: Dynamic-Entity
[actions-source]: https://github.com/2sic/2sxc/blob/master/src/inpage/2sxc._actions.js
[template-content-data]: http://2sxc.org/en/blog/post/12-differences-when-templating-data-instead-of-content
[float-toolbar]: http://2sxc.org/en/Docs-Manuals/Feature/feature/2875

