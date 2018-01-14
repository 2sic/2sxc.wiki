<img src="assets/logos/2sxc9/2sxc9.13.png" style="width: 100%">

## 2sxc for DNN
2sxc is a CMS-Plugin for [DNN/DotNetNuke](http://www.dnnsoftware.com/). It makes content editing easier than [Wordpress](http://2sxc.org/en/blog/post/an-essay-on-auto-converting-titles-to-paths-like-wordpress/source/dnnsoftware) thanks to the [TinyMCE WYSIWYG](http://2sxc.org/en/blog/post/2sxc-8-1-with-new-wysiwyg-file-library-fields-adam-1-2-code-editor-and-more) and [ADAM asset management](http://2sxc.org/en/blog/post/introducing-adam-the-automatic-digital-assets-manager). 

It's also a [CMF](https://en.wikipedia.org/wiki/List_of_content_management_frameworks) like [Drupal](https://www.drupal.org/). And a very cool EAV data-management system. And an online REST JSON database. And a lot more. 

## Quick Links

* [Home](Home)
* [Learn on 2sxc.org](http://2sxc.org/en/Learn)
* [Blog on 2sxc.org](http://2sxc.org/en/blog)
* [Apps on 2sxc.org](http://2sxc.org/en/Apps)
* [Roadmap](2sxc-Roadmap-and-History)
* [Manuals on 2sxc.org](http://2sxc.org/en/docs)

## API References

* [Razor Templates](Razor-Templates)
* [C# API](DotNet-Razor-CSharp-Overview)
* [JavaScript and HTML API](JavaScript-Overview)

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


[//]: # "Data Types"
<details>
    <summary>
        <strong>Data Types</strong>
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

[//]: # "Input Fields"
<details>
    <summary>
        <strong>Input Fields</strong>
    </summary>

* [Input Fields Overview](ui-fields)
* [All (config for all types)](ui-field-all)
* Boolean
  * boolean-default [todoc](doc-tags#todoc)
* DateTime
  * datetime-default (to doc)
* Empty
  * empty-default (group/title) (to doc)
* [Entity (overview)](ui-field-entity)
  * entity (default) (to doc)
  * [entity-query](ui-field-entity-query)
* Hyperlink / Files
  * hyperlink-default (to doc)
  * hyperlink-library (to doc)
* [String (overview)](ui-field-string)
  * [string-default](ui-field-string-default)
  * [string-dropdown](ui-field-string-dropdown)
  * [string-dropdown-query](ui-field-string-dropdown-query)
  * [string-font-icon-picker](ui-field-string-font-icon-picker)
  * [string-url-path](ui-field-string-url-path)
* string-wysiwyg (to doc)
* Advanced / Special types
  * GPS Picker (to doc)
* Custom input types (to doc)

</details>

## TODO

_todo: add more collapsing sections to structure content for_

* fields and input-field types
* c# features / code
* core objects
* json formats
* razor helpers like link/edit