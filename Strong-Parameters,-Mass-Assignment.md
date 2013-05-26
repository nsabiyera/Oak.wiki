Given the dynamic nature of Oak's ModelBinder, it's important to white list parameters if the situation arises.  Here is a sample of where mass assignment could be detrimental.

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
