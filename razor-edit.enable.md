# @Edit.Enable(...) Method in Razor / .net

## Purpose / Description

Editing or adding data to a 2sxc app requires the UI to have some JS, CSS and context information. This is only loaded/included for editors/admin/super-users, and not available for users with limited permissions.

If you want to enable this for more restricted users - for example when you want to use the 2sxc-form to let users add data - this must be enabled. That's what `Edit.Enable(...)` is for.

## How to use

This example shows how you enable the UI, which will allow public users to create data: 

```html
<div class="app-blog-text sc-content-block-list" @Edit.ContextAttributes(post, field: "DesignedContent")>
    @Edit.Enable(...) TODO
</div>
```

This example ensures that

1. basic JS for editing are loaded, allowing you to then run javascript commands like `$2sxc(...).run(...)`
1. additional JS is loaded, enabling the standard form dialogs to open
1. the html contains context-information about the app, so that the dialogs actually work

## Usage Notes

Here are a few things you must know to get this to work:

1. permissions
1. what is context
1. Edit.Enable uses [named parameters](convention-named-parameters), so you always have to use the `api: true` syntax


## How it works
[//]: # "Some explanations on the functionality"
The `Edit.ContextAttributes(...)` is always used inside an HTML-tag and will add some attributes with JSON. Any buttons or actions inside that tag will then find this information, and assume that it is has precendence over the global information. 

## Using ContextAttributes
These context-attributes enhance an HTML-tag, so that buttons inside that tag can be in a different context than the original context. 

Here's a common example: imagine you have a 2sxc-instance (a module showing 2sxc-data) and all the buttons there know the App-ID, the Zone, the Content-Type etc. Inside this module, you can have multiple items but they all still work well in the original context (all items are in the same app, so an edit-dialog will also know the AppId). 

## The parameters

1. `target` required  
    the content-item for which the new context should be. this item usually has a field (see the next property) which has [inner-content][inner-content]
1. `field` string  
    the field of this content-item, which contains the inner-content-items 
1. `contentType` string  
    this should not be used yet, it's for a future feature

## Notes and Clarifications

### Enforced Parameter Naming
To promote long term API stability, we require all parameters except for the first content-item `target` to be named when used - see [convention](convention-named-parameters).

```html
<!-- this will work -->
@Edit.ContextAttributes(target: postItem, field: "InnerContent")

<!-- this won't work -->
@Edit.ContextAttributes(postItem, "InnerContent")
```

## Read also
[//]: # "Additional links - often within this documentation, but can also go elsewhere"

* [About Inner Content][inner-content] 

## Demo App and further links
[//]: # "Apps which provide sample code using this"

You should find some code examples in this demo App
* [Blog App](http://2sxc.org/en/apps/app/dnn-blog-app-for-dnn-dotnetnuke)


## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in 2sxc 8.4

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[inner-content]: http://2sxc.org/en/blog/post/designing-articles-with-inner-content-blocks-new-in-8-4-like-modules-inside-modules
[DynamicEntity]: Dynamic-Entity
[actions-source]: https://github.com/2sic/2sxc/blob/master/src/inpage/2sxc._actions.js
[template-content-data]: http://2sxc.org/en/blog/post/12-differences-when-templating-data-instead-of-content
