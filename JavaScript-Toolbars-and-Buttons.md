# work in progress for 2sxc 08.06.00 beta

[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# JavaScript: Toolbars and Buttons
[//]: # "The title should say if it's an event/method/property, the name, + the Technology like Razor, JavaScript, jQuery"

## Purpose / Description
[//]: # "short description / purpose, 2-3 lines"
When a user is logged on and has edit permissions, he should see buttons to edit his content or perform other actions. This is all done in HTML / JavaScript.

## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"

The most common use-case is actually to provide some HTML, which the JavaScript will pick up automatically and convert into a menu: 





stuff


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

Commands are standalone, but a toolbar can show many buttons for this. The full syntax for a button would be:

```javascript

    // the object as used internally
    var newButton = {
        command: {
            action: "new",
            contentType: "BlogPost"
        },
        // all this is optional
        icon: "icon-sxc-plus",      // if missing, is auto-retrieved
        classes: "",                // for additional decoration of the  <a> tag
        title: "this is a button",  // a text which will also be checked for translation
        dynamicClasses: undefined,  // could be a function that adds more classes
        showCondition: true         // true by default
    }

    // and a shorthand (which internally will be expanded to the above)
    var newButtonQuick = {
        action: "new",
        contentType: "BlogPost"
    }

```

now many buttons can be combined into an array of buttons

```javascript
    var buttons = [
        {
            action: "new",
            contentType: "BlogPost"
        },{
            action: "edit",
            useModuleList: true,
            sortOrder: 2
        },{
            action: "add",
            useModuleList: true,
            sortOrder: 2
        }
    ]

    // or the most compact form
    var buttonsShort = [
        action: "new,edit,add",
        defaults: {
            contentType: "BlogPost",
            useModuleList: true,
            sortOrder: 2
        }
    ]

```


```html

```

```c#
    // Some Code

```
Short explanation for the code

```javascript
    // maybe more code

```
More explanations 

## How it works
[//]: # "Some explanations on the functionality"
...

## Notes and Clarifications
[//]: # "just add your special cases etc. here"
...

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

1. Introduced in 2sxc ??.??
2. 

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[CustomizeData]:(Razor-SexyContentWebPage.CustomizeData)
[InstancePurpose]:(Razor-SexyContentWebPage.InstancePurpose)
[CustomizeSearch]:(Razor-SexyContentWebPage.CustomizeSearch)