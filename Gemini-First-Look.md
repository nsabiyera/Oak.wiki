Gemini is the core construct in Oak.  It is what brings all the capabilities of a dynamic type system to C#.  Here are some aspects of Gemini that you may find immediately useful.

##Creating a Typeless Entity on the Fly
Here is a simple way you can use Gemini to create a dynamic object.

    //create an object that has a FirstName and LastName property
    dynamic gemini = new Gemini(new { FirstName = "Jane", LastName = "Doe" });


you can add properties to this entity through simple assignment:

    gemini.MiddleInitial = "J";

you can add methods on a Gemini if you are so inclined:

    gemini.SayHello = new DynamicFunction(() => "Hello");
    //calling method
    gemini.SayHello();

you can add methods that take in parameters:

    gemini.SayHello = new DynamicFunctionWithParam(d => "Hello " + d.NickName);
    //calling method
    gemini.SayHello(NickName: " Slick");
    //or
    gemini.SayHello(new { NickName = "Slick" });

here are a few more things you can do with Gemini.  This are used heavily by Cambium (Oaks dynamic entity model) to provide you an incredibly rich object graph.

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