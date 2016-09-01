# Property _InstancePurpose_ on a razor page
## Purpose / Description
To let your code know, if it's running to produce HTML or if it's running to fill the search-index.

## How to use
in most cases you'll use this within the [CustomizeData](Razor-SexyContentWebPage.CustomizeData) event, in case you want to provide different data to the template than to the search. 

Note that it's of the type `InstancePurposes` which is an enum containing
* WebView,
* IndexingForSearch,
* PublishData

```c#
if(InstancePurpose = InstancePurposes.IndexingForSearch){
    // alternate behaviour
}

```

## Demo App or further links
* [Docs on 2sxc.org](http://2sxc.org/en/Docs-Manuals/Feature/feature/2687)