## Configure browser ##
For configuring the Browser you first call the Configure method.	

	WbTstr.Configure()
Which you can chain with required configuration options, by example:

	WbTstr.Configure()
	.PreferedBrowser().IsChrome();

When all the configuration is set you call the Bootstrap method:
	
	WbTstr.Bootstrap();


### BrowserStack ###
As we're a big fan of cloud testing services we have support for BrowserStack.
It's as easy as 
	
 	WbTstr.Configure()
	.UseBrowserStackAsRemoteDriver()    	// use BrowserStack
	.EnableBrowserStackLocal()				// start BrowserStack local VPN and set browserstack.local capability
	.EnableDebug()							// enabled debug mode on BrowserStack
    .PreferedBrowser().IsChrome()			// set browser
    .PreferedOperatingSystem().IsWindows() 	// set OS
    .PreferedScreenResolution().IsAny();	// set screen resolution
	WbTstr.Bootstrap();

If you're using BrowserStack local make sure you set the following settings:

- BrowserStackUsername
- BrowserStackPassword

This can be done in the .appconfig file or in the environment variables.   