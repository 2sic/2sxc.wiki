# What is a Dynamic Entity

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

## What Dynamic Entity really does - and how...
Technically the dynamic entity object is like a read-helper for the more complex [EAV Entity-object][link-entity-code]. So actually the _dynamic entity_ object will keep a reference to the underlying read-only `IEntity` item on a property `Entity`, and whenever your code accesses a property, the dynamic entity will either generate it (like with the `Toolbar` or query it from the underlying `IEntity` object.

The main things that the _dynamic entity_ does for you, are

1. Give you a nice, short syntax to access a property - so `Content.FirstName` instead of `Object.Attributes["FirstName"]["en"]` which would be necessary using the more advanced `iEntity` object
2. Ensure that the language used in retrieving a value is the current user language
3. Give conveniant access to related information like the `Presentation` object
4. Automatically handle some data-not-found errors
5. Automatically do conversions, like convert related entities (like `.Children`) into dynamic objects to make your code more consistant  

## System Properties of a Dynamic Entity

### Properties on dynamic entities

1. **EntityId** - the internal id-number of this content item
1. **EntityGuid** - the internal guid of this content item
1. **EntityTitle** - the title of this item - automatically returns the value of the field which is marked as title on this content-type. In rare cases this can be null.
1. **EntityType** - the type name like _Person_
1. **IsPublished** - true/false if this item is currently published
1. **Modified** - the date when this content item was last modified
1. **Presentation** - return the content-item with presentation-settings for this item.  
_note:_ this property only exists, if the dynamic entity is a content-entity inside a template, which also has presentation items for each content-item.
1. Toolbar (deprecated) - the old way of adding a toolbar.  
_note:_ you should use `Edit.TagToolbar(...)` or  `Edit.Toolbar(...)` instead, which is the recommended way to create toolbars since 2sxc 8.
1. **_AnyProperty_** any normal property of the content-item can be accessd directly. It's correctly .net typed (string, etc.)

The following Methods exist on all dynamic entities

1. **GetDraft()** - would get the draft item, if this is a content-item which is published, and has a draft. returns `null` if no draft item exists
2. **GetPublished()** - would get the published item, if this is a content-item which is draft, and has a published. returns `null` if no published item exists
3. **GetParents()** - get a list of all items which point to this one, so it's the opposite relationship of going to the _.Authors_ or similar properties.
4. **GetParents(type = null, field = null)** - the get parents has two optional parameters, the type-name and field-name. The type-name is the type of parent you're looking for. Say that both Books point to Pepople on a field _Authors_ and so do other _People_ on a field _Spouse_. By limiting Parents to type _Book_ it will only get these. Same for the field-name. If Books point to _People_ through _Authors_ and _Illustrators_, but we only want _Authors_, we add the fieldname "Authors" to GetParents.
5. **Render()** - will render HTML for the current item, if there is a configuration for this. Almost always returns a simple HTML-comment, unless used as inner-content (something added in 2sxc 8.2 or 8.3)

## Working with unpublished/draft items
todo: write something about how-to-check if published/unpublished, navigating it, etc. - or link to such a page

## Appendix
The following properties/methods exist, but shouldn't be used. They are documented here so that you know that they are not meant for public use:

* TryGetMember(...) - implementation of the .net Expando Object
* ~~Configuration~~ - old & deprecated functionality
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