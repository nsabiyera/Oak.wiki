Migrations can get fairly involved as your solution gets larger. Oak.Seed will give you a spring board into migrations, but you may evolve to something more complex.  I'd recommend taking a look at [roundhouse](https://github.com/chucknorris/roundhouse) and [Fluent Migrator](https://github.com/schambers/fluentmigrator) if you find you're hitting limitations with Oak.Seed.

###How migrations is wired up in Oak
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

The [Borrowed Games](https://github.com/amirrajan/Oak/blob/master/Sample%20Apps/BorrowedGames/BorrowedGames.SchemaGen/Program.cs) reference implementation shells out to an executable as opposed to running migrations through an HTTP Request. Depending on your deployment strategy, this may work well for you.  I've been in environments where migrations can only be performed via sql scripts. You'll want to taylor your own solutions with these constraints in mind.

Here is a customized migration where schema is no long done through HTTP:

I've changed the [`SeedController`](https://github.com/amirrajan/Oak/blob/master/Sample%20Apps/BorrowedGames/BorrowedGames/Controllers/SeedController.cs) to just have a `DeleteAllRecords` method (used for development):

    [HttpPost]
    public ActionResult DeleteAllRecords()
    {
      Seed.DeleteAllRecords();
      return new EmptyResult();
    }

And have created a console app which does the full migration:


