Oak.DynamicModel has change tracking built in.  Here is the api usage:

    dynamic person = new Person();

    person.HasChanged(); //this will be false
    person.HasChanged("FirstName"); //this will be false, property doesn't exist

    person.FirstName = "Jane";
    person.Original("FirstName"); //this will be null
    person.HasChanged(); //now this property will be true

    var changes = person.Changes();
    var originalValue = changes.FirstName.Original; //value is null
    var newValue = changes.FirstName.New; //value will be "Jane"

    var changes = person.Changes("FirstName");
    originalValue = changes.Original; //value will be null
    newValue = changes.New; //value will be Jane

    person = new Person(new { FirstName = "Jane" });
    person.FirstName = "New Value";

    IDictionary<string, dynamic> changes = person.Changes(); //changes can be returned as dictionary
    originalValue = changes["FirstName"].Original; //value will be Jane
    newValue = changes["FirstName"].New; //value will be New Value