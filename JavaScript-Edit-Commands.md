# work in progress for 2sxc 08.06.00 beta

[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# JavaScript: Edit Commands
[//]: # "The title should say if it's an event/method/property, the name, + the Technology like Razor, JavaScript, jQuery"

## Purpose / Description
[//]: # "short description / purpose, 2-3 lines"
Whenever you press a button in the edit-ui, a edit-command is handled by the javascript layer. These commands  are things like

* `edit` an item on the screen
* open the `layout`-picker dialog for a content-block

To keep things simple, these commands all have the convention of using a **short command name** like `new`, some **parameters** like `entityId` which differ for each command and usually some context like _this is happening in the module 7503_.   

## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"

In most cases you don't have to even think about this, because the hover-buttons will automatically call the command as needed. But there are cases where you may want to do so yourself - for example with very custom buttons or if you want to automate something. Here's an example:

```javascript
// the function which does this
function openLayout(moduleId){
    var command = {
        action: "layout"
    }
    $2sxc(moduleId).manage.run(command);
}

// the jquery call to do this on-load
$(function() {
    openLayoutOnPageLoad(740);
})
```

might seem far fetched, and it probably is. How about a custom button just because you don't like the floating buttons:

```html
<a onclick="$2sxc(this).manage.run({ action: 'layout' }, event)">
    change layout
</a>
```
This last example gets the $2sxc-controller related to the `<a>` tag (giving it a context so it knows what module-id, etc.) and executes the command. 

## A Command Before It Is Executed
Every action in the UI is a command, and for it to run, it must know a few things, like

```javascript
    var newCommand = {
        action: "new", 
        contentType: "BlogPost"
    }

    var editItemCommand = {
        action: "edit",
        entityId: 760
    }

    var editSlot7Command = {
        action: "edit",
        useModuleList: true,
        sortOrder: 7
    }
```

## All possible Commands

A command is always a call to start an action. So to know what's possible, read about it on [JavaScript Edit Actions](JavaScript-Edit-Actions).


## Notes and Clarifications
[//]: # "just add your special cases etc. here"
...

## Read also
[//]: # "Additional links - often within this documentation, but can also go elsewhere"

* ...

## Demo App and further links
[//]: # "Apps which provide sample code using this"

You should find some code examples in this demo App
* ...

...More links: [Description of the feature on 2sxc docs](http://2sxc.org/en/Docs-Manuals/Feature/feature/2683)

## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in 2sxc 01.00
2. Opened to use in template in 2sxc 06.00
3. Majorly enhanced in 2sxc 08.06

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[actionsjs]: https://github.com/2sic/2sxc/blob/master/src/inpage/actions/2sxc._actions.js
