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

<table border="0" cellpadding="0" cellspacing="0" width="1243" style="border-collapse:
 collapse;table-layout:fixed;width:933pt">
 <colgroup><col width="158" style="mso-width-source:userset;mso-width-alt:5778;width:119pt">
 <col width="163" style="mso-width-source:userset;mso-width-alt:5961;width:122pt">
 <col width="412" style="mso-width-source:userset;mso-width-alt:15067;width:309pt">
 <col width="382" style="mso-width-source:userset;mso-width-alt:13970;width:287pt">
 <col width="64" span="2" style="width:48pt">
 </colgroup><tbody><tr height="20" style="height:15.0pt">
  <td height="20" class="xl65" width="158" style="height:15.0pt;width:119pt;
  font-size:11.0pt;color:black;font-weight:700;text-decoration:none;text-underline-style:
  none;text-line-through:none;font-family:Calibri;border-top:.5pt solid black;
  border-right:none;border-bottom:.5pt solid black;border-left:none">DataSource</td>
  <td class="xl65" width="163" style="width:122pt;font-size:11.0pt;color:black;
  font-weight:700;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:.5pt solid black;border-right:none;
  border-bottom:.5pt solid black;border-left:none">Purpose</td>
  <td class="xl65" width="412" style="width:309pt;font-size:11.0pt;color:black;
  font-weight:700;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:.5pt solid black;border-right:none;
  border-bottom:.5pt solid black;border-left:none">Description</td>
  <td class="xl65" width="382" style="width:287pt;font-size:11.0pt;color:black;
  font-weight:700;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:.5pt solid black;border-right:none;
  border-bottom:.5pt solid black;border-left:none">Full Name</td>
  <td width="64" style="width:48pt"></td>
  <td width="64" style="width:48pt"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/App.cs" target="_parent">App</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Organize</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Provides each content-type on
  the out-stream, so that you can use<span style="display:none">
  ds["any-type-name"] as if there was a table for each type.</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.App</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/AttributeFilter.cs" target="_parent">AttributeFilter</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Modify
  Data</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Removes
  properties on the entities, typically before you stream it <span style="display:none">to JSON, so that only the fields you want are
  transmitted .</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.AttributeFilter</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/CsvDataSource.cs" target="_parent">CsvDataSource</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Get Data</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Lets you read a CSV file and
  provide the data as Entities for further <span style="display:none">use.</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.CsvDataSource</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/DataTableDataSource.cs" target="_parent">DataTableDataSource</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Get
  Data</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Lets
  you convert a .net DataTable object into a DataSource. This is <span style="display:none">great for when you find it easier to generate a
  DataTable, and this will auto-provide it as a stream.</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.DataTableDataSource</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/DeferredPipelineQuery.cs" target="_parent">DeferredPipelineQuery</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">internal use</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">This is used internally, because
  it will auto-generate an entire que<span style="display:none">ry-pipeline
  from configuration and query it, but only if accessed.</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.DeferredPipelineQuery</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/EntityIdFilter.cs" target="_parent">EntityIdFilter</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Filter</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Return
  only 0, 1 or more items which fit the IDs in the string provid<span style="display:none">ed.</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.EntityIdFilter</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/EntityTypeFilter.cs" target="_parent">EntityTypeFilter</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Filter</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Returns only items which are of
  a certain content-type.</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.EntityTypeFilter</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/OwnerFilter.cs" target="_parent">OwnerFilter</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Filter</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Returns
  only items which are "owned" = created by a specific pers<span style="display:none">on. Great for tools where the users have their own data
  / registrations which they can still modify.</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.OwnerFilter</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/Paging.cs" target="_parent">Paging</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Special</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Returns only a specific amount
  of items after skiping another amo<span style="display:none">unt; also
  provides a stream telling you how many items / pages are in the stream, to
  let you assemble a pager UI element</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.Paging</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/PassThrough.cs" target="_parent">PassThrough</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">internal
  use</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">This
  data source doesn't actually do anything - it just lets the data <span style="display:none">on the in to the out. For internal and testing
  stuff.<span style="mso-spacerun:yes">&nbsp;</span></span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.PassThrough</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/ExternalDataDataSource.cs" target="_parent">ExternalDataDataSource</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">internal use</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">This is a base-class for all
  kinds of external data sources (like Csv…)<span style="display:none"> because
  it provides more information related to enabling cachning etc.</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.ExternalDataDataSource</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/BaseDataSource.cs" target="_parent">BaseDataSource</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">internal
  use</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">This is
  just the very bottom base class.</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.BaseDataSource</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/PublishingFilter.cs" target="_parent">PublishingFilter</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Filter</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">This is part of the
  "Unpublished-Data" concept. Since each item co<span style="display:none">uld be either published or draft, this helps you show
  the correct ones for the current user based on his edit-rights. It's
  automatically in the default pipeline, unless you explicitly don't want
  it.<span style="mso-spacerun:yes">&nbsp;</span></span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.PublishingFilter</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/RelationshipFilter.cs" target="_parent">RelationshipFilter</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Filter</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">This
  helps you find items which are related to another item - like "<span style="display:none">All Books by Author Daniel Mettler"</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.RelationshipFilter</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/SqlDataSource.cs" target="_parent">SqlDataSource</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Get Data</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">This lets you get data from any
  SQL data base. It also has powerful <span style="display:none">script-injection
  protection, so messy parameters won't hurt it.</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.SqlDataSource</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/StreamFallback.cs" target="_parent">StreamFallback</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Choose
  Data</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Use
  this to choose from multiple in-streams which data to show. It <span style="display:none">will use all the in-streams sorted A-Z, and return the
  first stream which can deliver data. The remaining streams will not be
  queried.<span style="mso-spacerun:yes">&nbsp;</span></span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.StreamFallback</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/ValueFilter.cs" target="_parent">ValueFilter</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Filter</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Returns all items where a
  specified property matches the filter. Ve<span style="display:none">ry
  powerfull, with filters like contains, between, etc.</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.ValueFilter</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/ValueSort.cs" target="_parent">ValueSort</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Sort</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Sorts
  the items in the stream asc/desc based on a property.<span style="mso-spacerun:yes">&nbsp;</span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.ValueSort</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/Caches/CacheAllStreams.cs" target="_parent">CacheAllStreams</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Caching</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Every stream on this
  "In" are also available on the "Out" but cache<span style="display:none">d a certain amount of time or till the upstream source
  is invalidated.<span style="mso-spacerun:yes">&nbsp;</span></span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.Caches.CacheAllStreams</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/Caches/BaseCache.cs" target="_parent">BaseCache</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">internal
  use</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">The
  base class for all system caches (QuickCache, FarmCache, etc.)</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.Eav.DataSources.Caches.BaseCache</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/eav-server/blob/master/ToSic.Eav.DataSources/Caches/QuickCache.cs" target="_parent">QuickCache</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">internal use</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">The quick and simple cache used
  by default internally.</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.Eav.DataSources.Caches.QuickCache</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/2sxc/blob/master/Environment/Dnn7/DataSources/DnnFormAndList.cs" target="_parent">DnnFormAndList</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Get
  Data</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Will
  let you access Form-And-List aka UDT (Universal Data Table) d<span style="display:none">ata.</span></td>
  <td colspan="2" style="mso-ignore:colspan;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri">ToSic.SexyContent.Environment.Dnn7.DataSources.DnnFormAndList</td>
  <td></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/2sxc/blob/master/Environment/Dnn7/DataSources/DnnSqlDataSource.cs" target="_parent">DnnSqlDataSource</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">Get Data</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">SqlDataSource with predefines
  the DB to be the DNN-DB and nothi<span style="display:none">ng else, based on
  the SqlDataSource</span></td>
  <td colspan="2" style="mso-ignore:colspan;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.SexyContent.Environment.Dnn7.DataSources.DnnSqlDataSource</td>
  <td></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri"><a href="https://github.com/2sic/2sxc/blob/master/SexyContent/DataSources/ModuleDataSource.cs" target="_parent">ModuleDataSource</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Get
  Data</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">Will
  get the content-items assigned to a DNN-Module. This is used<span style="display:none"> internally on each view, but can also be used when
  using module-data to configure a query.<span style="mso-spacerun:yes">&nbsp;</span></span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri">ToSic.SexyContent.DataSources.ModuleDataSource</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;background:#D9D9D9;mso-pattern:
  #D9D9D9 none"><a href="https://github.com/2sic/2sxc/blob/master/SexyContent/DataSources/ViewDataSource.cs" target="_parent">ViewDataSource</a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">internal use</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">This is technically just the
  target of a pipeline, which is then route<span style="display:none">d to the
  Razor/Token View. Basically just does a full pass-through.<span style="mso-spacerun:yes">&nbsp;</span></span></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  background:#D9D9D9;mso-pattern:#D9D9D9 none">ToSic.SexyContent.DataSources.ViewDataSource</td>
  <td colspan="2" style="mso-ignore:colspan"></td>
 </tr>
 <tr height="20" style="height:15.0pt">
  <td height="20" class="xl66" style="height:15.0pt;font-size:11.0pt;color:#0563C1;
  font-weight:400;text-decoration:underline;text-underline-style:single;
  text-line-through:none;font-family:Calibri;border-top:none;border-right:none;
  border-bottom:.5pt solid black;border-left:none"><a href="https://github.com/2sic/2sxc/blob/master/Environment/Dnn7/DataSources/DnnUserProfileDataSource.cs" target="_parent">DnnUserProfileDataSourc<span style="display:none">e</span></a></td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  border-top:none;border-right:none;border-bottom:.5pt solid black;border-left:
  none">Get Data</td>
  <td style="font-size:11.0pt;color:black;font-weight:400;text-decoration:none;
  text-underline-style:none;text-line-through:none;font-family:Calibri;
  border-top:none;border-right:none;border-bottom:.5pt solid black;border-left:
  none">Get DNN users and profiles to create user directories, details-page<span style="display:none">s etc.</span></td>
  <td colspan="3" style="mso-ignore:colspan;font-size:11.0pt;color:black;
  font-weight:400;text-decoration:none;text-underline-style:none;text-line-through:
  none;font-family:Calibri;border-top:none;border-right:none;border-bottom:
  .5pt solid black;border-left:none">ToSic.SexyContent.Environment.Dnn7.DataSources.DnnUserProfileDataSource</td>
 </tr>
 <!--[if supportMisalignedColumns]-->
 <tr height="0" style="display:none">
  <td width="158" style="width:119pt"></td>
  <td width="163" style="width:122pt"></td>
  <td width="412" style="width:309pt"></td>
  <td width="382" style="width:287pt"></td>
  <td width="64" style="width:48pt"></td>
  <td width="64" style="width:48pt"></td>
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