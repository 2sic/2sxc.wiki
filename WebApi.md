# ASP.net WebAPI in 2sxc
## Purpose / Description
You can create your own custom WebAPI in 2sxc to allow external systems to interact with your server. 
The setup builds upon the ASP.net WebAPI and DNN WebAPI. It enhances the bootstrapping, and provides you the syntactical goodies in C# known from Razor. 

## How to use
All your WebAPIs are C# files saved in a special folder called **api**. The folder must be in your 2sxc app root, and the files have to end with **...Controller.cs**, as is the convention in ASP.net. A file named **DemoController.cs** could look like:

```c#
   using DotNetNuke.Security;
   using DotNetNuke.Web.Api;
   using ToSic.SexyContent.WebApi;
   using System;
   using System.Collections.Generic;
   using System.Linq;
   using System.Net.Http;
   using System.Web.Http;

   public class DemoController : SxcApiController
   {
	[HttpGet]
	[DnnModuleAuthorize(AccessLevel = SecurityAccessLevel.Anonymous)]
	[ValidateAntiForgeryToken]
	public object Get()
	{
		return new
		{ 
			Data = Sxc.Serializer.Prepare(App.Data["MyData"].List)
		};
	}
   }
```

Our custom controller **DemoController** must have the same name as the file, and extends the **SxcApiController** controller. It has one method that returns all items of the **MyData** data type. Note that the method is decorated with some attributes:
* [HttGet] defines that the method must be invoked with HTTP GET
* [DnnModuleAuthorize(AccessLevel = ...)] defines the permission an invoker must have
* [ValidateAntiForgeryToken] ensures that a security token from the cookies is validated before the mehod is invoked

This custom controller can be called with JavaScript and the **2sxc4ng** API like this: 

```JavaScript
   return $http.get("app-api/Demo/Get").then(function (result) {
         return results.data.Data; 
   });
```

The **2sxc4ng** API ensures that the GET request is send to the correct url.

## Notes and Clarifications
[//]: # "just add your special cases etc. here"
...

## Read also
[//]: # "Additional links - often within this documentation, but can also go elsewhere"
[//]: About get methods and access levels 

## Demo App and further links
[//]: # "Apps which provide sample code using this"

You should find some code examples in this demo App
* todo

More links: [Description of the feature on 2sxc docs](http://2sxc.org/en/docs)

## History
[//]: # "If possible, tell when it was added or modified strongly"

1. Introduced in 2sxc 06.05
2. 

[//]: # "This is a comment - for those who have never seen this"
[//]: # "The following lines are a list of links used in this page, referenced from above"
[CustomizeData]:(Razor-SexyContentWebPage.CustomizeData)
[InstancePurpose]:(Razor-SexyContentWebPage.InstancePurpose)
[CustomizeSearch]:(Razor-SexyContentWebPage.CustomizeSearch)