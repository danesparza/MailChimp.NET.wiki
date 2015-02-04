# Overview
This page contains a wishlist of features / functionality you'd like in the next version of the API client.  

### .NET 4.x
.NET 4.x includes several nice language enhancements and would make API development and maintenance a bit more friendly.

### Async Methods
It would be nice to use the [async / await](https://msdn.microsoft.com/en-us/library/hh191443.aspx) model for methods.  This would allow for a more flexible programming model

### Use Enums/Dates instead of Strings
Where possible a function parameter should accept an Enum or a Date object instead of a String.

### Switch from ServiceStack to Newtonsoft Json
The latest version of ServiceStack.Text has a different license and the current version in use by Mailchimp.NET isn't maintained anymore. We should try to change the dependency of this library to Newtonsoft.Json.