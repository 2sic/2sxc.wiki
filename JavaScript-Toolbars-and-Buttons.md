# WIP (work in progress) for 2sxc 08.06.00

# JS: Toolbars and Buttons

## Purpose / Description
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

So this is really it. There are only two commands you must know:

1. `...getButton(...)`
2. `...getToolbar(...)`

The rest of the magic lies in the configuration objects which you pass into these buttons. So let's continue with that.

## A Deeper Look Inside the System

The following terms help you understand what we're doing:

1. 2sxc has many [commands](JavaScript-Commands) like `new`, `edit` etc. which you can **run** with parameters like:  
`command = { action: 'new', contentType: 'BlogPost'};`
3. a **button** will run such a command when clicked, but for it to work, the button must have the command ready, including the necessary parameters. In JavaScript a button is defined like:   
`btn = { command: { action: "...", ...}, icon: "...", ... };`  
and will later be converted to HTML like  
`<a onclick='$2sxc(this).manage.run({"action": "new", "contentType": "Dummy"})'>new</a>`
4. a **button group** is an array of buttons, plus some shared specs like  
`group = { buttons: [ { command: ...}, { }, { }], defaults: {...}, ... };`  
this will later be converted to a list of `<li>` nodes containing buttons
5. a **toolbar** contains an array of _button groups_ and again some shared specs / defaults, like    
`toolbar = { groups: [ ... ], defaults: ...};`  
which will also be converted to the list of `<li>` nodes, but shows only one group at a time until the user presses a `more` button

The full object tree of a toolbar is fairly sophisticated, and in most cases you can use shorthands which will be expanded internally before use. So you'll write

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

Note also that the button is often passed around as plain text/html, which is why it can't rely on hidden variables to keep track of anything. This is why the `onclick` is so verbose, like `onclick="$2sxc(4030).manage.run({"action": "edit", "entityId": 42 })`. This is to ensure it always survives the text-round-trip. 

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


## Commands
Read about [commands][commands] here. It also includes a full list of currently available commands. 


## Custom Buttons with Custom Commands
You can easily create custom buttons with custom icons, parameters and even custom scripts. It's not well documented yet, but it's best to just look through the tutorial app below. It's also explained more in the [Html Custom Code][custom-button] 


## Demo App and further links
You should find some code examples in this demo App

* [JS Manage / Toolbar API Tutorial App][jsapp]

## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in 2sxc v01.00
2. Public API since 2sxc v08.06

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[commands]:(JavaScript-Commands)
[jsapp]:http://2sxc.org/en/apps/app/tutorial-for-the-javascript-apis-and-custom-toolbars
[custom-button]:(Html-Toolbars-Custom-Code)