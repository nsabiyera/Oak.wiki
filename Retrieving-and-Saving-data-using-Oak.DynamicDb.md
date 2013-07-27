<p>
DynamicDb gives you instant data access to your database without the need to declare any classes and wire them to an ORM, ie. zero class data access. It will even find table relationships for you. 
</p>

You can use `DynamicDb` independent of Oak via nuget:

    install-package cambium

<p>Here are the conventions DynamicDb will look for: 
</p>
<ul>
    <li>Invoking an assocation that ends with ""s"" will return a collection. Example:
        <pre>
dynamic db = new DynamicDb();
db.Blogs().Single(blogId)<strong style=""font-size: large"" >.Comments()</strong>.All()</pre>
        will return an IEnumerable&lt;dynamic&gt; that represents a collection of Comments.<br/><br/>
    </li>
    <li>Invoking an assocation that doesn't end with ""s"" will return a single item. Example:
        <pre>
dynamic db = new DynamicDb();
db.Comments().Single(commentId)<strong style=""font-size: large"">.Blog()</strong></pre>
        will return a dynamic entity that represents a Blog.<br/><br/>
    </li>
    <li>Tables must have an Id column.</li>
    <li>Foreign keys must be in the format [Table in Singular Form]Id. For example: a `foreign` key to the `Blogs` table would be `BlogId`</li>
    <li>Many to many tables need to be in the format [Table1Table2 Alphabetically].  For example: `Students` have many `Courses` through a `CoursesStudents` table.</li>
</ul>

<h2>Example</h2>
Here is an example of how to use DynamicDb.

<h3>The Schema</h3>
Lets assume you have the following schema. It's a simple Blogging database:

<img src="http://i.imgur.com/Fsj7kZ2.png" />

Relationships:

- 'Blogs' have many 'Comments'
- 'Blogs' belong to a single 'Authors'
- Each 'Authors' has one 'Profiles'

Columns:

- `Authors`: `Id`, `Name`
- `Profiles`: `Id`, `AuthorId`, `Email`
- `Blogs`: `Id`, `AuthorId`, `Title`
- `Comments`: `Id`, `BlogId`, `Text`

<h3>Accessing Tables</h3>

The following methods will return instances of [DynamicRepository](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository) that you can use to insert, update and delete records. There will be a top level method in `DynamicDb` for every table in your database.

<pre>
dynamic db = new DynamicDb();
db.Blogs();
db.Comments();
db.Authors();
db.Authors();
</pre>

<h3>Inserting Records</h3>

For information on CRUD operations using DynamicRepository, refer to the [DynamicRepository wiki entry](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository).  Here is a quick example of setting up an Author, a Profile, a Blog and some Comments.

<pre>
//new up a DynamicDb, be sure to cast it as dynamic
dynamic db = new DynamicDb();

//insert an Author
var authorId = db.Authors().Insert(new { Name = "An Author" });

//create a Profile for Author
db.Profiles().Insert(new { authorId, Email = "user@example.com" });

//insert a blog and associate it to Author
var blogId = db.Blogs().Insert(new { Title = "A Blog", authorId });

//insert 2 comments associated with Blog
db.Comments().Insert(new { Text = "comment 1", blogId });
db.Comments().Insert(new { Text = "comment 2", blogId });
</pre>

<h3>Retrieving Records</h3>

Based on the conventions in the schema, the following api's will work without a hitch! Relationships are inferred based on the database schema.

<pre>
//new up a DynamicDb, be sure to cast it as dynamic
dynamic db = new DynamicDb();

//this will give you an IEnumerable&lt;dynamic&gt; of Blogs
var blogs = db.Blogs().All();

foreach(var blog in blogs)
{
  //accessing the Author through a <a href="https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#belongsto">BelongsTo</a> relationship
  //note that all associations are accessed as method (not properties)
  Console.WriteLine(blog.Author().Name);

  //accessing the Author's Profile through a <a href="https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasone">HasOne</a> relationship
  Console.WriteLine(blog.Author().Profile().Email);

  //accessing the Comments for the Blog through a <a href="https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasmany">HasMany</a> relationship
  foreach(var comment in blog.Comments())
  {
    Console.WriteLine(comment.Text);
  }
}
</pre>

<h3>Schema generation via Seed</h3>
If you don't a database, you can generate one quickly using [Seed](https://github.com/amirrajan/Oak/wiki/Creating-schema-using-Oak.Seed):

<pre>
Seed seed = new Seed();

seed.CreateTable("Authors",
  seed.Id(),
  new { Name = "nvarchar(255)" }
).ExecuteNonQuery();

seed.CreateTable("Profiles",
    seed.Id(),
    new { Email = "nvarchar(255)" },
    new { AuthorId = "int" }
).ExecuteNonQuery();

seed.CreateTable("Blogs",
    seed.Id(),
    new { Title = "nvarchar(255)" },
    new { AuthorId = "int" }
).ExecuteNonQuery();

seed.CreateTable("Comments",
    seed.Id(),
    new { BlogId = "int" },
    new { Text = "nvarchar(255)" }
).ExecuteNonQuery();
</pre>

<h3>Evolution</h3>

Some of your entities will evolve past DynamicDb. At this point you'll need to create <a href="https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository">DynamicRepository</a> and <a href="https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel">DynamicModel</a> classes.  This is a quick way for you to do data access.  In some instances this is perfect, and in others you'll have to expand past this convention based approach.