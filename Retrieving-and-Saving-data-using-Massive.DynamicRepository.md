DynamicRepository is an altered version of [Massive](https://github.com/robconery/massive).  The api is mostly the same except a few hooks have been added to allow for queries to return and save something other than just an ExpandoObject.  

##Intercepting Retrieval

In DynamicRepository, a property: `public Func<dynamic, dynamic> Projection { get; set; }` has been added.  **Setting this property will tell DynamicRepository to execute the projection for any query that is executed.**

Here is an example of a projection being defined for a DynamicRepository:

    public class Blogs : DynamicRepository
    {
        public Blogs()
        {
            //for any query given, a Blog will be returned as opposed to an ExpandoObject
            Projection = d => new Blog(d);
        }
    }

You can do more interesting thing than just return a new type.  Because the value returned is dynamic, you can return different types based on the data returned:

    public class Animals : DynamicRepository
    {
        public Animals()
        {
            //these objects returned from this method do not have to 
            //derive from the same type (it's dynamic)
            Projection = d =>
            {
                if(d.SomeColumnInRow == "Mammal") return new Mammal(d);

                else if(d.SomeColumnInRow == "Reptile") return new Reptile(d);

                else return d;
            }
        }
    }

##Intercepting Persistance