<img src="assets/logos/2sxc9/2sxc9.13.png" style="width: 100%">

## 2sxc for DNN
2sxc is a CMS-Plugin for [DNN/DotNetNuke](http://www.dnnsoftware.com/). It makes content editing easier than [Wordpress](http://2sxc.org/en/blog/post/an-essay-on-auto-converting-titles-to-paths-like-wordpress/source/dnnsoftware) thanks to the [TinyMCE WYSIWYG](http://2sxc.org/en/blog/post/2sxc-8-1-with-new-wysiwyg-file-library-fields-adam-1-2-code-editor-and-more) and [ADAM asset management](http://2sxc.org/en/blog/post/introducing-adam-the-automatic-digital-assets-manager).

It's also a [CMF](https://en.wikipedia.org/wiki/List_of_content_management_frameworks) like [Drupal](https://www.drupal.org/). And a very cool EAV data-management system. And an online REST JSON database. And a lot more.

## Quick Links

* [Home](Home)
* [Learn on 2sxc.org](http://2sxc.org/en/Learn)
* [Blog on 2sxc.org](http://2sxc.org/en/blog)
* [Apps on 2sxc.org](http://2sxc.org/en/Apps)
* [Roadmap](2sxc-roadmap-and-history)
* [Manuals on 2sxc.org](http://2sxc.org/en/docs)

[//]: # "Basic Concepts / Features"
<details>
    <summary>
        <strong>Basic Concepts / Features</strong>
    </summary>

* [Editing content](overview-edit)
* [Hide advanced features](concept-hide-advnaced-features)
* [In-Page toolbars](concept-inpage-toolbars)
* [Quick Edit (quickE)](concept-quick-edit)
* [Tokens](concept-tokens)

</details>



[//]: # "Advanced Features"
<details>
    <summary>
        <strong>Advanced Concepts / Features</strong>
    </summary>

* [Inner Content](concept-inner-content)
* [Page Publishing](concept-dnn-evoq-page-publishing)

</details>



[//]: # "Developer Features"
<details>
    <summary>
        <strong>Developer Concepts / Features</strong>
    </summary>

* [DNN Module and 2sxc Instance](concept-dnn-module)
* [File provided content types](concept-file-provided-content-types)

</details>



[//]: # "Contributing"
<details>
    <summary>
        <strong>For Contributors</strong>
    </summary>

* [2sxc / EAV Architecture](architecture)
* [Setting up a dev solution](contribute-setup)
* [How to contribute](contribute)

</details>


## API References

* [JavaScript and HTML API](JavaScript-Overview)


[//]: # "C# API"
<details>
    <summary>
        <strong>C# API</strong>
    </summary>

* [C# API Overview](DotNet-Razor-CSharp-Overview)
* [LINQ tipps](dotnet-query-linq)
* [Using objects from non-2sxc code](dotnet-external-use)
* [WebApi](dotnet-webapi)

</details>

[//]: # "C# API"
<details>
    <summary>
        <strong>C# API in Razor</strong>
    </summary>

* [C# API in Razor Templates](razor-templates)
* Main Objects
  * [App object](razor-app)
  * Content, a [DynamicEntity](dotnet-dynamicentity)
  * [Data](razor-data), a [DataSource](dotnet-datasource)
  * [DNN](razor-dnn)
  * [Edit](razor-edit) with [Toolbar](razor-edit.toolbar)
  * [Link](razor-link)
  * ListContent, a [DynamicEntity](dotnet-dynamicentity)
  * Permissions [todoc](doc-tags#todoc)
* Helper Commands
  * AsAdam(...) [todoc](doc-tags#todoc)
  * AsDynamic(...) [todoc](doc-tags#todoc)
  * AsEntity(...) [todoc](doc-tags#todoc)
  * CreateInstance(...) [todoc](doc-tags#todoc)
  * CreateSource<T>(...) [DataSource](dotnet-datasource)
* Customizing Data & Search
  * [InstancePurpose](razor-sexycontentwebpage.instancepurpose)
  * [CustomizeData](razor-sexycontentwebpage.customizedata)
  * [CustomizeSearch](razor-sexycontentwebpage.customizesearch)

</details>

[//]: # "Data Sources"
<details>
    <summary>
        <strong>DataSources</strong>
    </summary>

* [DataSource Overview](dotnet-datasource)
* [List of all sources](dotnet-datasources-all)
* [Create custom DataSources](dotnet-datasources-custom)
* DataSource Configuration
  * [Concept](dotnet-datasources-configuration)
  * [Tokens](concept-tokens)
* API for creating Data Sources
  * [API overview](dotnet-datasource-api)
  * [AsEntity](dotnet-datasource-api-asentity)
  * [EnsureConfiguration...](dotnet-datasource-api-ensureconfigurationisloaded)
  * [ConfigMask](dotnet-datasource-api-configmask)
  * [Provide](dotnet-datasource-api-provide)
  * [VisualQuery attribute](dotnet-datasource-api-visualquery)

</details>



[//]: # "Field Data Types"
<details>
    <summary>
        <strong>Field Data Types</strong>
    </summary>

* [Data Types Overview](data-types)
* [Boolean](data-type-boolean)
* [DateTime](data-type-datetime)
* [Empty (groups/titles)](data-type-empty)
* [Entity (relationships)](data-type-entity)
* [Hyperlink (links/files)](data-type-hyperlink)
* [Number](data-type-number)
* [String (text)](data-type-string)

</details>



[//]: # "Field Input Types"
<details>
    <summary>
        <strong>Field Input Types</strong>
    </summary>

* [Input Fields Overview](ui-fields)
* [All (config for all types)](ui-field-all)
* Boolean
  * boolean-default [todoc](doc-tags#todoc)
* DateTime
  * datetime-default [todoc](doc-tags#todoc)
* Empty
  * empty-default (group/title) [todoc](doc-tags#todoc)
* [Entity (overview)](ui-field-entity)
  * entity (default) [todoc](doc-tags#todoc)
  * [entity-query](ui-field-entity-query)
* Hyperlink / Files
  * hyperlink-default [todoc](doc-tags#todoc)
  * hyperlink-library [todoc](doc-tags#todoc)
* [String (overview)](ui-field-string)
  * [string-default](ui-field-string-default)
  * [string-dropdown](ui-field-string-dropdown)
  * [string-dropdown-query](ui-field-string-dropdown-query)
  * [string-font-icon-picker](ui-field-string-font-icon-picker)
  * [string-url-path](ui-field-string-url-path)
* string-wysiwyg [todoc](doc-tags#todoc)
* Advanced / Special types
  * GPS Picker [todoc](doc-tags#todoc)
* Custom input types [todoc](doc-tags#todoc)

</details>



[//]: # "Html & JS API"
<details>
    <summary>
        <strong>HTML & JS API</strong>
    </summary>

* JS API
  * [JavaScript API Overview](javascript-overview)
  * [$2sxc Controller](javascript-$2sxc)
  * [sxc instance](javascript-sxc-controller)
  * [sxc webapi](javascript-sxc-webapi)
  * [manage controller (edit-api)](javascript-manage-controller)
  * [toolbars, buttons, actions](javascript-toolbars-and-buttons)
    * [button object](html-js-button)
    * [commands](html-js-commands)
    * [toolbar-settings](html-js-toolbar-settings)
  * [$quicke quick-edit controller](html-js-$quicke)
* [WebAPI and REST endpoints](webapi)

</details>



[//]: # "Templating"
<details>
    <summary>
        <strong>Templating</strong>
    </summary>

* [Asset Optimization (css, js, etc.)](template-assets)

</details>

## TODO

_todo: add more collapsing sections to structure content for_

* json formats