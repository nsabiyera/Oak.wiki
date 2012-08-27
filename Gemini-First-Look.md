Gemini is the core construct in Oak.  It is what brings all the capabilities of a dynamic type system to C#.  Here are some aspects of Gemini that you may find immediately useful.

##Creating a Typeless Entity on the Fly
Here is a simple way you can use Gemini to create a dynamic object.

    //create an object that has a FirstName and LastName property
    dynamic gemini = new Gemini(new { FirstName = "Jane", LastName = "Doe" });


you can add properties to this entity through simple assignment:

    gemini.MiddleInitial = "J";

##ToString
Gemini's ToString() will give you it's entire object graph.  An example:
    
    this (Gemini):
        FirstName: "Jane"
        LastName: "Doe"
        MiddleInitial: "J"

In the immediate window for Visual Studio, you can get this nice output using this line (observer the ",nq"):

    gemini.ToString(),nq   

##RespondsTo
This is a really helpful method that you should get familiar with.  An example:

    gemini.RespondsTo("FirstName"); //this would return true
    gemini.RespondsTo("IDontExist"); //this would return false

##Adding Methods on the Fly
You can add methods on a Gemini if you are so inclined:

    gemini.SayHello = new DynamicFunction(() => "Hello");
    //calling method
    gemini.SayHello();

You can add methods that take in parameters:

    gemini.SayHello = new DynamicFunctionWithParam(d => "Hello " + d.NickName);
    //calling method
    gemini.SayHello(NickName: " Slick");
    //or
    gemini.SayHello(new { NickName = "Slick" });

##Introspection
Here are a few more things you can do with Gemini.  This are used heavily by Cambium (Oaks dynamic entity model) to provide you an incredibly rich object graph.

    gemini.SetMember("FirstName", "New First Name");
    gemini.GetMember("LastName");
    var subset = gemini.Exclude("LastName");
    var anotherSubset = gemini.Include("FirstName", "MiddleInitial");
    gemini.SetMember(new { FirstName = "New New First Name", LastName = "New Last Name" });
    gemini.DeleteMember("FirstName");

Here is how you can get all the re-definable members on Gemini:
    
    IDictionary<string, object> members = gemini.Hash();
    //other options include
    IDictionary<string, object> props = gemini.HashExcludingDelegates();
    IEnumerable<string, object> methods = gemini.Delegates();

##TL;DR;
Gemini is really malleable.  Oak uses this malleable construct to make your life easier.