# Http WebAPI and REST API
_note that this documentation is for 2sxc 8.10+. Previous versions aready support most of these features with a different URL which still works, but those URLs are deprecated for the future._

## Purpose / Description
The WebApi is a set of http APIs which let you access content-items, lists of items, queries or even custom c# APIs. For example, assume you have the [blog-app](http://2sxc.org/en/apps/app/dnn-blog-app-for-dnn-dotnetnuke) installed and your JS would request a JSON from this endpoint (logged in as host, so security is not an issue):

`[root-path]/app/auto/content/BlogPost`

...then your JS would receive a JSON with all BlogPost items. Accesing this:

`[root-path]/app/auto/content/BlogPost/1050`

...would give you exactly one BlogPost item (with the id 1050). Doing an http POST to this

`[root-path]/app/auto/content/BlogPost/1050`, for example with `{ "Title": "changed title"}`

...would let you update the item 1050. This kind of a call

`[root-path]/app/auto/query/BlogPostsByAuthor?Author=Daniel%20Mettler`

...would run the pre-defined query and return the Blog Posts of this author

## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"

Introtext - then code:

```c#
    // Some Code

```
Short explanation for the code

```javascript
    // maybe more code

```
More explanations 

## Available Endpoints

### Query
The Query endpoint can be accessed on

* `.../app/auto/[your-query-name]`
* `.../app/[your-app-name]/[your-query-name]`


## How it works
todo

## How it works


## Notes and Clarifications
1. Basically every call to these paths will simply return what you expect, or perform what you want
2. Note that for most actions some security rules will apply, for example:
    1. reading data requires read-permissions on that content-type
    2. writing data requires write-permissions or a content-type or on a specific item (owner-permissions)
    3. querying a query requires read-permissions on that query
    4. querying a web-api requires the web-api to have its own permission check
3. In DNN 9, the root-path for api changed!
    1. DNN 7 & 8: `.../desktopmodules/2sxc/api/...`
    2. DNN 9: `.../api/2sxc/...`
    3. This is handled automatically if you are using $2sxc or 2sxc4ng - but you need to be aware of this if you're using your own JS or accessing from external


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
[CustomizeData]:Razor-SexyContentWebPage.CustomizeData
[InstancePurpose]:Razor-SexyContentWebPage.InstancePurpose
[CustomizeSearch]:Razor-SexyContentWebPage.CustomizeSearch