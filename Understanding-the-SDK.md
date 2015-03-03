The SDK is a tool that allows external .NET sites to interact with Community at the REST API level easier by providing a C# based API that makes interaction with REST easier while providing some other functionality that can be valuable in any integration.  

##Features
- Provides REST access without the need to deal with creating an Http communication layer or deserialization of REST responses.
- Instead of parsing raw JSON or XML(though you still can if you wish) you can work with the response as XElements(for XML responses), strings, the stream directly or .net dynamic objects.
- Allow Single Sign on from your authentication system to community using a simple interface implementation.
- Automatically handle the OAuth flow between your application and community and apply security based the logged in user.

##SDK Vs. Using REST Directly
It is important to note that the existence of this SDK does not mean that using REST directly is no longer an option.  Existing implementations against REST will not break and this SDK is not a requirement.  As noted its a tool that you can choose to use if you wish that should make the development investment usually associated with REST applications lower.  *_There are still times when you cannot use the SDK and must use REST directly_* such as:
- Non Web-based applications
- Your application is not based on the Microsoft .NET Framework
- You wish to directly interact with REST from javascript

##How the SDK Works
The SDK provides access to REST in a simple way.  It does so by giving you an interface to invoke and behind the scenes it converts the data provided into the proper format for transmission, spins up the necessary communication infrastructure, transmits the request, receives the response and then depending on the return type you requested(string,stream, XElement for xml, or dynamic) it is deserialized if necessary. Using REST on its own you would have to write code to do all this in your application.

Now to make REST requests, you must provide an authorization token to secure the request on the community side.  This is done using the OAuth 2.0 flow.  Simply this means that you application in a standard flow sends a user to community to log in using their account, provide permission for access to certain resources, then community will provide a code that can be used by your application to request an access token.  This access token is provided in REST requests to identify the user and prune results based on their access.  Writing this out in code is a tedious process.

The SDK can handle this for you when configured to use OAuth.  It will handle the redirects to Community to both gain authentication and to get an authorization token.  If you have your own user base, a simple implementation of a small interface will allow your application to provide the authenticated users information to community instead of providing the login form.  If the user doesn't exist in community its created automatically with very little code from you.  After all this the resulting token is automatically applied to all future REST requests and the refresh process is also handled.

![The SDK Flow](https://github.com/Zimbra/Social-Rest-SDK/blob/master/documentation/assets/flow.png)

##The SDK and SSO
Now if you are using your own security system, have enabled OAuth and have added the component to identify the logged on user, you can also setup Single Sign On.  How this works is behind the scenes the SDK will silently redirect users to the community when needed and the community log them in and write a cookie saying who is logged in.  This is called a Sync cookie.

This is meant to give you a functionality overview, as you continue to go through the documents these topics will be addressed in more detail.

