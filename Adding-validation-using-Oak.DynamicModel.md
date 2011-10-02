DynamicModel is a C# rendition of ActiveModel.  A DynamicModel MUST be defined as follows:

    public class Blog : DynamicModel
    {
        public Blog() : this(new { }) //parameterless contructor is optional
        { 
        }

        public Blog(dynamic dto)
        {
            Init(dto); //init MUST be called and MUST be the last line of the constructor
        }
    }

Once you have defined the basic DynamicModel, you can add validation by adding the following method:
    
    public class Blog : DynamicModel
    {
        public Blog() : this(new { }) //parameterless contructor is optional
        { 
        }

        public Blog(dynamic dto)
        {
            Init(dto); //init MUST be called and MUST be the last line of the constructor
        }

        //adding this method to your DynamicModel gives it validation capabilities
        public IEnumerable<dynamic> Validates()
        {
            yield return //some form of validation.
        }
    }


By adding the `public IEnumerable<dynamic> Validates()` method to your DynamicModel will get you access to the following api:
    
    dynamic blog = new Blog(new { Title = "Some Title" }); //DynamicModel must be assigned to dynamic
    blog.IsValid();  //this method will execute validation and either return true or false
    blog.FirstError();  //this method will return a string with the first error
    blog.Errors();  //returns a List<KeyValuePair<string, string>> of all errors
    blog.IsPropertyValid("Title"); //returns true of false for a single property
    