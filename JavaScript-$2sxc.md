[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# JavaScript: The $2sxc object
[//]: # "The title should say if it's an event/method/property, the name, + the Technology like Razor, JavaScript, jQuery"

## Purpose / Description
[//]: # "short description / purpose, 2-3 lines"
The $2sxc-object is the core JavaScript object helping you to access data of your view or WebAPIs of your 2sxc-App. 

You (mainly) need this, if you need the view-data as an asyc-JS call. 
So if your JS in your view only manipulates the DOM or stuff already in the HTML, you usually don't need this. 
One exception is if your script wants to interact with the edit-mode, then you also need $2sxc.

## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"

Always follow these three steps

1. *add a script-tag* to include the 2sxc.api.min.js - usually  
`<script type="text/javascript" src="/DesktopModules/ToSIC_SexyContent/Js/2sxc.api.min.js" data-enableoptimizations="true"></script>`
2. *call the `$2sxc(...)` constructor* to get a sxc-controller for your module (as each module on the page will have an own $2sxc controller)
3. *access the API-commands* of the sxc-controller

Here's a simple example of a template-file:

```HTML
<script src="/DesktopModules/ToSIC_SexyContent/Js/2sxc.api.min.js" 
    type="text/javascript" data-enableoptimizations="true">
</script>
<script>
    $(function () {
        var modId = 17;
        var sxc = $2sxc(modId);
        alert("edit mode: " + sxc.isEditMode());
    })
</script>
```

The code above shows
1. how to include the api-file in the best way, [minified and optimized][asset-optimization] (so it will be picked up by the client-dependency framework)
2. how the sxc-object is resolved
3. how to ask if we're in edit-mode

What's missing is that the moduleId is usually dynamic, so you can't hardwire it into your JS code. 
To solve this, there are a few different ways to get the right moduleID, explained in the section Initialization [todo].

## Important Features explained

### Including the $2sxc API JavaScript File
Basically each template that needs the file should include it, to be sure it's always there when needed. 
If done incorrectly, this won't cause problems, because various features ensure you're safe:

1. if the file is included multiple times, it will only execute once
2. if the file is included [minified][asset-optimization] and unminified, it too will only be executed once
3. if you need to debug the JS for whatever reason with [F12 in the browser][F12] a sourcemap is included
4. for more advanced debuging, just include the unminified version

Note that the entire code is packed in an IIFE, so the only global variable created is the `$2sxc`.

### Everything is Cached
We optimized for just about every thinkable situation, so the $2sxc will build a controller-object for a module, 
but following calls to it will use the cached information. Example:

```javascript

var sxc = $2sxc(42); // initial call, will build controller for Module 42
var sxc2 = $2sxc(42); // second call, will use cached controller
var sxc3 = $2sxc(domNodeInsideTheModule42); // another call, will also used cached controller

```

### Metadata Needed by $2sxc to Work
The $2sxc object needs a few pieces of information to work properly, which are stored in a JSON in the HTML. 
So the Module-DIV-Tag is actually enhanced with additional pieces of information. 
This structure is open and easy to read, but the structure can change from time to time, 
so don't read/rely on that JSON, use the $2sxc to access any information. 

There are even situations where additional metadata in inserted into the HTML rendered by your template. This has to do with inner-content (see next section) and the same "don't rely on the JSON" applies. 

### Module-Instances and Content-Blocks
This is a very advanced topic, so if you're new - just skip this. Also if you use content-blocks you don't need to understand this, it's just included for completeness. 

A 2sxc-module can contain many [2sxc-content-blocks since version 8.4][content-blocks] because an item could have independent, inner content-blocks. Because of this, the controller may need an additional parameter, so instead of `$2sxc(moduleId)` it can also use `$2sxc(moduleId, contentBlockId)`. 

As mentioned above, you never need to work with this, it's included for completeness. Since the now recommended method to initialized $2sxc is not with the moduleId but with a DOM-node, that call will automatically resolve everything correctly. 
 

## Initialization of the $2sxc(...)
Basically there are three initializers:

1. `$2sxc(DomNode)` - recommended
2. `$2sxc(moduleId)` - oldest way, very common
3. `$2sxc(moduleId, contentBlockId)` - a special version for ]internal use only](#Module-Instances-and-Content-Blocks)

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
[F12]: http://2sxc.org/en/blog/post/debugging-javascript-errors-with-a-modern-browser-and-f12-(200)
[asset-optimization]: http://2sxc.org/en/Docs-Manuals/CSS-and-JS
[content-blocks]: http://2sxc.org/en/blog/post/designing-articles-with-inner-content-blocks-new-in-8-4-like-modules-inside-modules


[CustomizeData]:(Razor-SexyContentWebPage.CustomizeData)
[InstancePurpose]:(Razor-SexyContentWebPage.InstancePurpose)
[CustomizeSearch]:(Razor-SexyContentWebPage.CustomizeSearch)