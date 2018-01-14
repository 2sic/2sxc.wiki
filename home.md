# 2sxc - The CMS / CMF of DNN (DotNetNuke)
2sxc is a CMS-Plugin for [DNN/DotNetNuke](http://www.dnnsoftware.com/). It makes content editing easier than [Wordpress](http://2sxc.org/en/blog/post/an-essay-on-auto-converting-titles-to-paths-like-wordpress/source/dnnsoftware) thanks to the [TinyMCE WYSIWYG](http://2sxc.org/en/blog/post/2sxc-8-1-with-new-wysiwyg-file-library-fields-adam-1-2-code-editor-and-more) and [ADAM asset management](http://2sxc.org/en/blog/post/introducing-adam-the-automatic-digital-assets-manager).

It's also a [CMF](https://en.wikipedia.org/wiki/List_of_content_management_frameworks) like [Drupal](https://www.drupal.org/). And a very cool EAV data-management system. And an online REST JSON database. And a lot more.

## 2sxc Documentation Overview
2sxc is very flexible and can be used for almost any kind of content-management needs or app development needs. Because of this, different documentations help you work with different things. Here's the overview:

1. [Getting started tutorials](http://2sxc.org/en/Learn) are found in the _Learn_ section of [2sxc.org](http://2sxc.org/en/)  
includes installation, basic instructions, creating your first content-type and similar tutorials &  
it also include instructions how to export/import data, working with the image resizer and more.
1. A [list of features](http://2sxc.org/en/docs), concepts and examples can be found in the _Docs_ section of 2sxc.org, including things not specifically code related
1. [Many solutions and recommendations](http://2sxc.org/en/blog) are found in the _Blog_ on 2sxc.org
1. [Many demo, template and tutorial Apps](http://2sxc.org/en/Apps) are found in the _App Catalog_ on 2sxc.org
1. The general [Roadmap](2sxc-Roadmap-and-History) 
1. [App folder structure](App-folder-structure) and special files 
1. [Style Guide (beta)](Style-Guide-2017) best-practices draft

## General View/Template Features

1. [In-Page Content-Editing](Overview-Edit) 
1. [Auto-Optimization of JS/CSS Assets](Template-Assets)
1. [View-switching based on url-params](http://2sxc.org/en/Docs/Feature/feature/4680)
1. [Security protecting views like admin-views](http://2sxc.org/en/Docs/Feature/feature/4737)
1. [Inner Content / Very-Rich-Text](Concept-Inner-Content)
1. [Data types](data-types) and [Field types (ca. 25% documented)](ui-fields)

## API Documentation

1. [C# / Razor API Documentation](DotNet-Razor-CSharp-Overview) - ca. 80%
1. [JavaScript and HTML API Documentation](JavaScript-Overview) - ca. 75%
1. [REST API to get/edit/delete content-items and WebApi](WebApi) - ca. 50%
1. [Data Sources - all](DotNet-DataSources-All), [more APIs](DotNet-DataSource) and [API for custom sources](dotnet-datasource-api)
1. [Json data format V1 for 2sxc v9.4+](Format-json-v1)
1. [setting up 2sxc / eav for development](contribute-setup)

## Concepts ([WIP](doc-tags#wip))
1. [How DNN modules map to the data items](Concept-Dnn-Module)
1. [Hiding advanced features](Concept-Hide-Advanced-Features)
1. [DNN / Evoq Page Publishing / Versioning Workflow in 2sxc 9.5](Concept-Dnn-Evoq-Page-Publishing)
1. [file system provided content-types in 2sxc 9.7](Concept-File-Provided-Content-Types)
1. [Token system](concept-tokens) used in templates & configurations
1. [Architecture overview (draft)](architecture)

## ToDo: Next topics to document
* creating custom DataSource objects
* [How to contribute](contribute)
* [Setting up the dev environment to contribute](contribute-setup)

## More API Documentation - huge TODO

1. URL and REST API for retrieving / changing data (todo)
1. ADAM - the Automatic Digital Asset Manager (todo) and AsAdam(...)
1. Enhancing 2sxc with custom extensions
    1. Custom input field-types
    2. Custom data-types
    4. Custom templating engines
    5. Custom JS connectors to other libraries
    6. ...
1. Future topics, lower priority
    6. Angular2-5 and 2sxc (todo)
    6. React and 2sxc (todo)
    7. Knockout and 2sxc (todo)
    8. jQuery with 2sxc (todo)
etc.