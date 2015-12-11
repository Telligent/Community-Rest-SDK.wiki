There are 2 steps to installing and configuring the SDK.  It is an SDK (Software Development Kit), so the initial install would be into your code base - where you will utilize it in your development process.  After you have done the development you desire, it needs to be deployed to your site.

##Installing In Visual Studio with NuGet
You can install the SDK directly from NuGet.org in one of two ways.  You can use the NuGet interface in Visual Studio by searching for *Telligent Community Server SDK* from the nuget.org feed and clicking install:

![NuGet in Visual Studio](images/nugetwindow.PNG)

_Or_ you can use the package manager console and execute the following command at the command prompt:

``
Install-Package CommunityServerSDK
``

You will notice that 3 things happen after installation:  A reference is added to *Telligent.Rest.SDK* and 2 files are added to the root of your project:
- *communityServer_SDK.config*: This is where all the configuration settings are placed.
- *oauth.ashx*: The handler used in the OAuth process to receive information from Community.

##Configuring the SDK

**If you are using the ClientCredentialsRestHost or a custom REST host, the configuration desribed here is not necessary.**

Configuration consists of setting up the necessary pieces in your Community site, then configuring the SDK in the *communityServer_SDK.config* file in the root of your project.

###Inside the Community Control Panel

####Setting up the OAuth Client

1. Navigate to /controlpanel/Settings/manageoauthclients.aspx in your Community site.  You will need to be logged in as someone in the administrator's role.
2. Click the Add Client button and refer to the fields to determine what you should fill out:
  - **Name**: The name of this client for easy reference later.
  - **Description**: This is optional, but is informative.
  - **Main Url**: This is your application's Url, such as http://mysite.com.
  - **CallbackUrl**: This is the fully qualified path to the oauth.ashx file installed in the project.  It should be in the root of your website,  e.g. http://mysite.com/oauth.ashx.
  - **Client Type**: This should be set to "Confidential" because you are storing the secret on the web server.
  - **Allowed Authorization Grants: If you are going to not use your own user base, then you only need the *Authorization Code* grant.  If you plan on using your own users, then you need both the *Authorization Code* and *Client Credentials* grant.  Select *Trusted Client* if you wish to suppress the community asking for permissions as part of the OAuth flow.  This is recommended if you are using your own user base or if the application being used is trustworthy.
3. Click Save.
4. On the list screen, locate the client you added and click the client credentials button.  Record the client Id and client secret for later.  You can also return to this screen at any time.

##Alternate or Custom Hosts
If you are using an alternate host such as the ClientCredentialsRestHost or a custom derived RestHost, then the rest of this document is not relevant as you will create the hosts like any other class in your code.  If do not plan on using the default host, you can delete the *communityserver_SDK.config* file.

####Preparing for Single Sign On
If you do not intend to use SSO, or are using Community as the user base, then you can skip this section.
>*NOTE: SSO uses cookies, therefore your web application and your community site must exist on the same domain.

1.  Navigate to /controlpanel/membership/Options/SecurityOptions.aspx in your Community control panel.
2.  Under User Synchronization, set *Enable User Synchronization* to "Yes."
3.  Enter your domain in the *Cookie Domain* field.  If you are using a subdomain to separate your site and the community, enter *.yourdomain.com.
4.  For *Cookie Domain*, change the name to a name of your choice.  This is recommended for security reasons.  Record this name for use later.

###Setting up the SDK
The rest of the steps will be done against the *communityServer_SDK.config*, which was installed to the root of your project.

>NOTE: This file will more than likely contain settings specific to an environment such as production and development.  It is recommended that you keep a copy of the file per environment and that you rename locally then rename back when deployed.  There are many ways of doing this that are beyond the scope of this article. Consider yourself warned! :)

The easiest way to know how to configure this is to understand the file itself.  The is a proprietary configuration file that is read directly by the SDK.  This method limits potential conflicts with other types of configuration.  It has a specific structure organized by function.  To know what you need to fill out, let's examine the file itself.

```xml
<communityServerHosts>
  <host name="default" communityServerUrl="[Your Community Url">
    <oauth clientId="[Enter Oauth Client Id From Community]" 
           clientSecret="[Enter Oauth Client Secret From Community]" 
           callbackUrl="~/oauth.ashx" 
           cookieName="evoUser"
           defaultLanguage="en-US"
           anonymousUsername="Anonymous">
      <localAuthentication enabled ="false" membershipAdministrationUsername="admin" />
    </oauth>
	<sso enabled="false" synchronizationCookieName="EvolutionSync" />
	<remoteProxy enabled="false" callbackUrl="~/proxy.ashx" />
  </host>
</communityServerHosts>
```

####The Host node
The host node is the parent node, and is required.  This node defines the minimum set of configurations.  You can have multiple hosts.  You only need multiple hosts if your application is communicating to multiple instances of Community Server or if, for some reason, you needed to apply different settings depending on scenarios as these are not configurable at runtime. If you do need more than one, simply add another  *host*  node under the first with the same structure and a new name. Most solutions only require one.

- **name**: This uniquely identifies this host and is used when you are retrieving a host to interact with, which is how most of the SDK functions are done. *(Required)*
- **communityServerUrl**:The fully qualified url of your Community Server site. e.g. http://community.mysite.com/ *(Required)*

####host/oauth Node (Required)
This node defines how the requests made to the REST API are authenticated.  It will also be the foundation for SSO and the user synchronization process.

- **clientId**: The client Id generated when you created an OAuth client in the community previously. *(Required)*
- **clientSecret**: The client secret generated from your OAuth client in the community previously. *(Required)*
- **callbackUrl**: Application-escaped url of the oauth.ashx file installed into your code base. Generally it is at the root so the default value is fine, however you can relocate it.  *(Required)*
- **defaultLanguage**: Generally this is not used and could be removed in a future release.  REST requests generally return user-generated content which is not translated by the Community platform.
- **anonymousUsername**: When a user is not authenticated, this user's security context is used to represent an unauthenticated state.  This should be left as Anonymous to mirror the community.  At minimum, this user should only belong to the  "Everyone" role in community to avoid security information disclosure issues. *(Required)*

####host/oauth/localauthentication node (optional)
This node is used when you want to use users in your system and not authenticate with Community users.  You can omit this section or set enabled to false if you do not want to use it.

>Note: Even though you are using your user base, a user must still exist in Community matching the user's username and email address from your system in order to apply security. If the user does not exist in Community, an attempt to create it will be made.

- **enabled**: Turns this feature on or off.  Same as removing the node.
- **membershipAdministrationUsername**: This is the user the SDK will use when it needs to create the user in Community.  This user must be in a role that has manage membership and impersonate user permissions in Community *(Required)*

When using local authentication, configuration is not enough, you still need to provide a way for the SDK to know who is logged on and that information is known only to your application.   When your application starts(or where appropriate for your application) you need to provide a function definition on the host that allows you to tell the SDK who the current user is:

```c#

            Host.Get("default").ResolveLocalUser = (host, resolveArgs) =>
            { 
                return new LocalUser(userNameOfLocalUser,emailOfLocalUser);
            };
```

Username and email address are always required and must be unique in your community.

####host/sso node (optional)
This node is optional. Including it in an enabled state turns on Single Sign On.  Note that this node requires configuration of localAuthentication and using your own user base because SSO is telling Community you logged in to a 3rd Party site and therefore should log them in to Community, not vice versa.

>IMPORTANT: Configuring the SDK to use SSO is not a complete SSO solution in the sense that Community Server only knows to generate a Sync cookie and accept requests to authenticate users.  You will need to customize widgets in Community Server to point links such as login and logout to your site.

- **enabled**: Turns this feature on or off.  Same as removing the node.
- **synchronizationCookieName**: The name of the cookie you specified when configuring User Synchronization in your community. *(Required)*

####host/remoteProxy node (optional)
When you use this all Urls returned in REST requests that are community based will be replaced with a call to an individual handler defined in the callbackUrl property.  You can choose to redirect specific urls to different locations by handling Host.GetRedirectUrl(...).  If you do not specify a delegate, the urls will directed to the intended url.

- **enabled**: Turns this feature on or off.  Same as removing the node.
- **callbackUrl**: A relative, application escaped url to an .ashx(HttpHandler) file that represents the built-in handler Telligent.Evolution.Extensibility.Rest.Version1.UrlProxy. *(Required)*

##Deployment

The last step in development is to deploy your work to your site.  Now, there are many ways to deploy code, and this guide makes no specific recommendation.  You can use anything from the Web deploy process, continuous integration or do it by hand...we won't judge.  Instead, this will call out what must go to the application.

>IMPORTANT: Remember when it was recommended to keep a copy of the communityServer_SDK.config per environment?  This is where that becomes important.  Remember that when you deploy you must deploy values appropriate to the destination environment.  Those may or may not be the same as the source environment.  Failing to do this will result in the SDK failing.  Also be sure that if the destination environment is a different install of Community that you have repeated the Community setup portions in this environment.  You have now been warned twice! :)

The following must be deployed to your application/application server:

1. The *Telligent.Rest.SDK.dll file* to the /bin directory of the application.
2. The *oauth.ashx* file to the application root **OR** to the path specified by the configuration.
3. The *communityServer_SDK.config* file to the application root configured for the destination environment.
4. Any binary or supporting files required by your implementation...this is all you.
5. If you are using remote proxy create a generic http handler(.ashx) file that uses *Telligent.Evolution.Extensibility.Rest.Version1.UrlProxy* as its base class.  Record the url of this new file in the callbackUrl property of the remoteProxy node.


