##What is oak?

Oak brings a different approach to ASP.NET MVC.  It uses dynamic constructs that allow you to create web applications quickly (and under test).

###Sample Project
The best way to see oak in action is to run the sample project.  The sample project is called DynamicBlog.  
To run sample:

####Pre-reqs
- [download and install IIS Express](http://www.microsoft.com/download/en/details.aspx?id=1038)
- [download and install ruby 1.9.2](http://rubyinstaller.org/downloads/)
- [download source](https://github.com/amirrajan/Oak/archives/master)

####Firing Up The Environment
- open DynamicBlog.sln which is located in the ~/DynamicBlog/DynamicBlog.sln folder
- if needed, change the web _(~/DynamicBlog/DynamicBlog/web.config)_ and app config _(~/DynamicBlog/DynamicBlog.Tests/app.config)_ files to map to your sql environment, the default connection string is: Data Source=(local);Initial Catalog=DynamicBlog;Integrated Security=true; 
- create a database called DynamicBlog...just the database
- create a database called DynamicBlog_Test (for the test project)...just the database
- open dev.yml _(~/DynamicBlog/dev.yml)_ and verify that the iisexpress entry is mapped correctly _(the default entry assumes a 64bit install path)_
- navigate to the DynamicBlog solution directory _(~/DynamicBlog)_ using a command prompt that supports ruby 
- run the following ruby commands in order:
    - rake _(this will build the solution)_
    - rake server _(this command starts up IIS Express at port 3000)_
    - rake tests _(this command will run all tests for the project and create your database)_
    - rake sample _(this command will seed the dynamic blog with sample data)_
    - open up your browser and navigate to http://localhost:3000/
- use the application, look at the test project and all the implementation code

###What's Next?
Dynamic Blog will give you the lay of the land.  After that, you can dig into this stuff:

- [Using oak and rake-dot-net for Your Project](https://github.com/amirrajan/Oak/wiki/Using-oak-and-rake-dot-net-for-Your-Project)
- [Creating schema using Oak.Seed](https://github.com/amirrajan/Oak/wiki/Creating-schema-using-Oak.Seed)
- [Creating sample data using Oak.Seed](https://github.com/amirrajan/Oak/wiki/Creating-sample-data-using-Oak.Seed)
- [Retrieving data using Massive.DynamicRepository](https://github.com/amirrajan/Oak/wiki/Retrieving-data-using-Massive.DynamicRepository)
- [Adding validation using Oak.DynamicModel](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel)
- [Adding associations using Oak.DynamicModel](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel)
- Change tracking in Oak.DynamicModel
- Continuous deployment using specwatchr
- Continuous testing using NSpec