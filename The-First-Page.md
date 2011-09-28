##What is oak?

Oak brings a **mind bending** approach to ASP.NET MVC.  It uses dynamic constructs that allow you to create web applications quickly (and under test).

###Sample Project
There is a sample project called DynamicBlog.  
To run sample:

- download and install IIS Express (because it's awesome)
- download and install ruby 1.9.2 (because it's awesome)
- download source
- open DynamicBlog.sln and change the web and app config files to map to your sql environment (you'll need to create a database called DynamicBlog...just the database)
- navigate to the DynamicBlog source code directory using a command prompt that supports ruby 
- run the following ruby commands in order:
    - rake
    - rake server
    - rake tests
    - rake sample
    - open up your browser and navigate to http://localhost:3000/
