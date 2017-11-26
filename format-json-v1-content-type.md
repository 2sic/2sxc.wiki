
# Format: JSON Content-Types (9.7) 

## Purpose / Description
JSON based content-types are type-definitions which are stored as JSON. As of now we're using it to provide system-level types to the application (see [Concepts - file provided content-types](Concept-file provided-content-types)) and for various automated testing. 

## Format V1
### Description
1. As of now, it's using a envolope to package everything and includes a minimal header to ensure we know it's [V1](Format-json-v1). 
2. It then contains a `ContentType` node containing 
   1. various identification and description
   1. content-type metadata (array of entities) 
   1. attributes (array)
3. the attributes themselves again contain a minimal information + metadata items (entities)
4. note that the attribute order is relevant

### Example
This example is an extract of the Config Content-Type to manage the SqlDataSource (will be releasen in 2sxc 9.8 with more help-text etc.):

```json
{
  "_": { "V": 1 },
  "ContentType": {
    "Id": "|Config ToSic.Eav.DataSources.SqlDataSource",
    "Name": "|Config ToSic.Eav.DataSources.SqlDataSource",
    "Scope": "System",
    "Description": "todo",
    "Attributes": [
      {
        "Name": "Title",
        "Type": "String",
        "IsTitle": true,
        "Metadata": [
          {
            "Id": 0,
            "Version": 1,
            "Guid": "00000000-0000-0000-0000-000000000000",
            "Type": {
              "Name": "@All",
              "Id": "@All"
            },
            "Attributes": {
              "String": {
                "DefaultValue": { "*": "Sql Query" },
                "InputType": { "*": "string-default" }
              },
              "Boolean": { "VisibleInEditUI": { "*": true } }
            }
          }
        ]
      },
      {
        "Name": "ConnectionGroup",
        "Type": "Empty",
        "IsTitle": false,
        "Metadata": [
          {
            "Id": 0,
            "Version": 1,
            "Guid": "00000000-0000-0000-0000-000000000000",
            "Type": {
              "Name": "@All",
              "Id": "@All"
            },
            "Attributes": {
              "String": {
                "DefaultValue": { "*": "" },
                "InputType": { "*": "empty-default" }
              },
              "Boolean": { "VisibleInEditUI": { "*": true } }
            }
          }
        ]
      },
      {
        "Name": "ConnectionStringName",
        "Type": "String",
        "IsTitle": false,
        "Metadata": [
          {
            "Id": 0,
            "Version": 1,
            "Guid": "00000000-0000-0000-0000-000000000000",
            "Type": {
              "Name": "@All",
              "Id": "@All"
            },
            "Attributes": {
              "String": {
                "DefaultValue": { "*": "SiteSqlServer" },
                "InputType": { "*": "string-default" }
              },
              "Boolean": { "VisibleInEditUI": { "*": true } }
            }
          }
        ]
      },
      ...
      {
        "Name": "SelectCommand",
        "Type": "String",
        "IsTitle": false,
        "Metadata": [
          {
            "Id": 0,
            "Version": 1,
            "Guid": "00000000-0000-0000-0000-000000000000",
            "Type": {
              "Name": "@All",
              "Id": "@All"
            },
            "Attributes": {
              "String": {
                "DefaultValue": { "*": "/****** Script for SelectTopNRows command from SSMS  ******/\r\nSELECT TOP (1000) PortalId as EntityId, HomeDirectory as EntityTitle\r\n      ,[PortalID]\r\n      ,[ExpiryDate]\r\n      ,[AdministratorRoleId]\r\n      ,[GUID]\r\n      ,[DefaultLanguage]\r\n      ,[HomeDirectory]\r\n      ,[CreatedOnDate]\r\n      ,[PortalGroupID]\r\n  FROM [Portals]\r\n  Where ExpiryDate is null" },
                "InputType": { "*": "string-default" }
              },
              "Boolean": { "VisibleInEditUI": { "*": true } }
            }
          },
          {
            "Id": 0,
            "Version": 1,
            "Guid": "00000000-0000-0000-0000-000000000000",
            "Type": {
              "Name": "@string-default",
              "Id": "@string-default"
            },
            "Attributes": { "Number": { "RowCount": { "*": 10.0 } } }
          }
        ]
      }
      ...
    ],
    "Metadata": []
  }
}
```


## Limitations
As of now (2sxc 9.7) the system will pick up the content-types stored there and everything works. BUT there is no built-in mechanism to edit these. We (2sic) can easily create content-types in a normal 2sxc and export them to json for this purpose, but as of now there is no GUI to do so. 

This should not affect you, as it's not meant to be managed by anybody else than us as of now. 

## Read also
[//]: # "Additional links - often within this documentation, but can also go elsewhere"

* [Format: Json V1](Format-json-v1)
* [Concepts: file provided content-types](Concept-File-Provided-Content-Types)

## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Added in 2sxc 9.7

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
