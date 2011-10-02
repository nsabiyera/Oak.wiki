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
