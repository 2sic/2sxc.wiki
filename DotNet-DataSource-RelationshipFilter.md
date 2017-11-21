# Data Source: RelationshipFilter

## Purpose / Description
The **RelationshipFilter** [DataSource][ds] is part of the [Standard EAV Data Sources][eavds]. It will return only the items which have a relationship to another item - like books having an author, or blog-posts with the tag _grunt_. 

## How to use with the Visual Query
When using the [Visual Query][vqd] you can just drag it into your query. This is what it usually looks like:

<img src="assets/data-sources/relationship-filter-basic.png" width="100%">

## Using Url Parameters
You can of course also use URL parameters for both the value as well as the field: 

<img src="assets/data-sources/relationship-filter-url.png" width="100%">

## Using the Fallback
In case none of the items match the reqiurement, then either no items are returned, or those in the fallback stream: 

<img src="assets/data-sources/relationship-filter-fallback.png" width="100%">

You can find more fallback examples like chaining them in the [ValueFilter DataSource](DotNet-DataSource-ValueFilter)

## Filtering On Fields other than Title and ID (9.9+)
In 2sxc 9.9 we added the ability to specify which field you want to compare (before it was always Id or Title). Here's an example:

<img src="assets/data-sources/relationship-filter-other-field.png" width="100%">


## Filtering by Relationship-Count (9.9+)
In 2sxc 9.9 we added the ability to filter by amount of relationships - so you could say "give me all blog-posts with exactly 2 tags":

<img src="assets/data-sources/relationship-filter-count.png" width="100%">

## Limitations of the RelationshipFilter
Note that as of now (2sxc 9.8) the RelationshipFilter:

1. can only seek child-items 
1. will only apply the filter-criteria to the Id, Guid or the title of the related item (other fields are not yet possible)
1. assume "contains" relationships (not equals or has-exactly-the-order)

Internally it can do way more, but the UI isn't ready yet. This should be added by around 2sxc 9.9 or 9.10.

## Programming With The RelationshipFilter DataSource
_Note: We recommend to use the Visual Query where possible, as it's easier to understand and is consistant for C# and JavaScript. It's also better because it separates data-retrieval from visualization._

Because of limited resources we don't have code-examples. It works, but you'll probably never need it so we don't document it. 

FQN: `ToSic.Eav.DataSources.RelationshipFilter`

## Read also

* [Source code of the RelationshipFilter](//github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/RelationshipFilter.cs)
* [List of all EAV Data Sources][eavds]

## Demo App and further links
You should find some examples in this demo App
* [Demo App with examples for most DataSources](https://github.com/2sic/app-demo-visual-query/releases/latest)


## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in EAV 4.x, 2sxc ?

[//]: # "The following lines are a list of links used in this page, referenced from above"
[vqd]: http://2sxc.org/en/Learn/Visual-Query-Designer
[eavds]: DotNet-DataSources-All
[ds]: DotNet-DataSource