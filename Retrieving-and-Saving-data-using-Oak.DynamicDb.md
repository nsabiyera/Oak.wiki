DynamicDb gives you instant data access to your database without the need to declare any classes and wire them to an ORM, ie. zero class data access. It will even find table relationships for you. 

You can use `DynamicDb` independent of Oak via nuget:

    install-package cambium

###Conventions

- Tables must have an `Id` column.
- Foreign keys must be in the format [Table in Singular Form]Id. For example: a `foreign` key to the `Blogs` table would be `BlogId`
- Many to many tables need to be in the format [Table1Table2 Alphabetically].  For example: `Students` have many `Courses` through a `CoursesStudents` table.

###Example of using `DynamicDb`

###Sample Schema
Lets assume you have the following schema. It's a simple Blogging database:

<img src="http://i.imgur.com/Fsj7kZ2.png" />

Relationships:

- `Blogs` have many `Comments`
- `Blogs` belong to a single 'Authors`
- Each 'Authors' has one `Profiles`

Columns:

- `Authors`: `Id`, `Name`
- `Profiles`: `Id`, `AuthorId`, `Email`
- `Blogs`: `Id`, `AuthorId`, `Title`
- `Comments`: `Id`, `BlogId`, `Text`


###Accessing Tables

The following methods will return instances of [`DynamicRepository`](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository) that you can use to insert, update and delete records. There will be a top level method in `DynamicDb` for every table in your database.

    dynamic db = new DynamicDb();
    db.Blogs();
    db.Comments();
    db.Authors();
    db.Authors();

From the top level table, you can access [`DynamicRepository`](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository) methods and then use [`DynamicModel`](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel) associations

Invoking an assocation that ends with "s" will return a collection.

    db.Blogs().Single(blogId).Comments()

will return an `IEnumerable<dynamic>` that represents a collection of comments for a blog with `blogId`

Invoking an assocation that doesn't end with "s" will return a single item.

    db.Comments().Single(commentId).Blog()

will return a dynamic entity that represents a blog that belongs to a comment with `commentId`

###Inserting Records

For information on CRUD operations using DynamicRepository, refer to the [DynamicRepository wiki entry](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository).  Here is a quick example of setting up an Author, a Profile, a Blog and some Comments.

New up a DynamicDb, be sure to cast it as dynamic:

    dynamic db = new DynamicDb();

Insert an Author:

    var authorId = db.Authors().Insert(new { Name = "An Author" });

Create a Profile for Author

    db.Profiles().Insert(new { authorId, Email = "user@example.com" });

Insert a blog and associate it to Author

    var blogId = db.Blogs().Insert(new { Title = "A Blog", authorId });

Insert 2 comments associated with Blog

    db.Comments().Insert(new { Text = "comment 1", blogId });
    db.Comments().Insert(new { Text = "comment 2", blogId });

<h3>Retrieving Records</h3>

Based on the conventions in the schema, the following api's will work without a hitch! Relationships are inferred based on the database schema.

New up a DynamicDb, be sure to cast it as dynamic

    dynamic db = new DynamicDb();

This will give you an IEnumerable<dynamic> of Blogs

    var blogs = db.Blogs().All();

Enumerate each blog and access their associations

    foreach(var blog in blogs)
    {

Accessing the Author through a [`BelongsTo`](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#belongsto) relationship
Note that all associations are accessed as method (not properties)

      Console.WriteLine(blog.Author().Name);

Accessing the Author's Profile through a [`HasOne`](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasone) relationship

      Console.WriteLine(blog.Author().Profile().Email);

Accessing the Comments for the Blog through a [`HasMany`](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasmany) relationship

      foreach(var comment in blog.Comments())
      {
        Console.WriteLine(comment.Text);
      }
    }

###Evolution

Some of your entities will evolve past DynamicDb. At this point you'll need to create [`DynamicRepository`](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository) and [`DynamicModel`](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel) classes. This is a quick way for you to do data access. In some instances this `DynamicDb` perfect, and in others you'll have to evolve past this convention based approach.
