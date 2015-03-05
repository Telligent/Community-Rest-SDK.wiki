Once you understand the concept of a host, its time to dive into making your first request.  We will start with a GET Requests.

##The Anatomy of a GET Request
When performing a standard REST API call, GET requests are used to retrieve data as compared to POST/PUT/DELETE which all are meant to manipulate data.  This means in a traditional request you call an API and you pass paramters either as dynamic path elements in the URL like ``api.ashx/v2/{blogid}.json`` where you substitute {blogid} for a valid integer id, as additional querystring parameters like ``/api.ashx/v2/blogs.json?PageSize=20`` or a combination of the two(``api.ashx/v2/{blogid}.json?SomethingElse=yes``)

This can be a bunch of tedious string manipulation that you probably would build a reusable component for.  Not in the SDK because this is already built in to make the process much simpler.




##Undertanding RestGetOptions
Before diving into our first API call there are some things to understand before they come flying out at you later.  The first of those being

