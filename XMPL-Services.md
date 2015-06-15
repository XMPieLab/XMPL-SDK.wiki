The XMPL controllers connect to the XMPL server through a services layer named `xmpResource`. `xmpResource` is an AngularJS service that connects to the XMPL server REST calls to implement functionality such as getting ADORs and updating ADOR values, adding new recipients and performing general project queries, such as fetching the email documents list. The service has a method for each function of XMPL.

The `xmpResoruce` service can be valuable to the webpage coder who wishes to implement behaviors that go beyond what the XMPL controllers provide. In fact, it can be used by itself in pages that do not contain XMPL controllers or attributes at all, or even in pages that are not angular JS based, with plain Javascript calls.

This entry will discuss how to set up `xmpResource` in case you are using it in your AngularJS application. To learn how to use it in plain Javascript, refer to [[JavaScript Access]]. For full method listing, refer to [[xmpResource Reference]].

# Accessing `xmpResource` within the XMPL Default Application

The default XMPL application is used when you apply `ng-app="xmp.app"` to your HTML page. In this case accessing the `xmpResource` service from a directive or a controller is the same as any other resource that you would use. For example, if you define a new controller, your code will look similar to the following:

````javascript
controllersModule.controller('MyController', 
                             [$scope,'xmpResource',...
                             function ($scope,xmpResource...) {

// ... The controller Code...

xmpResource.getSchema(null,function(inSchema){console.log(inSchema)},null);
}]);
````

`xmpResource` is injected like any other resource, and is used in the controller code.

# Accessing `xmpResource` within your AngularJS Application

Using `xmpResource` in your application, outside of the default XMPL application, is similar to how it is used in the default application. However, several setup procedures are required:

* Firstly, you should remember to include the XMPL JavaScript code, so your HTML code should look similar to the following:
````html
    <script src="./deps/jquery/jquery-1.10.2.min.js"></script>
    <script src="./deps/xmp/js/xmp.min.js"></script>
````
* Secondly, when defining your application, refer to the services module `xmp.services`. For example, here is the definition of the default XMPL application:

````javascript
var xmpApp = angular.module('xmp.app', [
	'xmp.directives',
  	'xmp.controllers',
  	'xmp.services'
])
````

Note that the last module is `xmp.services`.

* (Optional) Now set up the service with a default configuration. The configuration can hold access data to the XMPL server - its URL and access token. This is optional because it might be that in your site you do not have a default configuration, and to every method you pass the matching access data. The default XMPL application does have a default configuration defined in the xmpcfg.js, and it only needs to wire it up with the service. It uses the config method of the application module, with the `xmpResource` provider:

````javascript
xmpApp.config(['xmpResourceProvider', function(inProvider) {
    inProvider.configure({access:xmpcfg.access,timeout:xmpcfg.timeout});
}])
````

Note that the `configure` method is called not only with `access`, which provides the access data, but also with timeout which defines a request timeout duration. The `access` member contains the access data to the XMPL server
and looks as follows:

````javascript
{
    access: 
    { 
        accessToken: THE_TOKEN, 
        url: THE_URL
    }
}
````

# Access Data and Required Login

`xmpResource` uses the access data provided in the configuration or on a per call basis to communicate with an XMPL server.

The access data initially contains two members:

1. `url` - The URL of the XMPL server to communicate with
2. `accessToken` - Identifier of the project which should provide the data (recipients, assets, etc.)

As is, the access data is not enough to make calls to the server. The `login` method must be called first and be provided with the access data. It will then return a value which is a dictionary that has a single key named `serviceToken`. The value for this key should be added to the access data using the same key, and now you can use this access data to make other calls to xmpResource.

It should look similar to the following:

````javascript
var accessData = {...} // my access data

xmpResource.login(null,null,false,{access:accessData},function(value){
 accessData.serviceToken = value.serviceToken
})
````

An alternative is to set up the `xmpResource` instance with a default access data either through the initial configuration, or by setting the `access` member directly. In this case, the login will look as follows:


````javascript
var accessData = {...} // my access data

xmpResource.access = accessData;

xmpResource.login();
````

The `login` method sets up the service token automatically on its member access object.

A shortcut is available with `getRecipientADORs` that allows to run this method and the `login` method together, so there's no need to make two calls.

For more information about the available methods, refer to [[xmpResource reference]].