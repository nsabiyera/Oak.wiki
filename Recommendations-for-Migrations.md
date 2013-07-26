Migrations can get fairly involved as your solution gets larger. Oak.Seed will give you a spring board into migrations, but you may evolve to something more complex.  

Oak.Seed supports forward only migrations, where versioning is managed by the devs/dbas and updates are performed via sql scripts. For early stages of your applications this is perfect. As your application grows you may want to move to something that will help you manage versioning and give you rollback capabilities. No point in reinventing that wheel since there are frameworks that do that already. ;-)

I'd recommend taking a look at [roundhouse](https://github.com/chucknorris/roundhouse) and [Fluent Migrator](https://github.com/schambers/fluentmigrator) if you find you're hitting limitations with Oak.Seed. 

###How migrations are wired up in Oak
There is a controller in Oak called `SeedController`. `SeedController` essentially provides an HTTP gate way into migrations so that it can be called via a rake task. There are a few methods that you'll need to change if you want to enhance your migration capabilities.  

Here are points of interest in `SeedController`:

    [HttpPost]
    public ActionResult PurgeDb()
    {
      Seed.PurgeDb();
      return new EmptyResult();
    }

    [HttpPost]
    public ActionResult Export()
    {
      var exportPath = Server.MapPath("~");
      Seed.Export(exportPath, Schema.Scripts());
      return Content("Scripts exported to: " + exportPath);
    }

    [HttpPost]
    public ActionResult All()
    {
      Schema.Scripts().ForEach<dynamic>(s => Seed.ExecuteNonQuery(s()));
      return new EmptyResult();
    }

and the `rake` tasks

    desc "if you have the nuget package oak installed, use this to seed sample data"
    task :sample => :rake_dot_net_initialize do
      puts "you can run 'rake export' to generate the sql files"
      reset_db
      puts Net::HTTP.post_form(URI.parse("http://localhost:#{@website_port.to_s}/seed/SampleEntries"), { })
    end

    desc "if you have the nuget package oak installed, use this to reset the database"
    task :reset => :rake_dot_net_initialize do
      puts "you can run 'rake export' to generate the sql files"
      reset_db
    end

    desc "if you have the nuget package oak installed, use this to export scripts to .sql files"
    task :export => :rake_dot_net_initialize do
      puts Net::HTTP.post_form(URI.parse("http://localhost:#{@website_port.to_s}/seed/Export"), { })
    end

###Customizing Migrations

The [Borrowed Games](https://github.com/amirrajan/Oak/blob/master/Sample%20Apps/BorrowedGames/BorrowedGames.SchemaGen/Program.cs) reference implementation shells out to an executable as opposed to running migrations through an HTTP Request. Depending on your deployment strategy, this may work well for you.  I've been in environments where migrations can only be performed via sql scripts. You'll want to tailor your own solutions with these constraints in mind.

Here is a customized migration where schema is no long done through HTTP:

I've changed the [`SeedController`](https://github.com/amirrajan/Oak/blob/master/Sample%20Apps/BorrowedGames/BorrowedGames/Controllers/SeedController.cs) to just have a `DeleteAllRecords` method (used for development):

    [HttpPost]
    public ActionResult DeleteAllRecords()
    {
      Seed.DeleteAllRecords();
      return new EmptyResult();
    }

And have created a [console app](https://github.com/amirrajan/Oak/blob/master/Sample%20Apps/BorrowedGames/BorrowedGames.SchemaGen/Program.cs) which does the full migration:

    class Program
    {
      static void Main(string[] args)
      {
        if (args.Length == 0) throw new InvalidOperationException("first argument should be a connection string.");
        Console.WriteLine("Purging and regenerating schema for " + args[0] + ".");
        var connection = new ConnectionProfile { ConnectionString = args[0] };
        var seed = new Seed(connection);
        var schema = new Schema(seed);
        seed.PurgeDb();
        seed.ExecuteTo(schema.Scripts(), schema.Current());
        Console.WriteLine("Done.");
      }
    }

And here is the [`rake`](https://github.com/amirrajan/Oak/blob/master/Sample%20Apps/BorrowedGames/Rakefile.rb) task that performs the migrations:

    desc "purges the database and regenerates schema"
    task :regen_db => :build do
      sh regen_db_command("data source=#{ @database_server };Initial Catalog=#{ @database_name };Integrated Security=true")
      sh regen_db_command("data source=#{ @database_server };Initial Catalog=#{ @test_database_name };Integrated Security=true")
    end

    def regen_db_command connection_string
      exe_location = "BorrowedGames.SchemaGen\\bin\\debug\\BorrowedGames.SchemaGen.exe"
      return "#{ exe_location } \"#{ connection_string }\""
    end

With this approach, **your console app can use the migration framework of your choosing** (my recommendations are to take a look at [roundhouse](https://github.com/chucknorris/roundhouse) and [Fluent Migrator](https://github.com/schambers/fluentmigrator)). Ideally, you'll be able to run migrations as an executable using the DSL's provided by these frameworks (as opposed to delivering bare sql files).