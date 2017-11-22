[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# UI Field Type: string-dropdown

## Purpose / Description
Use this field type for configuring simple dropdown UI elements, storing a [string](todo-data-string) property. It's an extension of the [string field type](ui-field-string).

## Features 

1. provide values to select
1. provide visible labels which are different from the stored value
2. optionally allow users to type in something different

## Special Behaviour

1. When the drop-down UI element finds data stored, which doesn't match any of the values it has available, it will leave that data intact unless the users selects something manually

## History
1. Introduced in EAV 2.0 2sxc 2.0, originally as part of the [string field type](ui-field-string)
2. Changed in 2sxc 6.0 - Moved to it's own sub-type
3. Enhanced in 2sxc 9.10 - definition moved to json-based and added feature for enabling manual text entry
