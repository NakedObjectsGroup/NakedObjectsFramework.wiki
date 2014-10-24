# The Naked Objects Framework
Naked Objects is a .NET framework that implements the ['naked objects pattern'](http://en.wikipedia.org/wiki/Naked_objects). It takes a domain object model, written as POCOs but following a few very simple conventions, and dynamically creates one or more complete interfaces for it, using reflection (not 'code generation' or 'scaffolding'). It is highly effective in support of **Domain-Driven Design**, **OO Modelling**, and/or **Agile Development**. Persistence is handled by Microsoft's Entity Framework.

## Naked Objects MVC
Naked Objects MVC builds upon the core framework to create a complete web-based user interface, using *ASP.NET MVC*. The generic user interface may be customised via the .CSS, by adding custom views, or custom controllers, as needed.

## Restful Objects for .NET
This also builds upon the core framework to create a complete RESTful API to your domain model that conforms to the [Restful Objects specification](http://restfulobjects.org). There are already a number of frameworks for creating both beskpoke and generic user interfaces to run against any Restful Objects API.  We particularly recommend [Spiro](https://github.com/SpiroLibraries) (Single Page Interface for Restful Objects).

## Getting started
There is a comprehensive Developer Manual for the Naked Objects Framework, download it as a .docx from [here](https://github.com/NakedObjectsGroup/NakedObjectsFramework/blob/6aadec10146d007067baeeeb302fb135c869d3b8/Documentation/DeveloperManual.docx?raw=true)

At the start of the manual, under 'Writing your first Naked Objects application' is a very simple worked example.

For help, and to view future development plans, please visit the [Naked Objects Forum] (  http://nakedobjectsforum.azurewebsites.net/)