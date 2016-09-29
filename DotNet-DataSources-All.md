[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# All DataSource Objects in 2sxc / EAV (dotnet)
[//]: # "The title should say if it's an event/method/property, the name, + the Technology like Razor, JavaScript, jQuery"

## Purpose / Description
[//]: # "short description / purpose, 2-3 lines"
2sxc provides a large set of [DataSource](DotNet-DataSource) objects which either get data from somewhere (SQL, CSV, ...) or modify data on the `In` and passing it to `Out`. This page will give you an overview and link you to further sources if you need to know more. 

## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"
Many data-sources are simply used in the [Visual Query Designer][vqd], and if all you want is visual-query, then this reference will give you an overview regarding what things are possible. 

If on the other hand you want to program with these [DataSource](DotNet-DataSource) objects, then this is really important :) 

An example code 

```c#
// A source which can filter by Content-Type (EntityType)
var allAuthors = CreateSource<EntityTypeFilter>();
allAuthors.TypeName = "Author";

// Sort by FullName
var sortedAuthors = CreateSource<ValueSort>(allAuthors);
sortedAuthors.Attributes = "FullName";

```

The previous example creates an initial source `allAuthors` which has all data on the in, then filters to only provide those of type _Author_ to the out. This is then piped to the `sortedAuthors`, which sorts on the _Attributes_ field. 

## Understanding Data-Flow and Configuration
This is explained in the [DataSource documentation](DotNet-DataSource). 

## All Public DataSources
These are all the data sources which are either provided in the default installation of 2sxc, or which are available for you to install (manually). 

<iframe src="assets/dotnet/all-data-sources.html" style=" height: 1000px; width: 100%"></iframe> 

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
[vqd]: http://2sxc.org/en/Learn/Visual-Query-Designer