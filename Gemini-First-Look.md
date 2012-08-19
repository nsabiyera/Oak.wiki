Gemini is the core construct in Oak.  It is what brings all the capabilities of a dynamic type system to C#.  Here are some aspects of Gemini that you may find immediately useful.

##Creating a Typeless Entity on the Fly
Here is a simple way you can use Gemini to create a dynamic object.

    //create an object that has a FirstName and LastName property
    dynamic gemini = new Gemini(new { FirstName = "Jane", LastName = "Doe" });


you can add properties to this entity through simple assignment:

    gemini.MiddleInitial = "J";