##What is Oak?
Oak brings frictionless development for ASP.NET MVC single page web apps, and brings prototypical and dynamic capabilities C#.

###Getting Started Check List
- Read through [Oak's GitHub Page](http://amirrajan.github.com/Oak)
- Watch the four ~10 minute [screencasts on Oak's GitHub page](http://amirrajan.github.com/Oak#screencasts). 
- Install the [pre-requisites](http://amirrajan.github.com/Oak#prerequisites).
- Try out the [interactive tutorial] (http://amirrajan.github.io/Oak/#bootstrapoak).
- Get the [Sample Apps](https://github.com/amirrajan/Oak/tree/master/Sample%20Apps) up and running. They will give you the lay of the land (refer to [Oak's GitHub page](http://amirrajan.github.com/Oak/#sampleapps) for instructions on building the sample apps).
- Skim the wiki topics, they will give you API's and sample usages.  There are just a handful of pages, so please take the time to read them :-).

###Want to Use Oak on an Existing Project?
- [Using Oak on an existing ASP.NET MVC project](https://github.com/amirrajan/Oak/wiki/Getting-Started)
- [Using components of Oak outside of ASP.NET MVC](https://github.com/amirrajan/Oak/wiki/Using-components-of-Oak-outside-of-ASP.NET-MVC)

###Gemini

Gemini can be used outside of Oak, the nuget package command is: `install-package gemini`

Gemini is a really important piece of Oak, take a moment to read [Gemini First Look](https://github.com/amirrajan/Oak/wiki/Gemini-First-Look). If you have the time and want to really dive in, read [Gemini Deep Dive: C# dynamic typing](https://github.com/amirrajan/Oak/wiki/gemini-deep-dive).

###Oak's Entity Model - Cambium

Cambium can be used outside of Oak, the nuget package command is: `install-package cambium`

####**[Retrieving and Saving Data Using DynamicDb](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Oak.DynamicDb)**

DynamicDb gives you instant data access to your database without the need to declare any classes and wire them to an ORM, ie. zero class data access. It will even find table relationships for you.

####**[Retrieving and Saving Data Using DynamicRepository](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository)**

DynamicRepository gives you CRUD access to a single table and provides a "place" to add custom retrieval logic.

- [CRUD](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository#crud)
- [Querying](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository#querying)
- [Intercepting Retrieval](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository#intercepting-retrieval)
- [Intercepting Persistance](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository#intercepting-persistance)


####**[Adding Associations Using DynamicModel](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel)**

DynamicModel's Associations module lets you declare relationships between your objects and the database (this is your dynamic "ORM"). For a better understanding of the term "module", refer to [Gemini Deep Dive: C# dynamic typing](https://github.com/amirrajan/Oak/wiki/gemini-deep-dive).

- [HasMany](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasmany)
- [BelongsTo](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#belongsto)
- [HasManyAndBelongsTo](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasmanyandbelongsto)
- [HasManyThrough](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasmanythrough)
- [HasOne](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasone)
- [HasOneThrough](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasonethrough)
- [Eager Loading](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#eagerloading)


####**[Adding Validation Using DynamicModel](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel)**

DynamicModel's Validations module lets you declare validations for your objects. For a better understanding of the term "module", refer to [Gemini Deep Dive: C# dynamic typing](https://github.com/amirrajan/Oak/wiki/gemini-deep-dive).

- [General Usage](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#general-usage) 
- [Acceptance](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#acceptance)
- [Confirmation](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#confirmation)
- [Exclusion](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#exclusion)
- [Format](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#format)
- [Inclusion](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#inclusion)
- [Numericality](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#numericality)
- [Presence](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#presence)
- [Uniqueness](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#uniqueness)
- [Conditional Validation](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel#conditional-validation)


####**[Change Tracking in DynamicModel](https://github.com/amirrajan/Oak/wiki/Change-tracking-in-Oak.DynamicModel)**

DynamicModel's Changes module lets you track changes to properties of your object. For a better understanding of the term "module", refer to [Gemini Deep Dive: C# dynamic typing](https://github.com/amirrajan/Oak/wiki/gemini-deep-dive).

- HasChanged
- Original
- Changes


####**[Memoize](https://github.com/amirrajan/Oak/wiki/memoize)**

The Memoize module can be mixed into your classes which gives you method level cacheing of return values. For a better understanding of the term "module", refer to [Gemini Deep Dive: C# dynamic typing](https://github.com/amirrajan/Oak/wiki/gemini-deep-dive).

####**[Strong Parameters, Mass Assignment](https://github.com/amirrajan/Oak/wiki/Strong-Parameters,-Mass-Assignment)**

Given the dynamic nature of Oak's ModelBinder, it's important to white list parameters if the situation arises.

###Oak's Schema Generation - Seed

Cambium can be used outside of Oak, the nuget package command is: `install-package seed`

####[Creating Schema Using Seed](https://github.com/amirrajan/Oak/wiki/Creating-schema-using-Oak.Seed)

Seed allows you to quickly generate a database with a simple API.

- Creating Tables
- Primary Keys
- Default Values
- Nullable
- Foreign Keys
- Adding Columns
- Adhoc Changes
- Dropping Columns
- Renaming Columns

####[Creating Sample Data Using Seed](https://github.com/amirrajan/Oak/wiki/Creating-sample-data-using-Oak.Seed)

Seed allows you to quickly generate sample data for testing and creating mockups.

###Supporting Frameworks
- Continuous testing using [NSpec](http://nspec.org)
- Continuous deployment using [specwatchr](http://nspec.org/continuoustesting)
- UI Automation using [canopy](http://lefthandedgoat.github.com/canopy)