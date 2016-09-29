[//]: # "Just fyi: this is a comment - it won't show up in the resulting output"

[//]: # "Notes on naming your new files"
[//]: # "Because we use a flat structure like wikipedia, which also makes linking between pages more reliable"
[//]: # "To keep things clear though, please use fairly clear names like 'JavaScript-2sxc.Property.md'"

# All DataSource Objects in 2sxc / EAV (dotnet)
[//]: # "The title should say if it's an event/method/property, the name, + the Technology like Razor, JavaScript, jQuery"

## Purpose / Description
[//]: # "short description / purpose, 2-3 lines"
2sxc provides a large set of [DataSource](DotNet-DataSource) objects which either get data from somewhere (SQL, CSV, ...) or modify data on the `In` and passing it to `Out`. This page will give you an overview and link you to further sources if you need to know more. 

## How to use
[//]: # "usually start with some demo code, as it's probably the quickest way to learn"
Many data-sources are simply used in the [Visual Query Designer][vqd], and if all you want is visual-query, then this reference will give you an overview regarding what things are possible. 

If on the other hand you want to program with these [DataSource](DotNet-DataSource) objects, then this is really important :) 

An example code 

```c#
// A source which can filter by Content-Type (EntityType)
var allAuthors = CreateSource<EntityTypeFilter>();
allAuthors.TypeName = "Author";

// Sort by FullName
var sortedAuthors = CreateSource<ValueSort>(allAuthors);
sortedAuthors.Attributes = "FullName";

```

The previous example creates an initial source `allAuthors` which has all data on the in, then filters to only provide those of type _Author_ to the out. This is then piped to the `sortedAuthors`, which sorts on the _Attributes_ field. 

## Understanding Data-Flow and Configuration
This is explained in the [DataSource documentation](DotNet-DataSource). 

## All Public DataSources
These are all the data sources which are either provided in the default installation of 2sxc, or which are available for you to install (manually). 











<table border="0" cellpadding="0" cellspacing="0" width="650" style="border-collapse:
 collapse;table-layout:fixed;width:488pt">
 <colgroup><col width="130" style="mso-width-source:userset;mso-width-alt:4754;width:98pt">
 <col width="84" style="mso-width-source:userset;mso-width-alt:3072;width:63pt">
 <col width="436" style="mso-width-source:userset;mso-width-alt:15945;width:327pt">
 </colgroup><tbody><tr height="20" style="height:15.0pt">
  <td height="20" class="xl6722490" align="left" width="130" style="height:15.0pt;
  width:98pt;font-size:11.0pt;color:black;font-weight:700;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  border-top:.5pt solid black;border-right:none;border-bottom:.5pt solid black;
  border-left:none">Data Source</td>
  <td class="xl6722490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:700;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;border-top:.5pt solid black;
  border-right:none;border-bottom:.5pt solid black;border-left:none">Purpose</td>
  <td class="xl6722490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:700;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;border-top:.5pt solid black;
  border-right:none;border-bottom:.5pt solid black;border-left:none">Description
  and Full Name</td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/App.cs">App</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Organize</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Provides each content-type on the out-stream, so that you can
  use ds["any-type-name"] as if there was a table for each
  type.<br>
    <font class="font522490">ToSic.Eav.DataSources.App</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/AttributeFilter.cs">AttributeFilter</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Modify Data</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Removes properties on the
  entities, typically before you stream it to JSON, so that only the fields you
  want are transmitted .<br>
    <font class="font522490">ToSic.Eav.DataSources.AttributeFilter</font></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6522490" align="left" width="130" style="height:30.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/CsvDataSource.cs">CsvDataSource</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Get Data</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Lets you read a CSV file and provide the data as Entities for
  further use.<br>
    <font class="font522490">ToSic.Eav.DataSources.CsvDataSource</font></td>
 </tr>
 <tr height="80" style="height:60.0pt">
  <td height="80" class="xl6522490" align="left" width="130" style="height:60.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/DataTableDataSource.cs">DataTable
  DataSource</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Get Data</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Lets you convert a .net DataTable
  object into a DataSource. This is great for when you find it easier to
  generate a DataTable, and this will auto-provide it as a stream.<br>
    <font class="font522490">ToSic.Eav.DataSources.DataTableDataSource</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/DeferredPipelineQuery.cs">Deferred
  Pipeline Query</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">internal use</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">This is used internally, because it will auto-generate an
  entire query-pipeline from configuration and query it, but only if
  accessed.<br>
    <font class="font522490">ToSic.Eav.DataSources.DeferredPipelineQuery</font></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6522490" align="left" width="130" style="height:30.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/EntityIdFilter.cs">EntityIdFilter</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Filter</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Return only 0, 1 or more items
  which fit the IDs in the string provided.<br>
    <font class="font522490">ToSic.Eav.DataSources.EntityIdFilter</font></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6522490" align="left" width="130" style="height:30.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/EntityTypeFilter.cs">EntityTypeFilter</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Filter</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Returns only items which are of a certain content-type.<br>
    <font class="font522490">ToSic.Eav.DataSources.EntityTypeFilter</font></td>
 </tr>
 <tr height="80" style="height:60.0pt">
  <td height="80" class="xl6522490" align="left" width="130" style="height:60.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/OwnerFilter.cs">OwnerFilter</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Filter</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Returns only items which are
  "owned" = created by a specific person. Great for tools where the
  users have their own data / registrations which they can still modify.<br>
    <font class="font522490">ToSic.Eav.DataSources.OwnerFilter</font></td>
 </tr>
 <tr height="80" style="height:60.0pt">
  <td height="80" class="xl6522490" align="left" width="130" style="height:60.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/Paging.cs">Paging</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Special</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Returns only a specific amount of items after skiping another
  amount; also provides a stream telling you how many items / pages are in the
  stream, to let you assemble a pager UI element<br>
    <font class="font522490">ToSic.Eav.DataSources.Paging</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/PassThrough.cs">PassThrough</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">internal use</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">This data source doesn't actually
  do anything - it just lets the data on the in to the out. For internal and
  testing stuff. <br>
    <font class="font522490">ToSic.Eav.DataSources.PassThrough</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/ExternalDataDataSource.cs">ExternalData
  DataSource</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">internal use</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">This is a base-class for all kinds of external data sources
  (like Csv…) because it provides more information related to enabling cachning
  etc.<br>
    <font class="font522490">ToSic.Eav.DataSources.ExternalDataDataSource</font></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6522490" align="left" width="130" style="height:30.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/BaseDataSource.cs">BaseDataSource</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">internal use</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">This is just the very bottom base
  class.<br>
    <font class="font522490">ToSic.Eav.DataSources.BaseDataSource</font></td>
 </tr>
 <tr height="100" style="height:75.0pt">
  <td height="100" class="xl6522490" align="left" width="130" style="height:75.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/PublishingFilter.cs">PublishingFilter</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Filter</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">This is part of the "Unpublished-Data" concept. Since
  each item could be either published or draft, this helps you show the correct
  ones for the current user based on his edit-rights. It's automatically in the
  default pipeline, unless you explicitly don't want it. <br>
    <font class="font522490">ToSic.Eav.DataSources.PublishingFilter</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/RelationshipFilter.cs">RelationshipFilter</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Filter</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">This helps you find items which
  are related to another item - like "All Books by Author Daniel
  Mettler"<br>
    <font class="font522490">ToSic.Eav.DataSources.RelationshipFilter</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/SqlDataSource.cs">SqlDataSource</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Get Data</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">This lets you get data from any SQL data base. It also has
  powerful script-injection protection, so messy parameters won't hurt
  it.<br>
    <font class="font522490">ToSic.Eav.DataSources.SqlDataSource</font></td>
 </tr>
 <tr height="80" style="height:60.0pt">
  <td height="80" class="xl6522490" align="left" width="130" style="height:60.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/StreamFallback.cs">StreamFallback</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Choose Data</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Use this to choose from multiple
  in-streams which data to show. It will use all the in-streams sorted A-Z, and
  return the first stream which can deliver data. The remaining streams will
  not be queried. <br>
    <font class="font522490">ToSic.Eav.DataSources.StreamFallback</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/ValueFilter.cs">ValueFilter</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Filter</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Returns all items where a specified property matches the
  filter. Very powerfull, with filters like contains, between, etc.<br>
    <font class="font522490">ToSic.Eav.DataSources.ValueFilter</font></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6522490" align="left" width="130" style="height:30.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/ValueSort.cs">ValueSort</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Sort</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Sorts the items in the stream
  asc/desc based on a property. <br>
    <font class="font522490">ToSic.Eav.DataSources.ValueSort</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/Caches/CacheAllStreams.cs">CacheAllStreams</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Caching</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Every stream on this "In" are also available on the
  "Out" but cached a certain amount of time or till the upstream
  source is invalidated. <br>
    <font class="font522490">ToSic.Eav.DataSources.Caches.CacheAllStreams</font></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6522490" align="left" width="130" style="height:30.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/Caches/BaseCache.cs">BaseCache</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">internal use</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">The base class for all system
  caches (QuickCache, FarmCache, etc.)<br>
    <font class="font522490">ToSic.Eav.DataSources.Caches.BaseCache</font></td>
 </tr>
 <tr height="40" style="height:30.0pt">
  <td height="40" class="xl6522490" align="left" width="130" style="height:30.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/Caches/QuickCache.cs">QuickCache</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">internal use</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">The quick and simple cache used by default internally.<br>
    <font class="font522490">ToSic.Eav.DataSources.Caches.QuickCache</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/2sxc/blob/master/Environment/Dnn7/DataSources/DnnFormAndList.cs">Dnn
  FormAndList</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Get Data</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Will let you access Form-And-List
  aka UDT (Universal Data Table) data.<br>
    <font class="font522490">ToSic.SexyContent.Environment.Dnn7.<br>
    DataSources.DnnFormAndList</font></td>
 </tr>
 <tr height="80" style="height:60.0pt">
  <td height="80" class="xl6522490" align="left" width="130" style="height:60.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/2sxc/blob/master/Environment/Dnn7/DataSources/DnnSqlDataSource.cs">DnnSql
  DataSource</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">Get Data</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">SqlDataSource with predefines the DB to be the DNN-DB and
  nothing else, based on the SqlDataSource<br>
    <font class="font522490">ToSic.SexyContent.Environment.Dnn7.<br>
    DataSources.DnnSqlDataSource</font></td>
 </tr>
 <tr height="80" style="height:60.0pt">
  <td height="80" class="xl6522490" align="left" width="130" style="height:60.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri"><a href="https://github.com/2sic/2sxc/blob/master/SexyContent/DataSources/ModuleDataSource.cs">Module
  DataSource</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Get Data</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri">Will get the content-items
  assigned to a DNN-Module. This is used internally on each view, but can also
  be used when using module-data to configure a query. <br>
    <font class="font522490">ToSic.SexyContent.DataSources.ModuleDataSource</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none"><a href="https://github.com/2sic/2sxc/blob/master/SexyContent/DataSources/ViewDataSource.cs">ViewDataSource</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">internal use</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none">This is technically just the target of a pipeline, which is
  then routed to the Razor/Token View. Basically just does a full pass-through.
  <br>
    <font class="font522490">ToSic.SexyContent.DataSources.ViewDataSource</font></td>
 </tr>
 <tr height="60" style="height:45.0pt">
  <td height="60" class="xl6522490" align="left" width="130" style="height:45.0pt;
  width:98pt;font-size:11.0pt;color:#0563C1;font-weight:400;text-decoration:
  underline;text-underline-style:single;text-line-through:none;font-family:
  Calibri;border-top:none;border-right:none;border-bottom:.5pt solid black;
  border-left:none"><a href="https://github.com/2sic/2sxc/blob/master/Environment/Dnn7/DataSources/DnnUserProfileDataSource.cs">DnnUserProfile
  DataSource</a></td>
  <td class="xl6622490" align="left" width="84" style="width:63pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;border-top:none;border-right:none;
  border-bottom:.5pt solid black;border-left:none">Get Data</td>
  <td class="xl6622490" align="left" width="436" style="width:327pt;font-size:11.0pt;
  color:black;font-weight:400;text-decoration:none;text-underline-style:none;
  text-line-through:none;font-family:Calibri;border-top:none;border-right:none;
  border-bottom:.5pt solid black;border-left:none">Get DNN users and profiles
  to create user directories, details-pages etc.<br>
    <font class="font522490">ToSic.SexyContent.Environment.Dnn7.<br>
    DataSources.DnnUserProfileDataSource</font></td>
 </tr>
 <!--[if supportMisalignedColumns]-->
 <tr height="0" style="display:none">
  <td width="130" style="width:98pt"></td>
  <td width="84" style="width:63pt"></td>
  <td width="436" style="width:327pt"></td>
 </tr>
 <!--[endif]-->
</tbody></table>

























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
[vqd]: http://2sxc.org/en/Learn/Visual-Query-Designer