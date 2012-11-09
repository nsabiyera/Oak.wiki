The Memoize module allows you to cache values of methods.  Declare a method called Memoize and return all methods that you want cached.  The method return value is cached for each variation of parameters.  Here is a sample usage:

    public class SlowPerson : Gemini
    {
        //we can define this at the entry point of our application
        //or just put the module definitions into a static constructor
        static SlowPerson()
        {
            Gemini.Extend<SlowPerson, Memoize>();
        }

        IEnumerable<dynamic> Memoize()
        {
            //define a method called Memoize
            //and state that you want to memoize the SayHello
            //method
            yield return (DynamicFunctionWithParam)SayHello;
        }

        dynamic SayHello(dynamic otherPerson)
        {
            System.Threading.Thread.Sleep(10000); //wait an uncomfortable 10 seconds and then say hello

            return "Hello " + otherPerson.Name;
        }
    }

Behavior:

    dynamic slowPerson = new SlowPerson();

    //takes 10 seconds
    slowPerson.SayHello(Name: "Jane Doe");

    //saying hello again returns immediately with the cached result
    slowPerson.SayHello(Name: "Jane Doe");

    //takes 10 seconds (different arguements)
    slowPerson.SayHello(Name: "John Doe");

    //saying hello again returns immediately with the cached result
    slowPerson.SayHello(Name: "John Doe");