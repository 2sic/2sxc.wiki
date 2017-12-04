# Solution Architecture of 2sxc & EAV

## Purpose / Description
These docs should help you understand how 2sxc and EAV are built, the architecture and parts of the entire solution. 

## Architecture Overview
At the very top level, the solution consists of the following parts

1. Server Parts
    1. Core: the basic data types and interfaces
    1. App: the system which bundles these basic things together into logical units
    1. ImportExport: save/load with xml, json, excel
    1. Persistence (save / load) mostly to/from sql, also some to/from files
    1. DataSource: the system which provides data and enables querying
    1. WebAPI: the connection to the js UI
    1. 2sxc
1. Client Parts
    1. Admin UIs
    1. In-Page scripts
    1. Quick-Dialogs
    1. Main edit-ui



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
[CustomizeData]:Razor-SexyContentWebPage.CustomizeData
[InstancePurpose]:Razor-SexyContentWebPage.InstancePurpose
[CustomizeSearch]:Razor-SexyContentWebPage.CustomizeSearch