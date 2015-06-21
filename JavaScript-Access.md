When creating your web page you may want to access the XMPL objects from your JavaScript code. You may want to access the XMPL services, which would allow you to perform activities related to your XMPie campaign data, such as get a recipients ADORs, update their data, track activities. If you have an XMPL controller in your page you may want to access it as well.

If you are working with AngularJS, then calling the services from your code is a simple matter of including the `xmpResource` service, which should be available once you include the basic XMPL javascript (xmp.min.js).   
Accessing the controller, if one exists, is discussed in [[XMPL Controllers]].

But what if you do not program AngularJS code. Maybe you are simply looking to access the services from plain javascript. Or access the controller.     
XMPL provides simple accessors for the XMPL services, and controller if one exists.    
The accessors work even if you didn't define an angular app or an XMPL controller in your web page setup, but simply just included the (xmp.min.js) code, so that you will be able to use the XMPL services.

Let's see how this works

# Access the XMPL services in a non XMPL page

To get the services of XMPL, the `xmpResource` service, from plain JavaScript include just the `xmp.min.js` and use the `xmpResourceDriver` class. You can see an example of how to use it in [nonAngular.html](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/nonAngular.html#L22):

````html
<script>
    var res = new xmpResourceDriver({configuration:xmpcfg},true,true);
    res.ready(function(){
    	res.getRecipientADORs(
                res.recipientID,
                null,
                function(data){$('#txtArea').val(JSON.stringify(data))});
    });
....
````	

The first line creates a new instance of `xmpResourceDriver`. The first parameter is an object determining how to start up the underlying `xmpResource` object. In this case a `configuration` object is passed holding a reference to `xmpcfg` which looks like this (it's defined in another file):

````javascript
{
    access: { 
            accessToken: 'XXXXX', 
            url: 'YYYY',
        }
}
````

The `url` part is the address of the XMPL server that this service should work with, and the token identifies the project. You can get such an xmpcfg object from the Circle project page. Fore more information, go to the [Getting Started](https://github.com/XMPieLab/XMPL-SDK/wiki/Getting-Started#2-download-the-configuration-file) page.

Once you have an `xmpResource` object initialized like this you can use it as if it were an `xmpResource` object using the same interface. For example, the following grabs the ADORs values for 'Jane.Jones':

````javascript
res.getRecipientADORs('Jane.Jones',
                      null,
                      function(data){
                          $('#txtArea').val(JSON.stringify(data))
                      });
````

The 3rd parameter of the function is a callback that gets the recipient data returned for this recipient. It simply places it in the `txtArea` text area element as value.

When using the services through JavaScript the same rules apply as to using `xmpResource`. The first call should be a login call. You can either make the call yourself (either call `login`, or call `getRecipientADORs` with login flavor), or let xmpResourceDriver do it for you. Simply pass `true` as the 2nd parameter:

````javascript
var res = new xmpResourceDriver({configuration:xmpcfg},true,true);
````

Passing `true` as the 2nd parameter executes `login`.
In this example the 3rd parameter is also used, passing `true`. In this case the `login` service will also decipher the recipient ID from the URL. Use it if you are using a similar method to the XMPL controllers, looking at the URL for source of fetching the recipient ID. Per the earlier example you can tell that this is not mandatory, and you can use other means to determine the recipient ID.

If you do, however, ask `login` to decipher the recipient ID, it will be later available with as a member named `recipientID`.

Note that whether you run login or not, calls to the `xmpResourceDriver` after initialization should be made AFTER  it is ready. This is normally not immediately so after the instance is created (Normally because the document needs to be ready, or the login call needs to be made). To overcome this, put the code in a callback to its `ready` function, like this:

````javascript
var res = new xmpResourceDriver({configuration:xmpcfg},true,true);

res.ready(function(){
    // do something with res.
});
````

Not sure that it got through, so noting clearly - to do all this you don't have to go through all the page setup normally done for XMPL pages. Simply include the library javascript, and have a project setup in circle (so you'll have the xmpcfg configuration) and that's it. No `ng-app`, no `ng-controller`.

# Access the XMPL services in an XMPL page

Now, let's move to a case where you have an XMPL page and you want to access the services from your plain JavaScript code (non-angular). In this case there's a bit of hupla to follow. You will be using the same `xmpResourceDriver` class, but the initialization is slightly different, as you will want to share the `xmpResource` instance of the XMPL page. Add this code to your JavaScript code:

````javascript
xmpApp.run(['$injector',function($injector)
{
   var res =  new xmpResourceDriver({injector:$injector})
}]);
````

The `run` method is a handler of AngularJS applications that is executed when the application starts. It passes and `injector` object to the driver instead of the configuration file. Through the `injector` object the `xmpResourceDriver` will ask for the instance of `xmpResource` of the application.

For AngularJS programmers - if you have your own application module, and not using the default one for XMPL, use it instead.

If you are not sure how to get the application object then passing the element on which you placed the `ng-app` directive is just as good, and you can do it on the `$(document).ready` jQuery handler, like this:

````javascript
$(document).ready(function()
{
  new xmpResourceDriver({element:$('[ng-app]')}).ready(/*..do something with it..*/);
....
````

Depending on the desired usage, you will have to figure out what's best for you.

Note that also in these cases you can determine to do `login` and whether to decipher the recipient ID based on the URL.

# Access the XMPL controller

Say you have an XMPL page, and you got some JavaScript code that should access this controller, for its precious `xmp` structure (see here for details - [XMPL Controllers](https://github.com/XMPieLab/XMPL-SDK/wiki/XMPL-Controllers#the-xmp-data-structure)).

The XMPL library provides a driver to the controllers, and you should be able to initialize it with a controller. Here is how:

````javascript
new xmpControllerDriver(
    $('[ng-controller="XMPPersonalizedPage"]')
    ).xmp.recipientID
````

Simple! Just pass the jQuery object on which the controller is setup, and you can use two valuable members:

1. `xmp` - the XMP data structure.
2. `scope` - the controller AngularJS scope. you can use it to make *calls* to the controller methods.

Important to note that you should run this type of code from $(document).ready or later, so that jQuery is already loaded and functional.
You can find example of this usage in the JavaScript sample showing how to access on controller data from another - [sampleParent.js](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/js/sampleParent.js#L51).

