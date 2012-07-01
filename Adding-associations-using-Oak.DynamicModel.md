DynamicModel is a C# rendition of ActiveModel.  A DynamicModel MUST be defined as follows:

    public class Blog : DynamicModel
    {
        public Blog() : this(new { }) //parameterless contructor is optional
        { 
        }

        public Blog(dynamic dto) : base(dto)
        {

        }
    }

Once you have defined the basic DynamicModel, you can add associations by adding the following method:
    
    public class Blog : DynamicModel
    {
        public Blog() : this(new { }) //parameterless contructor is optional
        { 
        }

        public Blog(dynamic dto) : base(dto)
        {
            
        }

        //adding this method to your DynamicModel gives it validation capabilities
        public IEnumerable<dynamic> Associates()
        {
            yield return //you associations will go here.
        }
    }

By adding the `public IEnumerable<dynamic> Associates()` method to your DynamicModel will get methods specific to the associations you declare.  

##Associations
Here is a list of Associations supported by oak:

###HasMany
---

####Schema
Here is the schema for Blogs and Comments using [Oak.Seed](https://github.com/amirrajan/Oak/wiki/Creating-schema-using-Oak.Seed):
    
    Seed seed = new Seed();
    seed.PurgeDb();

    seed.CreateTable("Blogs", new dynamic[] {
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { Title = "nvarchar(255)" },
        new { Body = "nvarchar(max)" }
    }).ExecuteNonQuery();

    seed.CreateTable("Comments", new dynamic[] {
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { BlogId = "int", ForeignKey = "Blogs(Id)" },
        new { Text = "nvarchar(1000)" }
    }).ExecuteNonQuery();

####Declaration
For example, if Blogs HasMany Comments:

    public class Blog : DynamicModel
    {
        Comments comments;
        public Blog() : this(new { }) { }

        public Blog(dynamic entity) : base(dto)
        {
            comments = new Comments();
        }

        public IEnumerable<dynamic> Associates()
        {
            yield return new HasMany(comments);
        }
    }

####Methods Available
Let's assume that a blog with Id **1** has a few comments:

    Blogs blogs = new Blogs();
    dynamic blog = blogs.Single(1); //retrieve a blog with id 1 using the dynamic repository
    blog.Comments(); //HasMany added a method Comments()
    blog.CommentsIds(); //HasMany added a method CommentIds() 
    var newComment = blog.Comments().New(); //this method will create a comment associated with this blog
    var anotherNewComment = 
        blog.Comments().New(new { Text = "Some Value" }); //same thing except it sets properties too

###BelongsTo
---

A comment belongs to a blog.

####Schema
    seed.CreateTable("Blogs", new dynamic[] {
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { Title = "nvarchar(255)" },
        new { Body = "nvarchar(max)" }
    }).ExecuteNonQuery();

    seed.CreateTable("Comments", new dynamic[] {
         new { Id = "int", Identity = true, PrimaryKey = true },
         new { BlogId = "int", ForeignKey = "Blogs(Id)" },
         new { Text = "nvarchar(1000)" }
    }).ExecuteNonQuery();
####Declaration
    public class Comment : DynamicModel
    {
        Blogs blogs;
        public Comment(dynamic dto) : base(dto)
        {
            blogs = new Blogs();
        }

        public IEnumerable<dynamic> Associates()
        {
            yield return new BelongsTo(blogs);
        }
    }
####Methods Available
    Comments comments = new Comments();
    var comment = comments.Single(/*some id*/);
    var blog = comment.Blog(); //Blog method is added to Comment

###HasManyAndBelongsTo
---
A student has many courses, courses have many students.

####Schema
    seed.CreateTable("Students", new dynamic[] { 
        seed.Id(),
        new { Name = "nvarchar(255)" }
    }).ExecuteNonQuery();

    seed.CreateTable("Courses", new dynamic[] { 
        seed.Id(),
        new { Name = "nvarchar(255)" }
    }).ExecuteNonQuery();

    //==================================================================================
    //the cross reference table's name is both the tables paired up ***alphabetically***
    //==================================================================================
    seed.CreateTable("CoursesStudents", new dynamic[] { 
        seed.Id(),
        new { CourseId = "int" },
        new { StudentId = "int" }
    }).ExecuteNonQuery();

    
####Declaration
    public class Student : DynamicModel
    {
        Students students = new Students();
        Courses courses = new Courses();

        public User(dynamic entity) : base(dto) { }

        public IEnumerable<dynamic> Associates()
        {
            yield return new HasManyAndBelongsTo(repository: courses, references: students);
        }
    }

    public class Course : DynamicModel
    {
        Students students = new Students();
        Courses courses = new Courses();

        public Course(dynamic entity) : base(dto) { }

        public IEnumerable<dynamic> Associates()
        {
            yield return new HasManyAndBelongsTo(repository: students, references: courses);
        }
    }

####Methods Available
Let's assume a student with an Id **1** has a few courses:

    Students students = new Students();
    dynamic student = students.Single(1);
    student.Courses();
    student.CourseIds();
    student.Courses().First().Student(); //reference back to the student that the course belongs to

Let's assume a course with an Id **1** has a few students:

    Courses courses = new Courses();
    dynamic course = courses.Single(1);
    course.Students();
    course.StudentIds();
    course.Students().First().Course(); //reference back to the course that the student belongs to

###HasManyThrough
---
A user has many games through a library.

####Schema
    seed.CreateTable("Users", new dynamic[] {
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { Email = "nvarchar(255)" }
    }).ExecuteNonQuery();

    seed.CreateTable("Games", new dynamic[] {
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { Title = "nvarchar(255)" }
    }).ExecuteNonQuery();

    seed.CreateTable("Library", new dynamic[] {
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { UserId = "int", ForeignKey = "Users(Id)" },
        new { GameId = "int", ForeignKey = "Games(Id)" },
    }).ExecuteNonQuery();

####Declaration
    public class User : DynamicModel
    {
        Games games;
        Library library;
        public User(dynamic entity) : base(dto)
        {
            games = new Games();
            library = new Library();
        }

        public IEnumerable<dynamic> Associates()
        {
            yield return new HasManyThrough(repository: games, through: library);
        }
    }


####Methods Available
Let's assume that a blog with Id **1** has a few comments:

    Users users = new Users();
    dynamic user = users.Single(1);
    user.Games();
    user.GameIds();

###HasOne
---
An author has one profile.

####Schema
    seed.CreateTable("Authors", new dynamic[] 
    {
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { Name = "nvarchar(255)" }
    }).ExecuteNonQuery();

    seed.CreateTable("Profiles", new dynamic[] 
    {
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { AuthorId = "int", ForeignKey = "Authors(Id)" },
        new { Email = "nvarchar(255)" }
    }).ExecuteNonQuery();

####Declaration
    public class Author : DynamicModel
    {
        Profiles profiles;
        public Author(dynamic dto) : base(dto)
        {
            profiles = new Profiles();
        }

        public IEnumerable<dynamic> Associates()
        {
            yield return new HasOne(profiles);
        }
    }

####Methods Available
    Authors authors = new Authors();
    dynamic author = authors.Single(/* some id */);
    author.Profile();

###HasOneThrough
---
An author has one profile.

####Schema
    seed.CreateTable("Customers", new dynamic[] { 
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { Name = "nvarchar(255)" }
    }).ExecuteNonQuery();

    seed.CreateTable("Suppliers", new dynamic[] { 
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { Name = "nvarchar(255)" }
    }).ExecuteNonQuery();

    seed.CreateTable("DistributionChannels", new dynamic[] { 
        new { Id = "int", Identity = true, PrimaryKey = true },
        new { CustomerId = "int", ForeignKey = "Customers(Id)" },
        new { SupplierId = "int", ForeignKey = "Suppliers(Id)" }
    }).ExecuteNonQuery();

####Declaration
    public class Customer : DynamicModel
    {
        Suppliers suppliers;
        DistributionChannels distributionChannel;
        public Customer(dynamic dto) : base(dto)
        {
            suppliers = new Suppliers();
            distributionChannel = new DistributionChannels();
        }

        public IEnumerable<dynamic> Associates()
        {
            yield return new HasOneThrough(suppliers, through: distributionChannel);
        }
    }

####Methods Available
    Customers customers = new Customers();
    dynamic customer = customers.Single(/* some id */);
    customer.Supplier();