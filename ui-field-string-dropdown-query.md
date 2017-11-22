# UI Field Type: string-dropdown-query (2sxc 9.10) [WIP](doc-tags#wip)

## Purpose / Description
Use this field type for configuring a dropdown UI elements, storing a [string](data-type-string) property. It's an extension of the [string field type](ui-field-string).

The special thing about this is that the items shown for selecting are retrieved from Query and not pre-defined as part of the the field definition. This allows you to look up any kind of data and offer it for selection. 

## Features 
1. provide values to select from a query
1. optionally provide query parameters
1. optionally use tokens in query-parameters, to pass on values from other fields in the form
1. provide visible labels which are different from the stored value
1. you can configure which field is stored (like an ID etc.)
1. you can configure which field is shown visible in the drop-down
1. _todo/maybe_ data is lazy loaded, so the query is only hit when the dropdown is opened
2. optionally allow users to type in something different, in scenarios where this is important

## Special Behaviour
1. When the drop-down UI element finds data stored, which doesn't match any of the values it has available, it will leave that data intact unless the users selects something manually

## History
1. Introduced in EAV 4.x 2sxc 9.10
