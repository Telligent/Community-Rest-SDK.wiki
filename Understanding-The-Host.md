The host, or if you want to get formal, Telligent.Evolution.Extensibility.Rest.Version1.Host, is what makes everything work and is how you will invoke the API in your solution.  You do not need to create instances of this object - it will auto-create and cache itself based on the data you provided in configuration.  This saves you a couple of lines of code and managing the life cycle of the object.

##Getting a Host
The first step is to retrieve a host.  Remember you need only ask for it and it will be delivered.  There is one exception to this rule.  If you have asked for a host that is not defined in the communityServer_SDK.config file, it will throw an exception.  Also if you ask for a host that is defined but mis-configured or missing required information, it will throw an exception.

To retrieve a host with a name of *'default'*:

```c#

var host = Telligent.Evolution.Extensibility.Rest.Version1.Host.Get("default");

```

Several things happen when you execute this code. First if it's the first time you are making this call or the host cache is no longer valid, the SDK locates a configuration node for a host named 'default', reads it, loads a host, caches it, and returns it to you.  If it's not the first time and the cache is valid, then it is retrieved from cache and returned.

You will use this host object now to make all subsequent calls to the API.

>NOTE: You do not have to cache a host because it's cached automatically.  So the expense of creating a host is only incurred the first time or when the cache expires.
