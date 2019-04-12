In this part we're going to explain what we have to do in order for Ribosome to create a Restfull API.
<br>
Like the DAL part we need to design an edmx file, and have configurations file.

## Designers Project

So we need an edmx file that will contain the API design (here ApiModel.edmx).

![A P I Designers Project](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/API_DesignersProject.jpg)

Of course you also need our nuget package :
<br>
SynodeTechnologies.BPMToolkit.Common.DesignerTools

### ApiModel

This edmx file will tell Ribosome how we want to expose the resources for **PartyOrganiser**

![Party Organizer Api Model](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/PartyOrganizerApiModel.JPG)

But this diagram is a little too complex for understanding the basics right now, so let's start with simples scenario to see how the api generation works.

### An API for exposing books...

   ![A P I Sample1](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/API_sample1.JPG)

This diagram will tell Ribosome to expose 3 resources :
  * Books
  * Category
  * Author

Questions :
  - What api objects Ribosome will generate?
<br>
   For each entity Ribosome will create 4 type of api object : 
     + an api object with all the diagram properties : **normal form**
     + an api object with scalar properties only : **simple form**
     + an api object with all the diagram properties and the HATEOAS links : **normal HATEOAS form**
     + an api object with scalar properties only and the HATEOAS links **simple HATEOAS form**
<br>
    NB : All of this Class will have suffixes : VX (X is the number version) for the normal from, VXSimple for the simple form, VXHATEAOS for the normal HATEAOS form and VXSimpleHATEOAS for the simple HATEOAS form.
<br>
  - What api routes Ribosome will expose?
<br>
   Because in the configuration files whe have set the configuration of the API versioning like this : api/v1, the root route will be : /api/v1/books
<br>
   The relationships in the diagram tell Ribosome that a book have a Category and an author so 2 children route are available : /api/v1/books/\{book_id\}/category/\{category_id\} and [url]/api/v1/books/\{book_id\}/authors/\{author_id\}

  - What are the endpoints of the api routes?
<br>
  1. Root route 
<br>

We will always have the complete CRUD methods : CREATE, READ, UPDATE, DELETE with the http verbs corresponding (POST, GET, PUT, DELETE). First let's see what url are possible for each verbs.
<br>
  + POST : /api/v1/books, used for creating a book
  + GET : has 2 url possible
    + /api/v1/books : you will get the list of all books with only their scalar properties
    + /api/v1/books/\{book_id\} : you will have the book with the id "book_id" and all their properties
  + PUT : /api/v1/books/\{book_id\}, used for updating the scalar properties of the book with the id "book_id"
  + DELETE : /api/v1/books/\{book_id\}, used for deleting the book with the id "book_id"
<br>
<br>
And the parameters for each verbs :
<br>
  + POST : 
    + parameters : none but the body must contain the **normal form** of th api object to create
    + response : the **normal HATEOAS form** of the api object
  + GET : 
    + /api/v1/books : 
      + multiple parameters possible : sorting, filtering, pagination details **here**
      + response : a list of books in their **simple HATEOAS form**
    + /api/v1/books/\{book_id\} : 
      + parameters : only the primary key is needed in order to get the detail of the book with the id "book_id" (multiple primary key is possible)
      + the **normal HATEOAS form** of the api object
  + PUT :
    + parameters : the primary key, and in the body we need the **simple form** of the api object to update
    + response : a default response that will say the job is done
 + DELETE : 
    + parameters : the primary key
    + response : a default response that will say the job is done
 
  2. And for the children route?
<br>
    For the url and the parameters/response of the endpoints it depends of multiplicities of the relationship between the child entity and the parent entity. As the list for this case is long go here to see the [details](../../docs/ChildRouteCRUDList.markdown).
<br>

  - Why the relationships between entities are one-sided?
<br>
    Because if the relation is bidirectional we'll get an infinite recursion when serializing, so the parent carry the link to the child.
<br>

  - Ok, but I want to expose the entity Author as a root too, and keep the link with Books!
<br>
    Simple, you need to design like this :
![A P I Sample2](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/API_sample2.JPG)

    As you can see we've created a **Ref** classes BooksRef that inherit from Books we've added a link between BooksRef and Author and here are the routes that Ribosome will create : 

    Now we got 2 roots with their own child :

  + /api/v1/books/
    + /api/v1/books/\{book_id\}/category
  + /api/v1/author/
    + /api/v1/author/\{author_id\}/books

    You can see [here](../../docs/ChildRefRouteCRUDList.markdown) what CRUD methods you have for a route with a Ref.
<br>
<br>
    Note that Ref class is the end of route you cannot go further :
![A P I Sample3](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/API_sample3.JPG)

    You won't expose a route like /api/v1/author/\{author_id\}/books/{book_id\}/category, instead you'll expose this routes :
  + /api/v1/books/
  + /api/v1/author/
    + /api/v1/author/\{author_id\}/books
  + /api/v1/category/
    + /api/v1/category/\{category_id\}/books


## Configuration Files

Configuration for the API project that wil contains the generated controllers, services, formatters and the 2 needed class Program.cs and Startup.cs

![Party Organizer Solution Structure A P I](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/PartyOrganizerSolutionStructure_API.JPG)

Configuration for the API objects project that will be generated :

![Party Organizer Solution Structure A P I Object](https://raw.githubusercontent.com/synodetechnologies/Ribosome/master/img/PartyOrganizerSolutionStructure_APIObject.JPG)

## Code generated

## Example code for the Startup.cs and Program.cs classes

## Next Step

[Create a complete CRUD software with **Ribosome**](../4_FullCrudSoftware/README.Markdown)