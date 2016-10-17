# Querying Data and Data Sources with code and LINQ
The following (extension) methods can be used on lists from 2sxc data streams (they all inherit from types implementing [IEnumerable](https://msdn.microsoft.com/de-de/library/system.collections.ienumerable(v=vs.110).aspx)):
* [.Where()](#where) - filter a list (IEnumerable) based on a specific criteria
* [.Any()](#any) - returns true if any of the elements matches a criteria
* [.OrderBy() / .OrderByDescending()](#orderby-orderbydescending) - order a list (IEnumerable) by a specific field
* [.First() / .Last()](#first-last) - get first or last element in the list
* [.Select()](#select) - transform list into a new list, selecting specific field(s)
* [.Take() / .Skip()](#take-skip) - paging functions
* [.Count()](#count) - count number of elements
* [.IndexOf()](#indexof) - find index of a specific element in the list

## Where
Filter a list (IEnumerable) based on a criteria.

Example: Basic filter of a list by string
```C#
var items = AsDynamic(Data["Default"]);
items = items.Where(p => p.Name == "Chuck Norris");
// items now contains only items which have "Chuck Norris" as name property
```
Example: Filter by sub-property of the list (todo)
```C#
ToDo
```

## Any
Returns true if any of the elements matches a criteria.
```C#
var items = AsDynamic(Data["Default"]);
var containsChuckNorris = items.Any(p => p.Name == "Chuck Norris");
// if containsChuckNorris is true, at least one element has name "Chuck Norris"
```

## OrderBy / OrderByDescending
Order a list (IEnumerable) by a specific field.
```C#
var items = AsDynamic(Data["Default"]);
items = items.OrderBy(p => p.Name);
// items are now ordered by property "Name"
```

## First / Last

## Select

## Take

## Count

## IndexOf