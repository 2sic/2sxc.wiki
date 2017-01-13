## 2sxc Documentation Overview
2sxc is very flexible and can be used for almost any kind of content-management needs or app development needs. Because of this, different documentations help you work with different things. Here's the overview:

1. [Getting started tutorials](http://2sxc.org/en/Learn) are found in the _Learn_ section of [2sxc.org](http://2sxc.org/en/)  
includes installation, basic instructions, creating your first content-type and similar tutorials & 
it also include instructions how to export/import data, working with the image resizer and more.
2. A [list of features](http://2sxc.org/en/docs), concepts and examples can be found in the _Docs_ section of 2sxc.org, including things not specifically code related
3. [Many solutions and recommendations](http://2sxc.org/en/blog) are found in the _Blog_ on 2sxc.org
3. [Many demo, template and tutorial Apps](http://2sxc.org/en/Apps) are found in the _App Catalog_ on 2sxc.org
3. The general [Roadmap](2sxc-Roadmap-and-History) 
4. [App folder structure](App-folder-structure) and special files 
5. [Style Guide (beta)](Style-Guide-2017-01) best-practices draft

## General View/Template Features

1. [Auto-Optimization of JS/CSS](Template-Assets)
2. [View-switching based on url-params](http://2sxc.org/en/Docs/Feature/feature/4680)
3. [Security protecting views like admin-views](http://2sxc.org/en/Docs/Feature/feature/4737)

## C# / Razor API Documentation
This is the C# .net API Documentations, usually meant for Razor-Templates, custom Web-APIs or when accessing 2sxc-instances from external code.

1. [C# API in a normal Razor Template](Razor-Templates) 
2. Core Objects:
    1. [App](Razor-App)
    2. [Data](Razor-Data)
    2. [Dnn](Razor-Dnn)
    3. [Edit](Razor-Edit)
    4. [Link](Razor-Link)
2. [Dynamic Entities](DotNet-DynamicEntity) (DynamicEntity / AsDynamic)
2. [IEntity](DotNet-Entity) - the complex data object for advanced use cases
1. [DataSource](DotNet-DataSource) and [DataStream](DotNet-DataStream), the core concept for data read/processing/delivery
    1. [List of all DataSource Objects](DotNet-DataSources-All)
    2. [Querying Data and Data Sources with code and LINQ](Querying-With-Linq)
2. [WebService API](DotNet-WebApi) to create your own web services in your apps
1. [External API](DotNet-External-Use) to access 2sxc-instances from external code 
1. [Content-Blocks API](Razor-Content-Blocks) to render inner-content (see also the [concept](Concept-Inner-Content))

## JavaScript and HTML API Documentation

### JavaScript and HTML Basics
1. JavaScript with [$2sxc Manager](JavaScript-$2sxc) and the [sxc Controller](JavaScript-Sxc-Controller) (TODO ca. 70% documented)
1. [Overview to Editing Content](Overview-Edit) with things like
    1. Customize the edit experience (buttons, toolbars...) with the [manage controller](JavaScript-Manage-Controller)
    1. In-page edit toolbars for [html](Html-Toolbars-and-Buttons) or [javascript](JavaScript-Toolbars-and-Buttons) with [settings](Html-Js-Toolbar-Settings)
    1. internals of a [command (with full list)](Html-Js-Commands), of [buttons](Html-Js-Button) and creating [custom buttons](Html-Js-Command-Custom-Code)
    1. customizing the [quickE (quick edit) experience](Html-Js-$quickE)

### Using 2sxc with Popular JS Libraries (TODO)
6. [Angular 1 and 2sxc with 2sxc4ng](AngularJs-1-Overview) (TODO - ca. 75% documented but partially in external articles)
6. Angular 2 and 2sxc (todo)
6. React and 2sxc (todo)
7. Knockout and 2sxc (todo)
8. jQuery with 2sxc (todo)

## More API Documentation - huge TODO
5. URL and REST API for retrieving / changing data (todo)
5. ADAM - the Automatic Digital Asset Manager (todo)

10. Advanced APIs and EAV APIs
  1. DataSource API for creating your own DataSources (todo)
11. Enhancing 2sxc with custom extensions
  1. Custom input field-types
  2. Custom data-types
  3. Custom data sources
  4. Custom templating engines
  5. Custom JS connectors to other libraries
  6. ...
12. Trending topics (todo)
  1. Angular2 with 2sxc
  2. React and Flex with 2sxc

etc.

## Beta documentation for 2sxc 8.6
2. must create blog about...
  1. custom buttons