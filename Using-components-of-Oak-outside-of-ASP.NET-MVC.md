<strong>YES.</strong> You can use parts of Oak in any .Net project.  The suite has been split up into a few Nuget packages:

- **install-package oak** : This is the full Oak suite, it includes MVC model binders, schema generation, Oak's DynamicModel and supporting classes, an altered version of Massive (DynamicRepository), and Oak's core dynamic construct Gemini.

- **install-package oak-json** : This is the part of Oak with regard to JSON serialization (can be used in REST API's).

- **install-package cambium** : This is the part of Oak the excludes the MVC specific components and excludes schema generation.  Cambium includes Oak's DynamicDb, DynamicModel, an altered version of Massive (DynamicRepository), and Oak's core dynamic construct Gemini.

- **install-package seed** : This is the schema generation of Oak. This nuget package also includes the altered version of Massive (used to insert sample data).  It doesn't contain any of the MVC model binders, or Oak's DynamicModel or supporting classes.

- **install-package gemini** : This will install just the core dynamic construct that all the dynamic goodness in Oak is built upon.