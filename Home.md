##What is Oak?

Oak brings **frictionless development and dynamic typing** to ASP.NET MVC.
- Read through and watch the two 10 minute screencasts on [Oak's github page](http://amirrajan.github.com/Oak). 
- [Here is a blog series](http://amirrajan.net/Blog/dynamic-asp.net-mvc) on dynamic ASP.NET MVC that you may want to skim through.

###Sample Project
The best way to see Oak in action is to run the [Sample Apps](https://github.com/amirrajan/Oak/tree/master/Sample%20Apps).  The sample projects are: Dynamic Blog, Battle Ship, CRIB, and BorrowedGames.
To run the sample <b>refer to the [Oak's github page](http://amirrajan.github.com/Oak)</b>

###What's Next?
The [Sample Apps](https://github.com/amirrajan/Oak/tree/master/Sample%20Apps) will give you the lay of the land (refer to [Oak's github page](http://amirrajan.github.com/Oak) for instructions on building the sample apps).  After that, you can dig into this stuff:

###Getting Started
- Read through [Oak's GitHub Page](http://amirrajan.github.com/Oak)
  - install the pre-requisites (the information is on Oak's GitHub page)
  - watch the screencast(s) (they are also on Oak's GitHub page)
- <b>Did I mention that it's probably a good idea to read through [Oak's GitHub Page](http://amirrajan.github.com/Oak) ... :-)</b>
- [Using oak and rake-dot-net for your project](https://github.com/amirrajan/Oak/wiki/Getting-Started)

###Oak's Entity Model - Cambium
- [Retrieving and Saving data using Massive.DynamicRepository](https://github.com/amirrajan/Oak/wiki/Retrieving-and-Saving-data-using-Massive.DynamicRepository).  Topics covered on the Associations Page:
    - Intercepting Retrieval
    - Intercepting Persistance

- [Adding validation using Oak.DynamicModel](https://github.com/amirrajan/Oak/wiki/Adding-validation-using-Oak.DynamicModel). Topics covered on the Validations Page:
    - Acceptance
    - Confirmation
    - Exclusion
    - Format
    - Inclusion
    - Numericality
    - Presence
    - Uniqueness
    - Conditional Validation

- [Adding associations using Oak.DynamicModel](https://github.com/amirrajan/Oak/wiki/Adding-associations-using-Oak.DynamicModel). Topics covered on the Associations Page:
    - HasMany
    - BelongsTo
    - HasManyAndBelongsTo
    - HasManyThrough
    - HasOne
    - HasOneThrough
    - Eager Loading

- [Change tracking in Oak.DynamicModel](https://github.com/amirrajan/Oak/wiki/Change-tracking-in-Oak.DynamicModel).  Topics covered on the Change Tracking Page:
    - HasChanged
    - Original
    - Changes

###Oak's Schema Generation - Seed
- [Creating schema using Oak.Seed](https://github.com/amirrajan/Oak/wiki/Creating-schema-using-Oak.Seed).  Topics covered on Schema Generation:
   - Creating Tables
   - Primary Keys
   - Default Values
   - Nullable
   - Foreign Keys
   - Adding Columns
   - Adhoc Changes
   - Dropping Columns
   - Renaming Columns
   
- [Creating sample data using Oak.Seed](https://github.com/amirrajan/Oak/wiki/Creating-sample-data-using-Oak.Seed)

###Oak's Core Dynamic Construct - Gemini
- Gemini: C# dynamic typing (TODO)

###Supporting Frameworks
- Continuous testing using [NSpec](http://nspec.org)
- Continuous deployment using [specwatchr](http://nspec.org/continuoustesting)
- UI Automation using [canopy](http://lefthandedgoat.github.com/canopy)