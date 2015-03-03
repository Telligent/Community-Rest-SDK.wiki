There are 2 steps to installing and configuring the SDK.  It is an SDK(Software Development Kit) so the initial install would be into your code base where you will utilize it in your development process.  After you have done the development you desire, it needs to be deployed to your site.

##Installing In Visual Studio with NuGet
You can install the SDK directly from NuGet.org one of two ways.  You can use the NuGet interface in Visual Studio by searching for *Telligent Community Server SDK* from the nuget.org feed and clicking install:

![NuGet in Visual Studio](https://github.com/Zimbra/Social-Rest-SDK/blob/master/documentation/assets/nugetwindow.PNG)

_Or_ you can use the package manager console and execute the following command at the command prompt:

``
Install-Package CommunityServerSDK
``

You will notice 3 things happen after installation.  A reference is added to *Telligent.Rest.SDK* and 2 files are added to the root of your project:
- *communityServer.SDK.config*: This is where all the configuration settings are placed
- *oauth.ashx*: The handler used in the OAuth process to receive information from community.

##Configuring the SDK
Configuration consists of setting up the necessary pieces in your Community site, then configuring the SDK in the communityServer_SDK.config file in the root of your project.

###Inside the Community Control Panel

####Setting up the OAuth Client

1. Navigate to /controlpanel/Settings/manageoauthclients.aspx in your Community site.  You will need to be logged in as someone in the administrators role.
2. Click the Add Client Button and refer to the fields to determine what you should fill out:
  - **Name**: The name of this client for easy reference later
  - **Description**: This is optional but is informative
  - **Main Url**: This is your applications Url such as http://mysite.com
  - **CallbackUrl**: This is the fully qualified path to the oauth.ashx file installed in the project.  It should be in the root of your website.  e.g. http://mysite.com/oauth.ashx
  - **Client Type**: This should be set to 'Confidential' because you are storing the secret on the web server.
  - **Allowed Authorization Grants: If you are going to not use your own user base, then you only need the *Authorization Code* grant.  If you plan on using your own users then you need both the *Authorization Code* and *Client Credentials* grant.  Select *Trusted Client* if you wish to suppress the community asking for permissions as part of the OAuth flow.  This is recommended if you are using your own user base or if the application being used is trustworthy.
3. Click Save.
4. On the list screen locate the client you added and click the client credentials button.  Record the client Id and client secret for later.  You can also return to this screen at any time.

####Preparing for Single Sign On
If you do not intend to use SSO or are using community as the user base then you can skip this section.
>*NOTE: SSO uses cookies, therefore your web application and your community site must exist on the same domain.

1.  Navigate to /controlpanel/membership/Options/SecurityOptions.aspx in your Community control panel.
2.  Under User Synchronization, set *Enable User Synchronization* to 'Yes'.
3.  Enter your domain in the *Cookie Domain* field.  If you are using a subdomain to separate your site and the community enter *.yourdomain.com.
4.  For *Cookie Domain* change the name to a name of your choice.  This is recommended for security reasons.  Record this name for use later.

###Setting up the SDK
The rest of the steps will be done against the *communityServer_SDK.config* which was installed to the root of your project.

>NOTE: This file will more than likely contain settings specific to an environment such as production and development.  It is recommended that you keep a copy of the file per environment and that you rename locally then rename back when deployed.  There are many ways of doing this that are beyond the scope of this article. Consider yourself warned! :)

The easiest way to know how to configure this is to understand the file itself.  The is a proprietary configuration file that is read directly by the SDK.  This method limits potential conflicts with other types of configuration.  It has a specific structure organized by function.  To know what you need to fill out, lets examine the file itself.

```xml
<communityServerHosts>
  <host name="default" communityServerUrl="[Your Community Url">
    <oauth clientId="[Enter Oauth Client Id From Community]" 
           clientSecret="[Enter Oauth Client Secret From Community]" 
           callbackUrl="~/oauth.ashx" 
           cookieName="evoUser"
           defaultLanguage="en-US"
           anonymousUsername="Anonymous">
      <localAuthentication enabled ="false" membershipAdministrationUsername="admin" userResolver="">
        <sso enabled="false" synchronizationCookieName="EvolutionSync" />
      </localAuthentication>
    </oauth>
  </host>
</communityServerHosts>
```

####The Host node
The host node is the parent node and is required.  This node defines the minimum set of configuration.  You can have multiple hosts.  You only need multiple hosts if your application is communicating to multiple instances of Community Server or if for some reason you needed to apply different settings depending on scenarios as these are not configurable at runtime. If you do need more than one, simply add another  *host*  node under the first with the same structure and a new name. Most solutions only require one.

- **name**: This uniquely identifies this host and is used when you are retrieving a host to interact with which is how most of the SDK functions are done. *(Required)*
- **communityServerUrl**:The fully qualified url of your Community Server site. e.g. http://community.mysite.com/ *(Required)*
