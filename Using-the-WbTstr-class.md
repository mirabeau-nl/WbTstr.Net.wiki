# Using the WbTstr class
The WbTstr class provides a fluent interface to configure WbTstr.Net

## Basic usage
In the most basic setup, the WbTstr class can be used to specify the webdriver that needs to be used.

    WbTstr.Configure()
        .UseWebDriver(SeleniumWebDriver.Browser.Chrome)
        .BootstrapInstance();

Calling the _.Configure_ method initializes the WbTstr class for configuration, the _.BootstrapInstance_ and _.Bootstrap_ methods must be called to finalize the configuration. Recommended is to configure WbTstr from a shared base test class. 

It is also possible to configure WbTstr using a configuration file (app.config). When using only file based configuration it is no longer required to call the _.Configure_ method. However, you can still use it to override file based configuration. It is still required to call the _.Bootstrap_ method, as in the example below. 

    <appSettings>
        <add key="WbTstr:UseWebDriver" value="Chrome" />
    </appSettings>

    WbTstr.Boostrap();

## Configure BrowserStack
The WbTstr class can also be used to configure BrowserStack, instead of calling the _.UseWebDriver_ method the _.UseBrowserStackAsRemoteDriver_ method is called. An example is shown below.

    WbTstr.Configure()
        .UseBrowserStackAsRemoteDriver()
        .SetBrowserStackCredentials("usr", "pwd")    // Recommendation: put credentials in a config file.
        .EnableBrowserStackLocal()                   
        .BootstrapInstance();

When calling the _.EnableBrowserStackLocal_ method, WbTstr will setup [BrowserStack Local](https://www.browserstack.com/local-testing) for testing on private networks.

A few handy methods are added to set BrowserStack capabilities:

    WbTstr.Configure()
        .UseBrowserStackAsRemoteDriver()
        .PreferedBrowser().IsChrome()
        .PreferedOperatingSystem().IsWindows()
        .PreferedScreenResolution().IsAny()
        .EnableBrowserStackProjectGrouping("projectName")
        .SetBrowserStackBuildIdentifier("buildIdentification")
        .BootstrapInstance();

For more information about these capabilities, see the BrowserStack [capabilities documentation](https://www.browserstack.com/automate/capabilities).

## Adding custom capabilities
Additional selenium, BrowserStack and/or custom capabilities can be added with the ._SetCapability_ method.

    WbTstr.Configure()
        ...
        .SetCapability("deviceOrientation", "landscape")
        ...
        .BootstrapInstance();

## File based configuration
The following tables shows what can be configured using file based configuration (more will be added).

| Key  |      Options |
|----------|-------------|
| EnableDebug |  false / true | 
| UseWebDriver |    Chrome / InternetExplorer / InternetExplorer64 / Firefox / PhantomJs / Safari  |
| EnableDryRun | true / false |
| EnableBrowserStackLocal | true / false |
| BrowserStackProject | non-empty string |

WbTstr will first look for environment variables before looking in the configuration file.
    




