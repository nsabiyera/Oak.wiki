> Only those who have learned the power of sincere and selfless contribution experience life's deepest joy: true fulfillment.

####Contribute to Oak without coding :-)
- Any time anyone mentions **Single Page Applications with ASP.NET MVC**, have them take a look at [Oak's Github Page](http://amirrajan.github.com/Oak)
- Any time anyone mentions **dynamic typing for C#**, have them to look at [Gemini](https://github.com/amirrajan/Oak/wiki/gemini-deep-dive)
- Dealing with conversations about **Rails vs ASP.NET MVC**? You have an answer now, have them take a look at [Oak's Github Page](http://amirrajan.github.com/Oak)
- Have a dev that is **struggling with UI automation and Selenium**? Direct them to [Canopy](http://lefthandedgoat.github.io/canopy/)
- Have devs complaining that there isn't a testing framework similar to **RSpec, Jasmine, or Mocha?** Direct them to [NSpec](http://nspec.org/) and [SpecWatchr](http://nspec.org/continuoustesting/)
- Simply **say thanks** to [Amir Rajan](https://twitter.com/amirrajan), [Chris Holt](https://twitter.com/lefthandedgoat) and [Matt Florence](https://twitter.com/mattflo)
- **Let us know** if you're using Oak, Canopy, or NSpec/SpecWatchr on your projects. It's always nice to hear the things we build are helping others.

###Setting up your environment

This assumes you are starting from a completely clean slate.  Given that, you may not need to run all of these steps. If you need help with _any_ of this, **don't hesitate to reach out to me** via [twitter](https://twitter.com/amirrajan), or email me at ar@amirrajan.net.

Install [Chocolatey](https://chocolatey.org/) by running the powershell script below

    @powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%systemdrive%\chocolatey\bin 

You may have to restart your command prompt after running the command above.

Install ruby using Chocolatey

    cinst ruby

Install ruby DevKit using Chocolatey

    cinst ruby.devkit

Install Visual Studio 2012 Express using Chocolatey (the Oak solution also work with Visual Studio 2010, so you don't have to run this step if you already have Visual Studio 2010 installed)

    cinst VisualStudioExpress2012Web

Install Sql Server 2012 Express with Management Studio using Chocolatey (Oak works with Sql Server 2008 also). To avoid some headache with connection strings, be sure to install SQL server as the **default instance as opposed to a ./sqlexpress instance**

    cinst SqlServer2012Express

Install Growl for Window using Chocolatey, this is how Oak will report errors to you when a build or test fails.

    cinst growl

After growl installs, start it up.  This will create the following directory

    C:\Users\%USER%\AppData\Local\Growl\2.0.0.0\Displays

Download the following Growl Theme: [Translucent Dark](http://softwarebakery.com/frozencow/translucentdark.html) and extract the theme to:
 
    C:\Users\%USER%\AppData\Local\Growl\2.0.0.0\Displays\TranslucentDark

And set it as your default Growl theme with the following settings:
    
<img src="http://i.imgur.com/buWyf.png" />

Fork and clone the repository.

    git clone git@github.com:yourusername/Oak.git

In a command prompt that supports ruby. `cd` into the directory

    cd Oak

And install the following ruby gem:

    gem install watchr

Before building Oak, ensure that `sqlcmd` is available in your path

    where sqlcmd

If the command above returns an error, try restarting your computer (so that the `PATH` gets updated). `sqlcmd` (if you installed SQL Express 2012) should be located at:

    c:\Program Files\Microsoft SQL Server\110\Tools\Binn\SQLCMD.EXE

###Building and Testing Oak

Next run the following command to build the application:

    rake

If all went well, you should see any errors. Then run the following command to generate the Oak databases:

    rake create_db

If you see errors, follow the messages on the screen. You'll get instructions that will help you set your connection strings.

After the commands above have been run, execute all the tests by running:

    rake tests

The tests take a couple of minutes to run (you will not see any output during the test run). If all tests pass, you're good to go!

###Working on Oak

Open `Oak.sln` in Visual Studio.

Start up `Growl For Windows`

And run the following command in a command prompt that supports ruby:

    watchr dev.watchr.rb

The command above starts up a file watcher script that will automatically run tests for you whenever you save a file.

Try it out by opening `Oak\Gemini.cs` and save the file (`ctrl+s`). You should see a Growl notification show up stating that all tests have passed.  Test output can be seen in the ruby console window where you started `watchr`.

Now open `Oak.Tests\describe_Gemini\accessing_property.cs` and save the file (`ctrl+s`). You should see a Growl notification stating that all tests have passed.

You can `focus` on a set of tests by adding `[Tag("focus"])` to any test class or method.  Doing so will cause only those tests to run _regardless_ of what file you save. Here is an example:

    ....
    in Oak.Tests\describe_Gemini\accessing_property.cs

    [Tag("focus")]
    void when_retrieving_property_from_gemini()
    {
        it["calls values for geminied entity"] = () =>
            (gemini.Title as string).should_be("Some Name");
    ....

If you ever need to step into the debugger. Use `System.Diagnostics.Debugger.Launch()`.  This will open up a dialog that you can use to debug a test:

    ....

    [Tag("focus")]
    void when_retrieving_property_from_gemini()
    {
        it["calls values for geminied entity"] = () =>
        {
            System.Diagnostics.Debugger.Launch();
            (gemini.Title as string).should_be("Some Name");
        }
    ....

You can also use `Oak.Tests\DebuggerShim.cs` to debug a test (which may be a more comfortable workflow if you use ReSharper or TDD.NET).

###Get Sample Apps Up and Running

The sample apps that come with Oak give you a nice sandbox to play with the new features you've added. For instructions on getting the sample apps up and running, refer to the [Oak Github Page](http://amirrajan.net/Oak/#sampleapps).