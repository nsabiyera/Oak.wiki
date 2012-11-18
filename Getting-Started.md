##Installing oak, nspec and rake-dot-net

This page will step you though how to get oak, rake and nspec tests running for your MVC application.  You will need a Visual Studio install that has [nuget](http://www.nuget.org).

##The Easy Way

There is a WarmuP template for Oak that is already set up with the most recent packages.  Refer to the **Boot Strap Your Own App** section on [Oak's github page](http://amirrajan.github.com/Oak) for instructions on how to boot strap an app with Oak using WarmuP.

##Manual Setup (for existing applications)

You can add Oak to an existing application using the some or all of the steps below.  If you're starting a new project, it's better to use WarmuP which is literally a one line command after prerequisites are set up.

###Install Prerequisites 
1. The prerequisites are on [Oak's GitHub Page](http://amirrajan.github.com/Oak)

###Setup Web App
1. Open Visual Studio
2. Create a new MVC 3 web application (make sure that when you create the project the "Create directory for solution" is checked). 
3. Run the following command in the package manager console: install-package oak
4. Run the following command in the package manager console: install-package rake-dot-net

###Bootstrap Web App
5. Add the following line to your global asax to boot strap dynamic model binding: 

<pre>
    //global.asax.cs
    using Oak;

    public class MvcApplication : HttpApplication
    {
        public MvcApplication()
        {
             DebugBootStrap.Init(this);
        }

        protected void Application_Start()
        {
            //other mvc lines
            BootStrap.Init();
        }
    }
</pre>

###Setup Tests
6. Add a .Net 4.0 class library to your solution and give it a name that ends in ".Tests" (eg. BlogWebsite.Tests)
7. Select the class library you just created from the package manager console "Default project:" drop down
8. Run the following command in the package manager console: install-package nspec
9. In your test project, add a reference to your web project, System.Web (4.0), and System.Web.Mvc (3.0)
10. We need to also ensure that internal classes you define are visible across your projects, in your web application, under the Properties folder there is an AssemblyInfo.cs file.  Add the following line to it: [assembly: InternalsVisibleTo("YOURTESTPROJECT")]
11. Under the Properties folder in your test project, there is an AssemblyInfo.cs file.  Add the following line to it: [assembly:InternalsVisibleTo("YOURWEBPROJECT")]
12. When you installed rake-dot-net, a dev.yml file was added in the solution directory.  Open it up and update the entries for your application: solution name, mvc project directory, test dll, and iis express install location [sample dev.yml file](https://github.com/amirrajan/Oak/blob/master/Sample%20Apps/DynamicBlog/dev.yml)
13. Again, it's better to just use WarmuP to boot strap a new application, I would recommend these steps if you want to add Oak to an existing application.

###Run App
13. Start command prompt with ruby and navigate to your solution directory
14. Run the following command: rake _(this will build your mvc application and deploy to a directory)_
15. Run the following command: rake server _(this will start up iis express)_
16. Run the following command: rake tests _(this will run all nspec tests)_


##Can Oak be used outside of ASP.NET MVC?
<strong>YES.</strong> You can use parts of Oak in any .Net project.  The suite has been split up into a few Nuget packages:

- **install-package oak** : This is the full Oak suite, it includes MVC model binders, schema generation, Oak's DynamicModel and supporting classes, an altered version of Massive (DynamicRepository), and Oak's core dynamic construct Gemini.

- **install-package oak-json** : This is the part of Oak with regard to JSON serialization (can be used in REST API's).

- **install-package cambium** : This is the part of Oak the excludes the MVC specific components and excludes schema generation.  Cambium includes Oak's DynamicModel, an altered version of Massive (DynamicRepository), and Oak's core dynamic construct Gemini.

- **install-package seed** : This is the schema generation of Oak. This nuget package also includes the altered version of Massive (used to insert sample data).  It doesn't contain any of the MVC model binders, or Oak's DynamicModel/supporting classes.

- **install-package gemini** : This will install just the core dynamic construct that all the dynamic goodness in Oak is built upon.