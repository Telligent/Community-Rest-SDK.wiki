SSO, or single-sign on is the process of setting up Telligent Community to recognize that users from your site are logged in.  This means your site is managing user accounts, not Telligent Community.   Users will no longer log in using Telligent Community.

##When Should I Use SSO
- When your site has its own user base and authentication is managed by your site
- The above is true and you are actually allowing users to browse the community site.

##When Not TO Use SSO
- Your community and your site are on different domains
- You do not manage user accounts in your site
- You will not be sending users to your community site for normal, non-administrative browsing.

##How SSO Works

First, the SDK manages SSO itself, meaning you should not be using ANY of the SSO modules that ship with Telligent Community.  To setup SSO refer to the [Installation and Configuration Guide](Installation-and-Configuration), specifically the sections on preparing for SSO and the Host configuration SSO and localauthentication nodes.  This will help you configure the SDK for SSO.

SSO in the SDK uses a combination of URL redirects and cookies.  First, when SSO is enabled when you make a call using the SDK to a REST endpoint, behind the scenes the SDK contacts the community, validates the security context of the call and if it is valid, logs in the requesting user.  In turn the community writes a synchronization cookie identifying the last user it recognized.  This cookie is evaluated on subsequent request and altered if necessary.  What is important to note here is that **SSO will not be invoked until the first time you make a call using the SDK**.  Simply logging into your site is not enough.


##Invoking SSO Outside of REST requests
If you wish to force SSO, as in invoke the behind the scenes process the SDK does to communicate with community, you can do so using the Host object.

###Forcing The Login Process
To force a login you obtain your host as you would for any other operation and invoke ProcessSyncrhonizedLogin(returnUrl) method where *returnUrl* is the url you wish to be returned to when the process completes. This method gives you a signed url you will redirect to in order to login the user on the community side.  It instructs community to return you to the return url you specify.  This code is most appropriately done in your sites login code after you have authenticated the user successfully but before they are redirected back to a site page.

```c#

var host = Host.Get("default");
var url = host.ProcessSynchronizedLogin("http://mysite.com");
HttpContext.Current.Response.Redirect(url);
```


###Forcing the Logout Process
Logging out is similar to logging in accept on the host you invoke ProcessSynchronizedLogout(returnUrl).  You should execute this anytime a user is logged out of your site or users session(meaning the time you allow them to be logged per your rules, not necessarily web session) has terminated.

```c#

var host = Host.Get("default");
var url = host.ProcessSynchronizedLogout("http://mysite.com");
HttpContext.Current.Response.Redirect(url);

```

What happens in both of these processes is the methods will evaluate the user who just logged in or is logging out, formulates a securely signed url that identifies the user and where it should redirect to once it logs in that user.  Rather then redirecting to a return url  after logging in or out like is traditional, you redirect to newly created url to invoke SSO.   Community then sends you back to the return url you specified.