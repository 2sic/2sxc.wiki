# WIP (work in progress) for 2sxc 08.06.00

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

The most common use-case is actually to provide some HTML, which the JavaScript will pick up automatically and convert into a menu. You can read more about this in [Html Toolbars and Buttons](Html-Toolbars-and-Buttons). 

You can also generate the html as needed - for example when working with a javascript template in AngularJS, React, Ember etc. Here's a small example:

```javascript
var btnHtml = $2sxc(740).manage.getButton({
    action: "new",
    contentType: "BlogPost"
});

var toolbarHtml = $2sxc(740).manage.getToolbar({
    action: "new,edit,add",
    entityId: 203
});
```

## A Deeper Look Inside the System

The following terms help you understand what we're doing:

1. 2sxc has many [actions](JavaScript-Edit-Actions), which are these terms like `new`, `edit` etc. and can be run using a command.
2. a [command](JavaScript-Edit-Commands) is an order to execute an action with the necessary parameters like  
`command = { action: 'new', contentType: 'BlogPost'};`
3. a **button** will run such a command when clicked, but for it to work, the button must have the command ready, including the necessary parameters. Technically a button is like  
`btn = { command: { action: "...", ...}, icon: "...", ... };`
4. a **button group** is basically an array of buttons, plus some shared specs like  
`group = [ { command: ...}, { command: ...}, { }, { }];`
5. a **toolbar** is technically a list of _button groups_ and again some shared specs / defaults, like  
`toolbar = { groups: [ ... ], defaults: ...};`

The real object tree of a toolbar is fairly sophisticated, and in most cases you can use shorthands which will be expanded internally before use. So you'll write

```javascript
// this is what you would normally write
var toolbar = { 
    action: "new,edit,sort", 
    contentType: "BlogPost", 
    useModuleList: true,
    sortOrder: 2 
};

// which internally expands to this:
var toolbar = {
    groups: [{
        buttons: [{
            title: "Toolbar.New",
            command: {
                action: "new",
                contentType: "BlogPost"
            },
            icon: "icon-sxc-plus",
            addCondition: true,
            // more stuff here
        },{
            title: "Toolbar.Edit",
            command: {
                action: "edit",
                useModuleList: true,
                sortOrder: 2
            },
            icon: "icon-sxc-pencil",
            addCondition: true,
            // more stuff here
        }, {
            // etc.
        }]
    }]
}
```
In most cases you just care about the shorthand. But in advanced cases where you really want to affect the behaviour, you may go want to go deeper. 

## Buttons and Button Configuration
Buttons are of html, basically a `<a click="...">[some-icon]</a>`. When the button is created, it must already know what it's for, which is why the command must be prepared when the button is created. 

Note also that the button is often passed around as plain text/html, which is why it can't rely on hidden variables to keep track of anything. This is why the `onclick` is so verbose, like `onclick="$2sxc(4030).manage.run({"action": "edit", "enityId": 42 })`. This is to ensure it always survives the text-round-trip. 

This is the **full** object-structure which the button generator `getButton(...)` understands:

```javascript
// full version
var btn = {
    title: "some title - ideally from translation table",
    icon: "some icon like icon-sxc-bomb",
    command: {
        action: "some action name like new",
        moreParamsAsNeeded: "..."
    },
    showCondition: someValueOr function(itemSettings) {
        return true;
    },
    classes: "btn-xyz my-class",
    dynamicClasses: function(itemSettings) {
        if( (new Date()).getDay() === 1 )
            return "color-monday";
    }
};

// typically more compact edition (will be expanded at runtime)
var btn2 = {
    title: "my button!",
    icon: "icon-sxc-list",
    action: "layout"
};

// or the totally compact edition
var btn3 = "layout";
```

In case you're wondering where the remaining settings come from: depending on where the button is, it will pick up more information from its surroundings (like if it's in a toolbar, then the toolbar usually knows more about the item it should change), and otherwise it gets the settings (like icon, title, etc.) from the [action](JavaScript-Edit-Actions). 

## Button group

todo...

```javascript
var group = {
    name: "...",
    buttons: "...",
    defaults: {
        // ...
    }
};

var group2 = {
    buttons: [
        {
             action: "new"
        },
        {
            action: "edit",
            icon: "icon-sxc-bomb"
        },
        "button3",
        {
            title: "hello there",
            command: {
                action: "new",
            }
        }
    ],
    defaults: {
        // todo
    }
}
```


## Toolbar and Toolbar Configuration

The toolbar can be defined very precisely, but in most cases you will opt for a short format which is expanded internally. Let's look at it:

```javascript
// very compact version
var tb1 = { 
    action: "new,edit,moveup", 
    contentType: "BlogPost", 
    entityId: 17
};

// array version 
var tb2 = [{ button1 }, { button2 }]

// very expanded edition
var tb2 = {
    groups: [
        {
            name: "group 1",
            buttons: "new,edit,more"
        },
        {
            name: "group 2",
            buttons: "moveup,movedown,more"
        }
    ],
    defaults: {
        contentType: "BlogPost",
        //...
    }
};

```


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

    // or the most compact form WRONG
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