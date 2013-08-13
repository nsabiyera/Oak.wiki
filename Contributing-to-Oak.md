> Only those who have learned the power of sincere and selfless contribution experience life's deepest joy: true fulfillment.

###You can contribute to Oak without coding :-)
- Any time anyone mentions **Single Page Applications with ASP.NET MVC**, have them take a look at [Oak's Github Page](http://amirrajan.github.com/Oak)
- Any time anyone mentions **dynamic typing for C#**, have them to look at [Gemini](https://github.com/amirrajan/Oak/wiki/gemini-deep-dive)
- Dealing with conversations about **Rails vs ASP.NET MVC**? You have an answer now, have them take a look at [Oak's Github Page](http://amirrajan.github.com/Oak)
- Have a dev that is **struggling with UI automation and Selenium**? Direct them to [Canopy](http://lefthandedgoat.github.io/canopy/)
- Have devs complaining that there isn't a testing framework similar to **RSpec, Jasmine, or Mocha?** Direct them to [NSpec](http://nspec.org/) and [SpecWatchr](http://nspec.org/continuoustesting/)
- Simply **say thanks** to [Amir Rajan](https://twitter.com/amirrajan), [Chris Holt](https://twitter.com/lefthandedgoat) and [Matt Florence](https://twitter.com/mattflo)

###Setting up your environment

This assumes you are starting from a completely clean slate.  Given that you may not need to run all of these steps.

Install [Chocolatey](https://chocolatey.org/) by running the powershell script below

    @powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%systemdrive%\chocolatey\bin 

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