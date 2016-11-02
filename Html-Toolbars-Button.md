# WIP (work in progress) for 2sxc 08.06.00

# HTML: Toolbar Button Definition

## Purpose / Description
When you create custom buttons in a floating toolbar, you can customize quite a bit, like the icon and more. This is explained here. 

## How to use
A short example of a slightly customized button definition:

```javascript
var btns = [{
        command: { 
            action: "new",
            contentType: "Category"
        },
        title: "create Category"
    }, {
        command: { 
            action: "new",
            contentType: "Author"
        },
        title: "create Author"
    }];
```
This simple example shows two **new** buttons creating different kinds of things, and we customized the label so the mouse-over would tell the editor which button is which. 

Let's get a bit more sophisticated 

```javascript
var btn = {
    command: { 
        // some command here
    },
    icon: "con-sxc-code", 
    title: "this is my special button", 
    classes: "redButton",
}
```
The above example shows all than can currently be configured one a button. 

## How it works
Buttons are used in toolbars all the time, and before they are rendered, the must be fully configured/expanded, as shown in the larger example. Internally the button is built with whatever is given, and anything not defined yet is automatically filled with the defaults. The defaults are taken from the [commands definitions][actionsjs]. 

Here's how the _get defaults_ works: 

1. if all that is knows about a button is the name like `var btn = "new"`, then it gets **all** the configuration from the defaults
1. if some properties are known, like `var btn = { command: {action: "new"}, icon: "myicon" }`, then only the missing properties are taken from the defaults.

Note that retrieving defaults requires the button to know which command it's for, so the name of the command is essential. 

## The Properties explained

1. **command** the internal command which will be called, should contain both the name and the parameters like `{ action: "new", contentType: "BlogPost"}`
1. **icon** a css class giving the button the icon. It can be one of the icons 2sxc provides, or it can be your own - just be sure to include a CSS & font which resolves the icon
1. **title** a text which is shown on mouse-over. Note that 2sxc will try to run it through the translator, so you can also use placeholders like `Toolbar.Metadata`
1. **classes** comma separated list of class-names like `makeRed,glowHover`  

## Demo App and further links (TODO)
[//]: # "Apps which provide sample code using this"

You should find some code examples in this demo App
* 

## History

1. Introduced in 2sxc 08.06
2. 

[//]: # "The following lines are a list of links used in this page, referenced from above"
[actionsjs]: https://github.com/2sic/2sxc/blob/master/src/inpage/actions/2sxc._actions.js