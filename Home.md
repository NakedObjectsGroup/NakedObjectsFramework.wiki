# The Naked Objects Framework
Naked Objects is a .NET framework that takes a domain object model, written as POCOs but following a few very simple conventions, and dynamically creates one or more complete interfaces for it, using reflection (not 'code generation' or 'scaffolding'). It is highly effective in support of **Domain-Driven Design**, **OO Modelling**, and/or **Agile Development**. Persistence is handled by Microsoft's Entity Framework  -  or you may write your own custom persistor.

## Naked Objects MVC
Naked Objects MVC builds upon the core framework to create a complete web-based user interface, using *ASP.NET MVC*. The generic user interface may be customised via the .CSS, by adding custom views, or custom controllers, as needed.

## Restful Objects for .NET
This also builds upon the core framework to create a complete RESTful API to your domain model that conforms to the [Restful Objects specification](http://restfulobjects.org). There are already a number of frameworks for creating both beskpoke and generic user interfaces to run against any Restful Objects API.  We particularly recommend [Spiro](https://github.com/NakedObjectsGroup/spiro/wiki) (Single Page Interface for Restful Objects), if only because it is authored by the same team as Naked Objects and Restful Objects for .NET

## Getting started
Unless you specifically want to build or modify the framework, we recommend that you install the framework using [NuGet](http://nuget.codeplex.com/) - search the Official NuGet Package Source for 'NakedObjects'. The following links show you which of the packages to use where, and how to get started.

Before starting, please check the [System Requirements].

### Naked Objects MVC:
* *Installing and Running the Sample application*. [Download the complete AdventureWorks Sample Application solution (from the Downloads tab).
* *Developing an application (from scratch) with Naked Objects, using the 'Code First' approach*. Watch the [video](http://youtu.be/VWE75KZ0xzU) or download and run the Code First Example solution (from the Downloads tab).
* *Customising the default User Interface* [video](http://youtu.be/uoWN9W8RtMc)

### Restful Objects:
* [A very simple 'code first' example](http://youtu.be/dY_ctPdCMRA) _Sorry, since the release of v1.0.0, this video is out of date in terms of how the Code First configuration is specified in the Run class. Please refer to the Developer Manual. We will update the videos soon._
*  [A more complex example using the AdventureWorks database](http://youtu.be/bR6Z4pCaEN0)
There is also a comprehensive Application Developer Manual (from the Downloads tab).

[Subscribe to our mailing list](http://nakedobjects.list-manage.com/subscribe?u=ccb4176059a210eac65fa4e62&id=a7ee918f46) to receive updates.