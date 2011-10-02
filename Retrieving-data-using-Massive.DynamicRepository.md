DynamicRepository is an altered version of [Massive](https://github.com/robconery/massive).  The api is mostly the same except a hook has been added to allow for queries to return something other than just an ExpandoObject.  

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