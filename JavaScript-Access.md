When creating your web page you may want to access the XMPL objects from your JavaScript code. You may want to access the XMPL services, which would allow you to perform activities related to your XMPie campaign data, such as get a recipients ADORs, update their data, track activities. If you have an XMPL controller in your page you may want to access it as well.

If you are working with AngularJS, then calling the services from your code is a simple matter of including the `xmpResource` service, which should be available once you include the basic XMPL javascript (xmp.min.js).   
Accessing the controller, if one exists, is discussed in [[XMPL Controllers]].

But what if you do not program AngularJS code. Maybe you are simply looking to access the services from plain javascript. Or access the controller.     
XMPL provides simple accessors for the XMPL services, and controller if one exists.    
The accessors work even if you didn't define an angular app or an XMPL controller in your web page setup, but simply just included the (xmp.min.js) code, so that you will be able to use the XMPL services.

Let's see how this works

# Access the XMPL services in a regular page

Say you have an HTML page that you don't wish to connect to an XMPL controller, but do want to use the XMPL services (such as fetching ADORs). 