Before we dive into the requests, we should first cover the responses because it will influence your choice in APIs.  The SDK allows you to get a response back as an XML/JSON string, an XElement for xml responses, the response stream directly, or a [.NET dynamic object](https://msdn.microsoft.com/en-us/library/dd264741.aspx).  While you can use these for any request type, for the most part(exceptions noted like XElement) each has its place and shines in different scenarios.

###String Responses
String responses work for any non-file-based response type, but the ending result is a string you are responsible for reading and parsing.  So when we talk XML/JSON, this can get to be tedious and can become a performance concern if you are doing a lot of manipulation. This type does shine with non-structured data that doesn't need much manipulating such as an endpoint that returns html or plain text.

**Use When:** The response payload is plain text or raw HTML.

**Avoid For:** Structured responses like JSON or XML and *ALWAYS* for binary/file data. 


###Stream Responses
Streams are just about as low-level as you get in terms of responses.  In this scenario, the data is essentially passed directly from the communication layer to you.  This means there was minimal processing done by the SDK.  This is great for binary transfer, but for other types the SDK will handle conversion for you which you would have to do anyway - making working with this type more tedious.

**Use When:** The response payload is a binary payload, such as a file transfer or a non-file transfer you want granular access to the string.

**Avoid For:** Most response types because it will require conversion and the SDK will do that for you.  A ton a of string work can cause performance issues if not done carefully and properly.

###XElement Responses
This response is **ONLY** for XML responses and takes the XML and returns a ``System.Xml.Linq.XElement`` object.  This allows you to save a step of loading the string data into this object to be worked with.


**Use When:** The response payload is XML and you need/want to parse it yourself OR you are proxying your requests from the client side - then you can just copy the stream to the response.

**Avoid For:** Everything Else(it won't work, after all).

###Dynamic Responses
Dynamics are where the SDK shows its worth. It works **ONLY** on JSON responses.  Objects of type [dynamic](https://msdn.microsoft.com/en-us/library/dd264741.aspx) are very similar to the base System.Object in .NET with the caveat that the compiler ignores them. The validity of properties and methods are checked at runtime only.  You can follow the links to read more about them, but the general principal is that using dynamics, the response can be represented as an object masquerading as a strongly typed object without the actual need to create a concrete class.  So say you are retrieving a blog. Using dynamic means no de-serializing JSON into your own blog class.  Instead, you can interact with the response like it *was* a blog object because JSON properties become the valid properties of the dynamic object.

For Example, given this JSON Response:

```javascript
 {"Id":123,"Text":"Hello World!"}
```

You would declare a dynamic variable that calls the API that returns that response:

```c#
dynamic response = Host.GetFromDynamic(...);
```

Then interact with it like an object:

```c#
var id = response.Id;
var txt = resonse.Text;
```

And arrays work the same way:

```javascript
 {"Id":123,"Items":[{"Text":"Hello World!"},{"Text":"Hello World Again!"}]}
```

You would declare a dynamic variable that calls the API that returns that response:

```c#
dynamic response = Host.GetFromDynamic(...);
```

Then interact with it like an array:

```c#
var id = response.Id;
var txt = resonse.Items[0].Text;
var txt2 = resonse.Items[1].Text;
```


**Use When:** The response payload is JSON (though since you are not interacting with JSON - this is semantics).  This is the easiest way to interact with structured data.

**Avoid For**:  Non-structured data or data that does not have a JSON option.

>WARNING: Be careful as you code because while dynamics are powerful, you have no intellisense support and any error in the code such as a bad property or method will not be apparent until runtime.