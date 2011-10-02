When you have oak installed, a SeedController.cs file is added to your MVC application.  The SeedController exposes schema api's that can be executed via HTTP requests (http requests must come locally).  Rake-dot-net has commands built in that interact with these hook points.  **Executing the command _rake reset_ will run the PurgeDb() and All() controller actions defined in SeedController**.

    [LocalOnly]
    public class SeedController : Controller
    {
        public ActionResult All()
        {
          //schema generate code goes here.  
        }

        [HttpPost]
        public ActionResult PurgeDb()
        {
            Seed.PurgeDb();

            return new EmptyResult();
        }        
    }

Here are some sample Seed commands that you can use to generate schema:
    
    public ActionResult All()
    {
        Seed.CreateTable("SampleTable", new dynamic[] 
        { 
            new { Id = "uniqueidentifier", PrimaryKey = true },
            new { Foo = "nvarchar(max)", Default = "Hello" },
            new { Bar = "int", Nullable = false }
        }).ExecuteNonQuery();
    }
        
    public ActionResult All()
    {
        Seed.CreateTable("AnotherSampleTable", new dynamic[] 
        { 
            new { Id = "int", Identity = true, PrimaryKey = true },
            new { Foo = "nvarchar(max)", Default = "Hello", Nullable = false },
        }).ExecuteNonQuery();
    }