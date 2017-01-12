# JS: The $2sxc Controller

## Purpose / Description
The $2sxc-object is the core JavaScript object helping you to access data of your view or WebAPIs of your 2sxc-App. 

You need this in advanced use cases. _otherwise you don't need this_. Such advanced cases are:

1. When you want to use view-data as an asyc-JS call
1. if you wish to work with WebAPI REST calls 
1. if you want more control over the edit-experience with custom buttons etc. 
 

## How to use

1. *add a script-tag* to include the 2sxc.api.min.js 
_note 1: in edit-mode this happens automatically_  
_note 2: always use lower-case paths and the minified version_
2. *call the `$2sxc(...)` constructor* to get a sxc-controller for your module (as each module on the page will have an own $2sxc controller)
3. *work with the API* of the sxc-controller

Here's a simple example of a template-file:

```HTML
<script type="text/javascript" src="/desktopmodules/tosic_sexycontent/js/2sxc.api.min.js" 
    data-enableoptimizations="true"></script>
<script>
    $(function () {
        var modId = 17;
        var sxc = $2sxc(modId);
        alert("edit mode: " + sxc.isEditMode());
    });
</script>
```

The code above shows

1. how to include the api-file in the best way, [minified and optimized][asset-optimization] (so it will be picked up by the client-dependency framework)
2. how the sxc-object is resolved
3. how to ask if we're in edit-mode

The moduleId is usually dynamic, so you can't hardwire it with `var modId = 17` into your JS code. This is explained in the next section _Initialization_.



## Initialization of the $2sxc for a Module
We have three initializers:

1. `$2sxc(DomNode)` - recommended
2. `$2sxc(moduleId)` - oldest way, very common
3. ~~`$2sxc(moduleId, contentBlockId)`~~ - a special version for [internal use only](#module-instances-and-content-blocks)

### The Recommended HTML/DOM-Node Initializer
We recommend the *DOM-Node syntax*, because in that mode $2sxc will go up through the DOM-tree and find the module it's in (or the content-block), and auto-configure itself. What's nice about this is that this method works without any server-side support (which you need for the other methods). Here's a simple example: 

```html
<a onclick='$2sxc(this).manage.run("layout")'>layout</a>
```
In the above example, the dom-node is given by the current click, which puts the current `<a>` node in the `this` object.

Here's a JS example 

```javascript
var x = $(".myApp");    // get ANY dom element inside this 2sxc app 
var sxc1 = $2sxc(x);    // use it

// the same thing in 1 line
var sxc2 = $2sxc($("#SomeNodeInThePage"));
```

Note that the simple example above assumes that there is only one item on the page, but there can often be more. So you'll usually need to do something like this

```javascript
// note that we cannot work before the page-onready. 
// so our code is in a $(our-code);
$(function(){
    $("some-jquery-selector").each(function(index, element){
        var sxc = $2sxc(element);
        // now do something...
    });
});

```

### The Classic ModuleId method
In this method, you need to get the ModuleId from somewhere, usually provided by the server-side template. In a Token-Template you would use `[Module:ModuleId]` and in a Razor-Template it's `@Dnn.Module.ModuleID` (large "ID"). 

The previous code in Tokens would be like:
```JavaScript
$(function () {
    var sxc = $2sxc([Module:ModuleId]);
    alert("edit mode: " + sxc.isEditMode());
})
```

And the same code in Razor would be like: 
```JavaScript
$(function () {
    var sxc = $2sxc(@Dnn.Module.ModuleID);
    alert("edit mode: " + sxc.isEditMode());
})
```

You can also find an example of finding all of our nodes and initializing them in the [TimeLineJS App][TimeLineJS]. If you're interested, here's the [js-initializer](https://github.com/2sic/app-TimeLineJS/blob/master/assets/scripts.js).  


## The API of an Initialized $2sxc(...)

* object `.data` - todo...
* int `.id` - the id of this sxc-controller, usually the module-id
* ~~int `.cbid`~~ - internal use
* bool `.isEditMode()` - looks up if this module is editable - this can vary on each module
* object `.webApi` - todo...
* ~~void `.showDetailedHttpError(...)`~~ internal use
* object [`.manage`][manage] - to create your own buttons, toolbars or run CMS commands




## Custom Toolbars, Buttons and Commands
Read the [manage][manage] documentation to discover more about the `getToolbar(...)`, `getButton(...)` or `run(...)` methods which let you customize the toolbars, buttons and use other UI elements like links to run commands like "show layout selector". 





## Working with the JSON Data of the Current Module (TODO)

1. The data object and how-to use, probably using the example of [TimeLineJS][TimeLineJS]
2. Using the load-event, reload, and the "one" event
3. The structure of the returned data

Short note: The data is loaded using jQuery and when it's returned and processed, a callback will be executed. This is different from modern promise-implementations but easy to use anyhow. We haven't changed this, because it's trivial and we don't want to break existing code. 

_Till we find time to document more, please consult the [source][source]_

## Working with REST / HTTP Async Stuff  (TODO)
TODO - must document more about

1. The `webApi` properties, with get, post, delete, put
2. the `getActionUrl` which auto-maps calls to the correct path

Short note: the WebAPIs work like classic javascript promises. So not like the data.on(event) implementation which is a bit special, this is very standard jQuery promise. 

Short Note that the $2sxc(...).webApi has 4 commands
* get
* post
* delete
* put

Each of these has the following parameters
1. `settings` _required_ string|object: a Url for the end-point OR a `{ ... }` settings object
2. `params` _optional_ object: the url params like `{ id: 27, name: "hello" }`
3. `data` _optional_ object: the data - in case of post / put, like `{ ... }`
4. `preventAutoFail` _optional_ bool: if true, won't automatically show a default message on error, so that you can handle errors differently

Quick examples:
```JavaScript
sxc.webApi.post("Form/ProcessForm", {}, data, true)
    .success(function() {
        // ....
    })
    .error(function() {
        // ...
    });
```

This will call the C# WebApi controller `FormController` in the `api` folder and go for its `ProcessForm` command. It will use no url-params, but put a `data` object in the body (as json), and will do error-handling itself. 

_Till we find time to document more, please consult the [source][source]_

## Using App-Queries with $2sxc  (TODO)
Todo: must document more about this

In short: 

1. use `$2sxc(...).webApi.get(...)` or `$2sxc(...).webApi.post(...)` etc.
2. for the path-parameter, use a path starting with `app-query/[queryname]` - 2sxc will take care of all the path resolutions if the path starts with `app-query/` 

_Till we find time to document more, please consult the [source][source]_


## Working with Custom C# App WebAPIs (TODO)
TODO - must document more about what the web-apis are (link to more documentation)

In short: 

1. use `$2sxc(...).webApi.get(...)` or `$2sxc(...).webApi.post(...)` etc.
2. for the path-parameter, use a path starting with `app-api/[controller]/[action]` - 2sxc will take care of all the path resolutions if the path starts with `app-api/` 

You can read more about the [C# WebApi Server Side](DotNet-WebApi)

Short note: the WebAPIs work like classic javascript promises. So not like the data.on(event) implementation which is a bit special, this is very standard jQuery promise. 

_Till we find time to document more, please consult the [source][source]_








## Technical Features Explained

### Including the $2sxc API JavaScript File
Each template that needs the $2sxc-file when not logged in must include it, to be sure it's always there when needed. Note that we've included various features to prevent duplicate execution. 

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
 






## Additional Properties of a Module Controller

TODO - must document more about properties like

1. isLoaded, lastRefresh, etc.
2. that these are all internal-use and not guaranteed to stay stable in future versions

_Till we find time to document more, please consult the [source][source]_

## Additional properties of the $2sxc Controller

TODO: document the properties, mention that they won't be stable in future versions

_Till we find time to document more, please consult the [source][source]_

## Demo App and further links
[//]: # "Apps which provide sample code using this"

You should find some code examples in this demo App
* [TimeLineJS][TimeLineJS]
* all the JS-apps including AngularJS in the [app-catalog][catalog]

More links: [Description of the feature on 2sxc docs](http://2sxc.org/en/Docs-Manuals/Feature/feature/2683)

## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in 2sxc 04.00

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[F12]: http://2sxc.org/en/blog/post/debugging-javascript-errors-with-a-modern-browser-and-f12-(200)
[asset-optimization]:Template-Assets
[content-blocks]: http://2sxc.org/en/blog/post/designing-articles-with-inner-content-blocks-new-in-8-4-like-modules-inside-modules
[TimeLineJS]: http://2sxc.org/en/apps/app/timelinejs-app-for-dnn-dotnetnuke
[catalog]: http://2sxc.org/en/apps
[source]: https://github.com/2sic/2sxc-ui/blob/master/src/js-api/2sxc.api/2sxc.api.js
[manage]: JavaScript-Manage-Controller