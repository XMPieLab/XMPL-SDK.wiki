When creating your web page you may want to access the XMPL objects from your JavaScript code. You may want to access the XMPL services, which would allow you to perform activities related to your XMPie campaign data, such as get a recipients ADORs, update their data, track activities. If you have an XMPL controller in your page you may want to access it as well.

If you are working with AngularJS, then calling the services from your code is a simple matter of including the `xmpResource` service, which should be available once you include the basic XMPL javascript (xmp.min.js).   
Accessing the controller, if one exists, is discussed in [[XMPL Controllers]].

But what if you do not program AngularJS code. Maybe you are simply looking to access the services from plain javascript. Or access the controller.     
XMPL provides simple accessors for the XMPL services, and controller if one exists.    
The accessors work even if you didn't define an angular app or an XMPL controller in your web page setup, but simply just included the (xmp.min.js) code, so that you will be able to use the XMPL services.

Let's see how this works

# Access the XMPL services in a regular page

To get the services of XMPL, the `xmpResource` service, from plain JavaScript use the `xmpResourceDriver` class. You can see an example of how to use it in [nonAngular.html](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/nonAngular.html#L22):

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

The `url` part is the address of the XMPL server that this service should work with, and the token identifies the project. You can get such an xmpcfg object from the Circle project page. Fore more info - [Getting Started](https://github.com/XMPieLab/XMPL-SDK/wiki/Getting-Started#2-download-configuration-file).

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

