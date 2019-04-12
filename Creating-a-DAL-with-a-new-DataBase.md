Here we are going to design a simple party organizer database and generate the DAL for it.
<br>
In the first step we will start with the concept of the Designers project of the solution (named **PartyOrganiser**) we want.
<br>
Then we will explain how configurations file works (files with *.syConf.json* extensions) and the concept behind.
<br>
Eventually we will see the generated code by Ribosome with this two simple concepts.

## Designers Project

This project contains the edmx file (here BusinessModel.edmx ie. the DB's data-model) of the database we are going to create.

![Party Organiser Data Model Edmx](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/PartyOrganiserDataModelEdmx.jpg)

In this project you need to reference our nuget package (available in this github)  in order to work with Ribosome :
<br>
SynodeTechnologies.BPMToolkit.Common.DesignerTools

![Party Organiser Designer Synode Designer Tool Nuget](https://github.com/synodetechnologies/Ribosome/blob/master/img/PartyOrganiserDesignerSynodeDesignerToolNuget.JPG)

Now let's see the edmx file.

### DataModel

The edmx file describe the tables, theirs columns and theirs relationships, like every entity-relationship model you know.
We will not comment it, as it describe himself.
<br>
If you need to know how to create and edmx file with Visual Studio go [there](https://docs.microsoft.com/en-us/ef/ef6/modeling/designer/workflows/model-first) and do only the part 1 and 2!

![Party Organizer Data Model](https://github.com/synodetechnologies/Ribosome/blob/master/img/PartyOrganizerDataModel.JPG)

## Configuration Files

Now it's the part where thing becomes interesting, Ribosome let you architect where you want him to deliver your DAL classes.
<br>
Every file ending by *.syConf.json* is a needed configuration where you tell Ribosome what you want to generate. Let's take an simple file in the project BusinessObjects.

![Party Organizer Solution Structure New D A L](https://github.com/synodetechnologies/Ribosome/blob/master/img/PartyOrganizerSolutionStructure_NewDAL.JPG)

As you can see, whe have a file name _BusinessObjects.syConf.json here is what it's written in :

```json
{
  "command": "BusinessObjects",
  "edmxFile": "..\\Designers\\BusinessModel.edmx",
  "namespace": "PartyOrganiser.BusinessObjects"
}
```

What does it mean?

* command : it's the command name called by the _BusinessObjects.syConf.json, "BusinessObjects" is the command to generate the BusinessObject classes
* edmxFile : it's our DataModel relative location, the command need to know where to find this file in order to generate the classes.
* namespace : the namespace you want for the generated classes, by convention we have to respect the folder solution and project names, so its PartyOrganiser.BusinessObjects

Every *syConf.json* file works like this, some need more informations (like dependancies), some less, let's see the file _DbContainer.syConf.json that generate the DataContext classes :

```json
{
	"command": "DataContext",
	"edmxFile": "..\\..\\Designers\\BusinessModel.edmx",
	"namespace": "PartyOrganiser.DataLayer.Entities",
	"dataModelCreatorsNamespace": "PartyOrganiser.DataLayer.Entities",
	"useAuditTrail": true,
	"dataObjectsNamespace": "PartyOrganiser.DataObjects",
	"auditTrailObjectsNamespace": "PartyOrganiser.DataLayer.Entities",
	"modelerInterfacesNamespace": "PartyOrganiser.DataLayer.Modelers.Abstracts"
}
```

You can configure them as you want.
<br>
All the attributes and their meaning are described [here](../../docs/syConfDescription.markdown).
<br>
All the needed commands for the DAL generation are listed [here](../../docs/DALGenerationCommands.markdown).

## Code generated<a name="code-generated"></a>

Now that the generation is done, eventually you need to assign the needed references between the projects.
<br>
When it's done you can compile the solution and you have a working DAL for PartyOrganiser!
<br>
Here some generated classes :
[Party Business object](CodeSample/PartyBO.markdown)
## Example code Startup.cs
In this tutorial we are working with and AspNetCore, EntityFrameworkCore so here's the code you need in order to register the dataContext and create the database in the Startup.cs class :

```c#
...
public virtual void ConfigureServices(IServiceCollection services)
{
	...
	//Register the DBContext
	this.RegisterTypes(services);
	...
}
...
public void Configure(IApplicationBuilder app, IHostingEnvironment env, IServiceProvider serviceProvider)
{
	...
	//Create the DB, erase the previous one if it exist!
	CreateDB(serviceProvider);
	...
}
...
protected void RegisterTypes(IServiceCollection services)
{
	services.AddDbContext<BusinessModelContainer>(
	optionsBuilder => optionsBuilder.UseSqlServer("Data Source=127.0.0.1;Initial Catalog=MyDBCatalog;User ID=Login;Password=Password"),
	ServiceLifetime.Transient);
	services.AddSingleton<IDbContextFactory<BusinessModelContainer>, DbContextDefaultFactory<BusinessModelContainer>>();
}
...
private void CreateDB(IServiceProvider serviceProvider)
{
	BusinessModelContainer c = serviceProvider.GetService<BusinessModelContainer>();
	c.Database.EnsureDeleted();
	c.Database.EnsureCreated();
	c.Database.Migrate();
}
...
```

## Next Step

In the next step we're going to see how to generate a DAL from an existing DB, we will use AdventureWorks!

[Creating a DAL from existing DataBase](https://github.com/synodetechnologies/Ribosome/wiki/Generating-a-DAL-with-an-existing-DataBase)