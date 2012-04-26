When you have oak installed, a SeedController.cs file is added to your MVC application.  The SeedController.cs file has an additional class defined in there called Schema.  The Schema class along with the SeedController exposes schema api's that can be executed via HTTP requests (http requests must come locally).  Rake-dot-net has commands built in that interact with these hook points.  **Executing the command _rake reset_ will run the PurgeDb() and All() controller actions defined in SeedController**.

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

Here is an example of creating a table that has a unique identifier as a primary key:
    
    public class Schema
    {
        public IEnumerable<Func<string>> Scripts()
        {
            yield return CreateSampleTable;
        }

        public string CreateSampleTable()
        {
            return Seed.CreateTable("SampleTable", new dynamic[] 
            { 
                new { Id = "uniqueidentifier", PrimaryKey = true },
                new { Foo = "nvarchar(max)", Default = "Hello" },
                new { Bar = "int", Nullable = false }
            });
        }
    }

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
            return Seed.CreateTable("CreateSampleTable", new dynamic[] 
            { 
                new { Id = "int", Identity = true, PrimaryKey = true },
                new { Foo = "nvarchar(max)", Default = "Hello", Nullable = false },
            });
        }

        public string AnotherWay()
        {
            return Seed.CreateTable("AnotherWay", new dynamic[] 
            { 
                Seed.Id(),
                new { Foo = "nvarchar(max)", Default = "Hello", Nullable = false },
            });
        }
    }      

Here is an example of two tables where one has a foreign key to another:

    Seed.CreateTable("Blogs", new dynamic[] 
    {
        new { Id = "int", Identity = true, PrimaryKey = "true" },
        new { Title = "nvarchar(1000)" },
        new { Body = "nvarchar(max)" }
    });

    Seed.CreateTable("Comments", new dynamic[] 
    {
        new { Id = "int", Identity = true, PrimaryKey = "true" },
        new { BlogId = "int", ForeignKey = "Blogs(Id)" },
        new { Text = "nvarchar(max)" }
    });

Here is how you can add columns to an existing table:

    Seed.AddColumns("SampleTable", new dynamic[] 
    {
        new { AnotherColumn = "bigint" },
        new { YetAnotherColumn = "nvarchar(max)" }
    });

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