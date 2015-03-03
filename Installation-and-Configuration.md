There are 2 steps to installing and configuring the SDK.  It is an SDK(Software Development Kit) so the initial install would be into your code base where you will utilize it in your development process.  After you have done the development you desire, it needs to be deployed to your site.

##Installing In Visual Studio with NuGet
You can install the SDK directly from NuGet.org one of two ways.  You can use the NuGet interface in Visual Studio by searching for *Telligent Community Server SDK* from the nuget.org feed and clicking install:

![NuGet in Visual Studio](https://github.com/Zimbra/Social-Rest-SDK/blob/master/documentation/assets/nugetwindow.PNG)

_Or_ you can use the package manager console and execute the following command at the command prompt:

``
Install-Package CommunityServerSDK
``

