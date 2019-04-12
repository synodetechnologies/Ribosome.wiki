Here we will see how we can generated a DAL from an existing DataBase, for this sample we are going to use the AdventureWorks DataBase provided by Microsoft.
<br>
You need to have understand the [previous step](https://github.com/synodetechnologies/Ribosome/wiki/Creating-a-DAL-with-a-new-DataBase).

## Designers Project

We've imported the AdventureWorks in our DataBase(needed details are [here](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-2017)), note that we've deletde a geographic column for the purpose of this sample.
<br>
Then we've generated the edmx file from the DataBase.
<br>
If you don't know how to do it, go [there](https://docs.microsoft.com/en-us/ef/ef6/modeling/designer/workflows/database-first), you likely need to start at the part 3, if your database already exist. 

![Adventure Works Data Model](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/AdventureWorksDataModel.JPG)

As you can see the data-model is heavy, a lot of tables, relationhisps and columns, imagine writting a DAL for this with your own hands :)

## Configuration

Configuration sample (the same from the [previous step](https://github.com/synodetechnologies/Ribosome/wiki/Creating-a-DAL-with-a-new-DataBase#configuration-files))

![Party Organizer Solution Structure New D A L](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/PartyOrganizerSolutionStructure_NewDAL.JPG)

Like in the previous step you're now ready to tell Ribosome to generate the DAL for AdventureWorks.

## Code generated

The code is here, you need to set the reference between the solution's projects and you are ready to compile your application!

# Next Step

Now we're going to see how we can generate an API Restfull with Ribosome

[Your first API generation](https://github.com/synodetechnologies/Ribosome/wiki/Your-first-API-generation)