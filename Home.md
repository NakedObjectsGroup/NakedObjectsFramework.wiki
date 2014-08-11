# The Naked Objects Framework
Naked Objects is a .NET framework that takes a domain object model, written as POCOs but following a few very simple conventions, and dynamically creates one or more complete interfaces for it, using reflection (not 'code generation' or 'scaffolding'). It is highly effective in support of **Domain-Driven Design**, **OO Modelling**, and/or **Agile Development**. Persistence is handled by Microsoft's Entity Framework  -  or you may write your own custom persistor.

## Naked Objects MVC
Naked Objects MVC builds upon the core framework to create a complete web-based user interface, using *ASP.NET MVC*. The generic user interface may be customised via the .CSS, by adding custom views, or custom controllers, as needed.

## Restful Objects for .NET
This also builds upon the core framework to create a complete RESTful API to your domain model that conforms to the [Restful Objects specification](http://restfulobjects.org). There are already a number of frameworks for creating both beskpoke and generic user interfaces to run against any Restful Objects API.  We particularly recommend [Spiro](https://github.com/NakedObjectsGroup/spiro/wiki) (Single Page Interface for Restful Objects), if only because it is authored by the same team as Naked Objects and Restful Objects for .NET

## Getting started
Follow these steps to write your first ultra-simple Naked Objects application, featuring one simple domain class only:

1. Using Visual Studio 2013 (Express version is fine) create a new ASP.NET Web Application project called, say, MyWebApp, using the MVC template.
2.	Install the NuGet Package NakedObjects.Mvc-FileTemplates, selecting Yes To All when asked if you wish to overwrite existing files.
3.	In the Models folder add a new class Customer as follows. Note that all properties in a Naked Objects application must be virtual. ([Hidden] specifies that this property is not for display on the user interface and [Title] specifes that the value of the property should be displayed in the Tab.)

    public class Customer {   
      [Hidden]        
      public virtual int Id { get; set; } 
    
      [Title]
      public virtual string Name { get; set; }        
    }

4.	Create a DbContext object as follows. (This is standard Entity Framework Code First coding.)
using System.Data.Entity;

    public class MyDbContext : DbContext {
      public DbSet<Customer> Customers { get; set; }
    }

5.	In the App_Start folder find the RunWeb class and edit two members as follows. First, the MenuServices property which defines the services to be shown on the main menu. (NakedObjects.Services.SimpleRepository is a ready-made class for early-stage prototyping only.)

    protected override IServicesInstaller MenuServices {
      get {
        return new ServicesInstaller(
          new SimpleRepository<Customer>());
    }

Second, the Persistor property, in which we need to specify the DbContext(s) that it needs to inspect:

protected override IObjectPersistorInstaller Persistor {
    get
    {
	 var installer = new EntityPersistorInstaller();
	 installer.UsingCodeFirstContext(() => new MyDbContext());
        return installer;
    }
}

Run the project.  Using the actions on the Customers menu, try creating and retrieving Customer objects.

There is a comprehensive Developer Manual as a Word doc in the source code under: Documentation