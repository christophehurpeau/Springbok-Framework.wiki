Springbok is a framework oriented performance and less-code-is-better, based on MVC Model.

### MVC

* Models : a complete Object-Relational Mapping (ORM)
* Views : a simple template system
* Controllers

### Database

Only mysql and sqlite are implemented currently.

At first, Springbok used PDO, but for performance reasons and bind problem Springbok uses PHP native implementation.

### Components

Used mostly in controllers.

Examples : [Route](http://api.springbok-framework.com/class-CRoute.html), [HttpRequest](http://api.springbok-framework.com/class-CHttpRequest.html), [Logger](http://api.springbok-framework.com/class-CLogger.html), [Secure](http://api.springbok-framework.com/class-CSecure.html), [Pagination](http://api.springbok-framework.com/class-CPagination.html).

### Helpers

Used mostly in views.

Examples : [Html](http://api.springbok-framework.com/class-HHtml.html), [HForm](http://api.springbok-framework.com/class-HElementForm.html), [Pagination](http://api.springbok-framework.com/class-HPagination.html), [Format](http://api.springbok-framework.com/class-HFormat.html), [Time](http://api.springbok-framework.com/class-HTime.html).

### Utilities

Utilities.

Examples : [Exec](http://api.springbok-framework.com/class-UExec.html), [Generator](http://api.springbok-framework.com/class-UGenerator.html), [Inflector](http://api.springbok-framework.com/class-UInflector.html), [Profiling](http://api.springbok-framework.com/class-UProfiling.html).

### Others

* Cli
* Jobs
