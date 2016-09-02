## What are Razor Templates

todo
also note about SexyContentWebPage

## Example
todo


## Objects provided by 2sxc
todo

* App
* Content
* **[Data](Data-In-Instance)** - this object gives you all the data which was meant to be used by this Templates
* Dnn
* Edit
* Link
* List - deprecated, use `Data["Default"]` instead for more consistant programming style
* ListContent
* ListPresentation
* Permissions
* Presentation - deprecated - use `Content.Presentation` instead

* Sxc

## Interesting / valuable properties
* [InstancePurpose][InstancePurpose] - tells you if the code is running to render into html, or for another reason like populating the search index - so your code can adapt
*  

## Helper Commands provided by 2sxc
todo
* AsDynamic(...)
* ...
* CreateSource(...)
* CreateSource<T>(...)

* CreateInstance(...) - to create an object of a parsed CSHTML file, for example to then access methods of that code
* 


## Overridable Methods
todo
* [CustomizeData][CustomizeData] - is like a "before-data-is-used" of the page, used to change what data is delivered to the page - or to the search.   
Note that this is an older feature and many things this does can also be done using the visual query designer. But sometimes you will need code, and this is the place to do it.  

* [CustomizeSearch][CustomizeSearch]
* ...

[//]: # "Links referenced in this page"
[CustomizeData]:Razor-SexyContentWebPage.CustomizeData
[InstancePurpose]:Razor-SexyContentWebPage.InstancePurpose
[CustomizeSearch]:Razor-SexyContentWebPage.CustomizeSearch