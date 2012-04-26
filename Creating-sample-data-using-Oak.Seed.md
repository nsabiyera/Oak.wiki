When you have oak installed, a SeedController.cs file is added to your MVC application. The SeedController exposes a Schema class and api's that can be executed via HTTP requests (http requests must come locally). Rake-dot-net has commands built in that interact with these hook points. **Executing the command _rake sample_ will run PurgeDb(), All(), and the SampleEntries() controller actions defined in SeedController.**

Sample entries are defined as anonymous types using the extension method InsertInto().  Here are examples of how you can create sample entries:

    public class Schema
    {
        public void SampleEntries()
        {
            var blogId = new //store the ID
            { 
                Title = "Blog Title 1",
                Body = "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
            }.InsertInto("Blogs");

            new { Text = "great job!", blogId }.InsertInto("Comments"); //insert into comments

            new 
            { 
                Title = "Blog Title 2",
                Body = "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
            }.InsertInto("Blogs");
        }
    }