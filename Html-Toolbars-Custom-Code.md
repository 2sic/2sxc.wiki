# WIP (work in progress) for 2sxc 08.06.00

# TODO Html: Buttons with Custom Code in a Toolbar

## Purpose / Description
In some cases you want to add buttons to a toolbar, which run custom JavaScript code. 

## How to use
Here's a basic example showing a [2sxc-toolbar][TODO] with a custom code:

```html
<ul class="sc-menu" data-toolbar='{
    "groups": [{ 
        "buttons": [{ 
            "command": { 
                "action": "custom", 
                "customCode": "alert(\"custom button!\")"
            }
        }]
    }]
}'></ul>

```
This shows 2sxc-toolbar with 1 button, calling the [command](JavaScript-Edit-Commands) **custom** and giving it the code **customCode** which will be executed. 

Here's a more extensive example:
```html
<ul class="sc-menu" data-toolbar='{"groups": [
    { "buttons": [
        { 
            "command": { 
                "action": "custom", 
                "customCode": "alert(\"custom button!\")"
            },
            "icon": "icon-sxc-code", 
            "title": "my custom code"
        },{
            "command": {
                "action": "custom", 
                "customCode": "console.log(\"found these settings: \", settings); console.log(\"and this event: \", event); console.log(\"for this manager: \", manager);alert(\"check js console output\"); "
            }, 
            "icon": "icon-sxc-code", 
            "title": "my custom code"
        },
        "layout", 
        "more"
    ]}, {
        "buttons": "layout,more"
    }
]}'></ul>

```

The above example also provides a custom icon, a title and a second button which also knows about the **event** (the click), the **settings** (like the entityId) and the **manager** (the cms).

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