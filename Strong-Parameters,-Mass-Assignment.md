Given the dynamic nature of Oak's ModelBinder, it's important to white list parameters if the situation arises.  Here is a sample of where mass assignment could be detrimental.  Here is some more information about [Mass Assignment incident that existed with GitHub and Rails](https://github.com/blog/1068-public-key-security-vulnerability-and-mitigation).  Keep in mind that [ASP.NET MVC without Oak is also vulnerable to these kind of threats](http://odetocode.com/blogs/scott/archive/2012/03/11/complete-guide-to-mass-assignment-in-asp-net-mvc.aspx):

    public class RegistrationController
    {
        dynamic db = new DynamicDb();

        [HttpPost]
        public dynamic Register(dynamic @params)
        {
            //@params could contain other properties such as IsAdmin
            //which could be posted by a rouge html form
            db.Users().Insert(@params);
        }
    }

###White List
The simplest way to keep this from happening is by white listing:

    public class RegistrationController
    {
        dynamic db = new DynamicDb();

        [HttpPost]
        public dynamic Register(dynamic @params)
        {
            //@params could contain other properties such as IsAdmin
            //which could be posted by a rouge html form
            db.Users().Insert(@params.Select("UserName", "Password"));
        }
    }

###DTO
An incremental evolution of this would be to use a DTO (the default MVC model binding will ignore other properties):

    public class UserDto
    {
        public string UserName { get; set; }
        public string Password { get; set; }
    }

    public class RegistrationController
    {
        dynamic db = new DynamicDb();

        [HttpPost]
        public dynamic Register(UserDto user)
        {
            //implicit white listing based on dto properties.
            db.Users().Insert(user);
        }
    }

###Strong Parameters
If you find that you need white listing in multiple places and need a real domain object (as opposed to a simple DTO), use the StrongParameters module.

    public class User : Gemini
    {
        static User() { Gemini.Extend<User, StrongParameters>(); }
        public class User() 
        {
            _.Permit("UserName", "Password");
        }
    }

    public class RegistrationController
    {
        dynamic db = new DynamicDb();

        [HttpPost]
        public dynamic Register(dynamic @paramas)
        {
            dynamic user = new Users().SetMembers(@params);
            db.Users().Insert(user);
        }
    }