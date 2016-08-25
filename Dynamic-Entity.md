## What is a Dynamic Entity
Whenever you create a content-type - like _Person_ - and want to work with the data in your C# Razor templates, you'll be working with a _Dynamic Entity_. The main code for this is the [DynamicEntity.cs][link-main-code] and also the [Entity.cs][link-entity-code].

## Code example using a Dynamic Entity
We'll assume we have a _Content Type_ called *Book* with the following properties:
* Title (text, 1-line)
* Teaser (text, multi-line)
* Description (text, html)
* ReleaseDate (date)
* Author (entity - another content item)

Here's a code example in a C# Razor template:

```html
<!--
  The default variable for the current item is Content, we'll just use another name for this sample
  note that .Title is automatically provided, because the content-type has the property title. 
-->
<h1>@Content.Title</h1>
<div>@Content.Description</div>
<div>Author: @Content.Author[0].FullName</div>
```
So basically all properties of this book can be shown using `[Object].[PropertyName]` - for example `Content.ReleaseDate`.

## System Properties of a Dynamic Entity

The following stable properties exist on all dynamic entities:

1. **EntityId** - the internal id-number of this content item
2. **EntityGuid** - the internal guid of this content item
3. **EntityTitle** - the title of this item - automatically returns the value of the field which is marked as title on this content-type. In rare cases this can be null.
4. **Toolbar** - will generate the default toolbar for this content-item. For more control you should use `Edit.Toolbar(...)` instead, which is the recommended way in the future anyhow
6. **IsPublished** - true/false if this item is currently published
7. **EntityType** - the type name like _Person_
8. **Modified** - the date when this content item was last modified

The following stable properties exist on _some_ dynamic entities

1. **Presentation** - this property only exists, if the dynamic entity is a content-entity inside a template, which also has presentation items for each content-item. 

The following Methods exist on all dynamic entities

1. **GetDraft()** - would get the draft item, if this is a content-item which is published, and has a draft
2. **GetPublished()** - would get the published item, if this is a content-item which is draft, and has a published
3. **Render()** - will render HTML for the current item, if there is a configuration for this. Almost always returns a simple HTML-comment, unless used as inner-content (something added in 2sxc 8.2 or 8.3)

## Working with unpublished/draft items
todo: write something about how-to-check if published/unpublished, navigating it, etc. - or link to such a page

## Appendix
The following properties/methods exist, but shouldn't be used. They are documented here so that you know that they are not meant for public use:

* TryGetMember(...) - implementation of the Expando Object
* Configuration - deprecated functionality
* Entity - internal reference to the underlying real entity-object
* DynamicEntity(...) - constructor for the object
* GetEntityValue(...) - internal helper method

The following properties _don't exist_ yet - but would make sense (but needs extra conceptual work...)

1. Created - the created date
2. Author - the person who created this item
3. Owner - the current owner of the item, usually the author
4. Permissions - permissions of the current item (if any are defined)

[link-main-code]:https://github.com/2sic/2sxc/blob/master/SexyContent/DynamicEntity.cs
[link-entity-code]:https://github.com/2sic/eav-server/blob/master/ToSic.Eav.Core/Entity.cs