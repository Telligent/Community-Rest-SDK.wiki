#Understanding the SDK
The SDK is a tool that allows external .NET sites to interact with Community at the REST API level easier by providing a C# based API that makes interaction with REST easier while providing some other functionality that can be valuable in any integration.  

##Features
- Provides REST access without the need to deal with creating an Http communication layer or deserialization of REST responses.
- Instead of parsing raw JSON or XML(though you still can if you wish) you can work with the response as XElements(for XML responses), strings, the stream directly or .net dynamic objects.
- Allow Single Sign on from your authentication system to community using a simple interface implementation.
- Automatically handle the OAuth flow between your application and community and apply security based the logged in user.

