DynamicRepository is an altered version of [Massive](https://github.com/robconery/massive).  The api is mostly the same except a few hooks have been added to allow for queries to return and save something other than just an <del>ExpandoObject</del> Gemini.  

##Crud
Here is a dynamic repository:
<pre>
    public class Blogs : DynamicRepository { }
</pre>

###Retrieval
Here are a few of the retrieval methods:
<pre>
   var blogs = new Blogs();
   var allBlogs = blogs.All();
   var someBlogs = blogs.All(where: "DateCreated > @0", args: "1/1/2000");
   var aBlog = blogs.Single(someBlogId);
   var anotherBlog = blogs.SingleWhere("Title = @0", args: "Cool");
   var paged = blogs.Paged(pageSize: 10, currentPage: 1);
</pre>

###Insert, Update, Save
<pre>
   var newBlogId = blogs.Insert(new { Title = "Some Title" });
   blogs.Update(new { Title = "new title" }, newBlogId);
   blogs.Save(new { Title = "This will insert" });
   blogs.Save(new { Id = newBlogId, Title = "This will update" });
</pre>

###Delete
<pre>
   blogs.Delete(someBlogId);
</pre>
##Intercepting Retrieval

In DynamicRepository, a property: `public Func<dynamic, dynamic> Projection { get; set; }` has been added.  **Setting this property will tell DynamicRepository to execute the projection for any query that is executed.**

Here is an example of a projection being defined for a DynamicRepository:

    public class Blogs : DynamicRepository
    {
        public Blogs()
        {
            //for any query given, a Blog will be returned as opposed to a Gemini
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

Here is another example where aliasing is performed on the columns that are returned to be more friendly to a developer:

    public class People : DynamicRepository
    {
        public People()
        {
            //you can perform any aliasing at this point and 
            //change values to your liking
            Projection = d =>
            {
                //the column in the database is called First_Name
                //we can add properties on the fly like so
                d.FirstName = d.First_Name;

                //the class type for d is Gemini
                //Gemini has methods that allow you to delete properties
                //all together
                d.DeleteMember("First_Name");

                return d;
            }
        }
    }

##Intercepting Persistance

If you've changed what's being returned from a DynamicRepository, you may have to override what gets saved to the repository.  You can do so by overriding `public virtual IDictionary<string, object> GetAttributesToSave(object o)`  Here is an example of how to override this method:

        public override IDictionary<string, object> GetAttributesToSave(object o)
        {
            var attributes = base.GetAttributesToSave(o);
            attributes.Remove("SomeProperty);
            attributes.Add("LastSaved", DateTime.Now);
            return attributes;
        }