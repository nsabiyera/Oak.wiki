##What is Oak?
Oak brings frictionless development for ASP.NET MVC single page web apps, and brings prototypical and dynamic capabilities C#.

###Getting Started Check List
- Read through [Oak's GitHub Page](http://amirrajan.github.com/Oak)
- Watch the four ~10 minute screencasts on [Oak's github page](http://amirrajan.github.com/Oak). 
- Install the pre-requisites (the information is on Oak's GitHub page)
- Try out the interactive tutorial (instructions are on Oak's GitHub Page).
- Get the [Sample Apps](https://github.com/amirrajan/Oak/tree/master/Sample%20Apps) up and running. They will give you the lay of the land (refer to [Oak's GitHub page](http://amirrajan.github.com/Oak/#sampleapps) for instructions on building the sample apps).
- Skim the wiki topics, they will give you API's and sample usages.

###Want to Use Oak on an Existing Project?
- [Using Oak on an existing ASP.NET MVC project](https://github.com/amirrajan/Oak/wiki/Getting-Started)
- [Using components of Oak outside of ASP.NET MVC](https://github.com/amirrajan/Oak/wiki/Using-components-of-Oak-outside-of-ASP.NET-MVC)

###Gemini First Look

Gemini can be used outside of Oak, the nuget package command is: install-package gemini

Gemini is a really important piece of Oak, take a moment to read [Gemini First Look](https://github.com/amirrajan/Oak/wiki/Gemini-First-Look). If you have the time and want to really dive in, read [Gemini Deep Dive: C# dynamic typing](https://github.com/amirrajan/Oak/wiki/gemini-deep-dive).

###Oak's Entity Model - Cambium

Cambium can be used outside of Oak, the nuget package command is: install-package cambium

####**[Retrieving and Saving data using Oak.DynamicDb](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Oak.DynamicDb)**

####**[Retrieving and Saving data using Massive.DynamicRepository](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository)**.

Topics covered on the Associations Page:

- [CRUD](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository#crud)
- [Intercepting Retrieval](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository#intercepting-retrieval)
- [Intercepting Persistance](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository#intercepting-persistance)


####**[Adding associations using Oak.DynamicModel](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel)**.

Topics covered on the Associations Page:

- [HasMany](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasmany)
- [BelongsTo](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#belongsto)
- [HasManyAndBelongsTo](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasmanyandbelongsto)
- [HasManyThrough](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasmanythrough)
- [HasOne](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasone)
- [HasOneThrough](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#hasonethrough)
- [Eager Loading](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel#eagerloading)


**[Adding validation using Oak.DynamicModel](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel)**. Topics covered on the Validations Page:

- Acceptance
- Confirmation
- Exclusion
- Format
- Inclusion
- Numericality
- Presence
- Uniqueness
- Conditional Validation


**[Change tracking in Oak.DynamicModel](https://github.com/amirrajan/Oak/wiki/Change-tracking-in-Oak.DynamicModel)**.  Topics covered on the Change Tracking Page:

- HasChanged
- Original
- Changes


**[Memoize](https://github.com/amirrajan/Oak/wiki/memoize)**


###Oak's Schema Generation - Seed

Cambium can be used outside of Oak, the nuget package command is: install-package seed

[Creating schema using Oak.Seed](https://github.com/amirrajan/Oak/wiki/Creating-schema-using-Oak.Seed).  Topics covered on Schema Generation:

- Creating Tables
- Primary Keys
- Default Values
- Nullable
- Foreign Keys
- Adding Columns
- Adhoc Changes
- Dropping Columns
- Renaming Columns


[Creating sample data using Oak.Seed](https://github.com/amirrajan/Oak/wiki/Creating-sample-data-using-Oak.Seed)

###Supporting Frameworks
- Continuous testing using [NSpec](http://nspec.org)
- Continuous deployment using [specwatchr](http://nspec.org/continuoustesting)
- UI Automation using [canopy](http://lefthandedgoat.github.com/canopy)
