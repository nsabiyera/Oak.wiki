##Installing oak, nspec and rake-dot-net

This page will step you though how to get oak, rake and nspec tests running for your MVC application.  You will need a Visual Studio install that has [nuget](http://www.nuget.org).

##The Easy Way

There is a WarmuP template for Oak that is already set up with the most recent packages.  Refer to the **Boot Strap Your Own App** section on [Oak's github page](http://amirrajan.github.com/Oak) for instructions on how to boot strap an app with Oak using WarmuP.

###OR

##Manual Setup (for existing applications)

You can add Oak to an existing application using the some or all of the steps below.  If you're starting a new project, it's better to use WarmuP which is literally a one line command after prerequisites are set up.

###Setup Web App
1. Open Visual Studio
2. Create a new MVC 3 / MVC 4 web application (make sure that when you create the project the "Create directory for solution" is checked). 
3. Run the following command in the package manager console: `install-package oak`

###Bootstrap Web App
4. Add the following line to your global asax to boot strap dynamic model binding: 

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

At this point you can run your ASP.NET MVC application through Visual Studio and the debugger.  For the full continuous development experience, run the following steps.

###Install Prerequisites 
1. The prerequisites are on [Oak's GitHub Page](http://amirrajan.github.io/Oak/#prerequisites)

###Setup Tests and Build Automation (Optional)
5. Run the following command in the package manager console: `install-package rake-dot-net` and `install-package specwatchr`
6. Add a .Net 4.0 class library to your solution and give it a name that ends in ".Tests" (eg. BlogWebsite.Tests)
7. Select the class library you just created from the package manager console "Default project:" drop down
8. Run the following command in the package manager console: install-package nspec
9. In your test project, add a reference to your web project, System.Web (4.0), and System.Web.Mvc (3.0)
10. We need to also ensure that internal classes you define are visible across your projects, in your web application, under the Properties folder there is an AssemblyInfo.cs file.  Add the following line to it: [assembly: InternalsVisibleTo("YOURTESTPROJECT")]
11. Under the Properties folder in your test project, there is an AssemblyInfo.cs file.  Add the following line to it: [assembly:InternalsVisibleTo("YOURWEBPROJECT")]
12. When you `installed rake-dot-net`, a `dev.yml` file was added in the solution directory.  Open it up and update the entries for your application: solution name, mvc project directory, test dll, and iis express install location [sample dev.yml file](https://github.com/amirrajan/Oak/blob/master/Sample%20Apps/DynamicBlog/dev.yml)
13. Again, it's better to just use WarmuP to boot strap a new application, I would recommend these steps if you want to add Oak to an existing application.

###Run App (Requires Optional Steps)
13. Start command prompt with ruby and navigate to your solution directory
14. Run the following command: rake _(this will build your mvc application and deploy to a directory)_
15. Run the following command: rake server _(this will start up iis express)_
16. Run the following command: rake tests _(this will run all nspec tests)_

###Stack Trace Preview
1. TODO