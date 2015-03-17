Once you understand the concept of a host, it's time to dive into making your first request.  We will start with GET Requests.

>For the purpose of example, all documentation code snippets use a host named 'default' and will return a dynamic object unless otherwise specified.  Adjust your code appropriately.

##The Anatomy of a GET Request
When performing a standard REST API call, GET requests are used to retrieve data as compared to POST/PUT/DELETE which all are meant to manipulate data.  This means in a traditional request you call an API and you pass parameters either as dynamic path elements in the URL like ``api.ashx/v2/{blogid}.json``, where you substitute {blogid} for a valid integer id, as additional querystring parameters like ``/api.ashx/v2/blogs.json?PageSize=20``, or a combination of the two (``api.ashx/v2/{blogid}.json?SomethingElse=yes``).

This can be a bunch of tedious string manipulation that you probably would build a reusable component for.  Not in the SDK, because this is already built in to make the process much simpler.




##Understanding Options Objects
Before diving into our first API call, there are some things to understand before they come flying out at you later:  The first of those being the concept of an options object.  Each request type has its own and it contains optional information.  It will be the last argument in an API call.


##The API Call From the Host
All of the GET request methods have an identical signature with several optional arguments.  There is also an Async way to execute the method.  The method signatures are consistent in terms of the following structure:

Host.[Get|Post|Put|Delete|Batch]To\[Dynamic|Stream|String|XElement\]\(Async\)

So for exmple the GET Api for Dynamic is:
```c#
Host.GetToDynamic(...)
```

And Asynchronously:
```c#
Host.GetToDynamicAsync(...)
```

To use the string API, it would be

```c#
Host.GetToString(...)
```

And Asynchronously:
```c#
Host.GetToStringAsync(...)
```

This pattern will repeat for all APIs. 

###Arguments
Every GET API has the same argument list:

- **version:** (Required) The version number of the REST endpoint.  At the time of this writing the REST API is version 2 but if an endpoint had a version 3, then you add a 3 here.  This will be added to the full url for you.
- **endpoint:** (Required)  The relative url to the REST endpoint you wish to call including the return type without api.ashx/v2/.  So to call the ``info.json`` endpoint, simply put ``info.json`` as the endpoint.
- **enableImpersonation:** (Optional) When set to true, the logged-in user's access token is used to make the call.  Otherwise, the call is made using the Default user from the configuration.  Default is *true*.


###A Simple Request
The flow for every request is identical:

1. Get a Host
2. Execute an API

So regardless of complexity, these will always be constant.  So given a call with no parameters, it would be

```c#
var host = Telligent.Evolution.Extensibility.Rest.Version1.Host.Get("default");
var response = host.GetToDynamic(2,"info.json");
```
**Since the remaining arguments are optional, they need not be specified and will default as defined.

###Adding Querystring Parameters

Most GET calls require further arguments defined via the querystring.  The SDK makes adding querystring parameters easy.

```c#
var options = new NameValueCollection();
options.Add("PageSize", "50");
options.Add("PageIndex", "0");
options.Add("SortBy", "LastPost");
options.Add("SortOrder", "Descending");

RestGetOptions getOptions = new RestGetOptions();
getOptions.QueryStringParameters = options;

var response = Host.GetToDynamic(2, "forums.json", true, getOptions);
```

The options object above will be combined into a valid querystring and attached to the url automatically.


###Adding Path Parameters
Some endpoints use Path parameters, or parts of the url that are dynamic such as an Id.  You would normally build the url with this data, but the SDK will handle it for you.

Path tokens are values defined in ``{token_name}`` in the url.  You can leave the tokens there, then add them to the RestGetOptions Path parameters using the token name:

```c#
var endpoint = "/users/{userId}.json";
var parms = new NameValueCollection();
parms.Add("userId", "1234");
g
RestGetOptions getOptions = new RestGetOptions();
getOptions.PathParameters = parms;

var response =  Host.GetToDynamic(2, endpoint,true,getOptions);
```

The SDK will automatically substitute the value into the url.


####Path and Querystring

You can combine the 2 concepts as well for endpoints that take both.


```c#
var endpoint = "groups/{groupid}/forums.json";

var parms = new NameValueCollection();
parms.Add("groupid", "1234");

var options = new NameValueCollection();
options.Add("PageSize", "50");


RestGetOptions getOptions = new RestGetOptions();
getOptions.PathParameters = parms;
getOptions.QueryStringParameters = options;

var response =  Host.GetToDynamic(2, endpoint,true,getOptions);
```

###DELETE Requests

Delete requests are the same process as GET requests, but internally they will add the necessary header information to make it a delete request.  The other difference is purely in the API call.  All Delete requests will be

``Host.DeleteTo\[Xml|Dynamic|Stream|String\]\(Async\)``

###POST and PUT Requests

The process for making POST and DELETE requests are identical to GET and DELETE with 1 added option.  POST/PUT requests require that parameters, if any, get written to the body of the request.  The SDK will do this for you by exposing an additional property called PostParameters on the options.  The concept of querystring and path parameters also applies, but querystring is not used as often.

```c#
var msg = "Hello World at " + DateTime.UtcNow.ToString();

var endpoint = "/users/{username}/statuses.json";
var options = new RestPostOptions();
options.PathParameters.Add("username","admin");
options.PostParameters.Add("MessageBody",msg);
dynamic status = await Host.PostToDynamicAsync(2, endpoint, true, options);
```

For PUT it's the same, except PutToDynamic(...).