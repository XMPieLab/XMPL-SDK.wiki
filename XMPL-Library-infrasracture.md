This entry discusses two elements of a personalized site that are required for its setup:
* the XMPL library
* the xmpcfg.js configuration file

There's a little bit of AngularJS talk here, if you don't get it, no worries, simply skip. AngularJS details are given to those who are familiar with this system and may want to use some elements of it independently.

# XMPL library

The XMPL library is comprised of the following files.

1. xmp.min.js / xmp.clean.min.js - a Javascript file defining the custom HTML tags and attributes, as well as page controllers and services to be used by the library. The *.clean.* version of the file does not include AngularJS source code, in case that you are using angular independently in your site.
2. xmp.css - a stylesheet definition file setting up appearance for some of the tags defined by xmp.min.js.
3. an Images folder - used by xmp.css and xmp.min.js for several tags implementation.

The main file here is xmp.min.js. It defines 3 AngularJS modules that provide the XMPL solution:

1. `xmp.services` - defines `xmpResource`. An AngaulrJS service that implements the connection to the XMPL Server for performing all the personalization related activities - fetching data, adding and updating recipients data, tracking and so on and so forth. The service can be pre-configured to connect to a single Campaign/Project. However, any method in the service can also accept connectivity information, to allow using multiple Campaigns data in the same page (or at least, avoid the pre-configuration).
2. `xmp.controllers` - defines 2 controller types. 
    * `XMPPersonalizedPage` is a controller for a page that is loaded personalized. The personalization is either based on a landing page URL which contains the recipient ID, or that this recipient ID was passed by cookies (something handles by the controller) to other pages. 
    * `XMPAnonymusPage` is a controller for a page that is not initially personalized. Personalization may happen later by way of submitting a registration form that is built on top of it, or by programmatic means.    
Both controllers lay the infrastracture for loading and saving recipient data, and sharing this data with the HTML elements and attributes (directives) that are resident inside their controlled area. For example, `XMPPersonalizedPage` controller, when loaded, collects all adors names that are used in the page, and requests their values, based on the recipient ID defined via the page browser URL.
3. `xmp.directives` - defines many multiple directives - custom elements and attributes - that you can add to your webpage for the sake of personalization. For the person not so savvy with AngularJS these are the primary tools for personalization. The directives share with the container XMPie controllers the recipient data to minimize data access efforts and therefore go together with it (meaning they are mostly meaningless outside its scope.

In addition to the 3 main modules the xmp.min.js code includes also:

1. `xmp.app` - the default application to be used in ng-app tag. The application makes the XMPL 3 modules available to the HTML page and javascript code. In addition it pre-configures the xmpResource module with the connection data defined by the **xmpcfg.js** file.
If you are familiar with AngularJS, you may define your own application. If doing so, then to expose all XMPL functionality include the 3 modules. In addition you should configure the xmpResource service with the XMPL connection data.
2. `xmpResourceDriver` and `xmpControllerDriver` javascript classes - these classes are intended for use if you want to access the XMPie functionality from plain javascript (non AngularJS). They define some convenience methods for accessing the services layer, and methods for accessing an XMPie controller data.


# The xmpcfg.js file

The file downloaded from a Circle Project contains a javascript definition of the connection data to the Circle Project (and through it to the uProduce campaign supporting it). A typical xmpcfg.js file looks like this:

````javascript
var xmpcfg = {
	access: { 
		accessToken: 'A KEY', 
		url: 'A URL'
	}
};
````

(other keys may be defined under `access`, they are irrelevant to the functionality of the library).

The file defines an xmpcfg object with a single 'access' key. In it there are two keys - 
* `accessToken` - Essentially, this is an identifier of the Circle Project for the XMPL Server to use in order to identify this project/campaign out of the available projects/campaigns.
* `url` - The URL of the XMPL server to use for this web page

For AngularJS users, especially if you define your own `ng-app` application, know that you should use this data (or the likes of it) to connect to the XMPL server. This data may be pre-configured on the `xmpResource` service using a `.config` statement:

````javascript
myApp.config(['xmpResourceProvider', function(inProvider) {
	// 	xmpcfg is defined externally at the site.
    inProvider.configure({
      access:xmpcfg.access
    });
}])
````

This will setup default configuration for xmpResource service. While you can still call the various service methods with a different access data, know that this will serve as default in the case that you don't. The XMPie controllers defined in `xmp.controllers` assume that `xmpResoruce` is pre-configured and don't pass additional access data when using it methods.

