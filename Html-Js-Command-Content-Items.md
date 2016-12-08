# Html & Js: contentitems Command

## Purpose / Description 
This button opens the admin-dialog with all content-items. It has a (beta) feature which also allows you to add filters (since 2sxc 8.7).

## How to use
Here's a basic example showing a 2sxc-toolbar with a custom code:

```razor
@Edit.Toolbar(toolbar: new { 
    action = "contentitems", 
    contentType= "Tag", 
    filters = new {  ManualWeight = 2 })
```
This shows a button which opens the table with all **Tag** items and filters for ManualWeight = 2. Let's try a more complex setup:

```razor
@Edit.Toolbar(toolbar: new object[] { 
    new { action = "contentitems", 
        contentType= "Tag", 
        filters = new {  ManualWeight = 2 } 
    }, 
    new { action = "contentitems", 
        contentType= "BlogPost", 
        filters = new {Tags = new[] { tag.Tag } } 
    }
}, settings: new { hover="none", show = "always" })

```
This shows 2sxc-toolbar with 2 buttons, one opening tag-management (filtered by ManualWeight), the other opens all BlogPosts filtering by Tag. It also has some settings which disable the hover. 

## Possible filters **beta**
_remember that this is a beta-feature prone to change_

The filters-object is a JS-object with properties. We're still working on the format, but for now it's probably

1. NumberPropertyName: ##
1. StringPropertyName: "..."
1. BoolPropertyName: true
1. EntityPropertyName: ["title1", "title2", ...]
1. IsPublished: true
1. IsMetadata: true

## How it works
todo

## Notes and Clarifications
todo

## Read also

* [commands][commands] 

## Demo App and further links
todo

## History
1. Introduced in 2sxc v08.06
2. Filters introduced in 2sxc v08.08

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[commands]:Html-Js-Commands