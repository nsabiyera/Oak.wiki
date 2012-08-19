When you have oak installed, a SeedController.cs file is added to your MVC application.  The SeedController.cs file has an additional class defined in there called Schema.  The Schema class along with the SeedController exposes schema api's that can be executed via HTTP requests (http requests must come locally).  Rake-dot-net has commands built in that interact with these hook points.  

###rake-dot-net integration
Executing the command _rake reset_ will run the PurgeDb() and All() controller actions defined in SeedController.

Executing the command _rake export_ will export all the queries currently written to named Sql scripts.

###Schema Generation
    public class Schema
    {
        public IEnumerable<Func<dynamic>> Scripts()
        {
            //your scripts will go here
        }
    }

    [LocalOnly]
    public class SeedController : Controller
    {
        [HttpPost]
        public ActionResult All()
        {
            Schema.Scripts().ForEach<dynamic>(s => Seed.ExecuteNonQuery(s()));

            return new EmptyResult();
        }

        [HttpPost]
        public ActionResult PurgeDb()
        {
            Seed.PurgeDb();

            return new EmptyResult();
        }        
    }

###Creating Tables
Here is an example of creating a table that has a unique identifier as a primary key:
    
    public class Schema
    {
        public IEnumerable<Func<string>> Scripts()
        {
            yield return CreateSampleTable;
        }

        public string CreateSampleTable()
        {
            return Seed.CreateTable("SampleTable",
                new { Id = "uniqueidentifier", PrimaryKey = true },
                new { Foo = "nvarchar(max)", Default = "Hello" },
                new { Bar = "int", Nullable = false }
            );
        }
    }

###Primary Keys, Default Values, Nullable Values
Here is an example of creating a table that has a an auto increment primary key:  

    public class Schema
    {
        public IEnumerable<Func<string>> Scripts()
        {
            yield return CreateSampleTable;

            yield return AnotherWay;
        }

        public string CreateSampleTable()
        {
            return Seed.CreateTable("CreateSampleTable", 
                new { Id = "int", Identity = true, PrimaryKey = true },
                new { Foo = "nvarchar(max)", Default = "Hello", Nullable = false },
            );
        }

        public string AnotherWay()
        {
            return Seed.CreateTable("AnotherWay",
                Seed.Id(),
                new { Foo = "nvarchar(max)", Default = "Hello", Nullable = false },
            );
        }
    }      

###Composite Primary Keys
Here is an example of how you can create a table with a composite primary key:

    Seed.CreateTable("WithComposites",
        new { Id = "int", PrimaryKey = true },
        new { CustomerId = "int", PrimaryKey = true },
        new { Name = "nvarchar(255)" }
    );

###Foreign Keys
Here is an example of two tables where one has a foreign key to another:

    Seed.CreateTable("Blogs",
        new { Id = "int", Identity = true, PrimaryKey = "true" },
        new { Title = "nvarchar(1000)" },
        new { Body = "nvarchar(max)" }
    );

    Seed.CreateTable("Comments",
        new { Id = "int", Identity = true, PrimaryKey = "true" },
        new { BlogId = "int", ForeignKey = "Blogs(Id)" },
        new { Text = "nvarchar(max)" }
    );

###Adding Columns
Here is how you can add columns to an existing table:

    Seed.AddColumns("SampleTable"
        new { AnotherColumn = "bigint" },
        new { YetAnotherColumn = "nvarchar(max)" }
    );

###Adhoc Changes
For anything not directly supported by Seed, you can create an AdHoc change:

    public IEnumerable<string> AdHocChange()
    {
        var reader = "select * from SampleTable".ExecuteReader();

        while (reader.Read())
        {
            //do stuff here like yield return strings
        }

        var name = "select top 1 name from sysobjects".ExecuteScalar() as string;

        yield return "drop table SampleTable";

        yield return "drop table AnotherSampleTable";
    }

###Dropping Columns
Here is how you can drop a column:

Given:

    seed.CreateTable("Table1", 
        seed.Id(),
        new { Name = "nvarchar(255)" }
    );

You can do:

    seed.DropColumn("Table1", "Name");

###Renaming Columns
Here is how you can rename columns:

Given:

    seed.CreateTable("Table1",
        seed.Id(),
        new { Name = "nvarchar(255)" }
    );

You can do:

    seed.RenameColumn("Table1", "Name", "NewName");
