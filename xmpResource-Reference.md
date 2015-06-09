The following is a complete reference to the `xmpResoruce` service provided with XMPL. You can use this service for implementing activities around the project data, such as retrieving the ADOR information for a recipient, adding new recipients, sending emails etc.

#Setup

This section discusses setup in Angular JS environment.
For plain JavaScript - non angular setup go to [[JavaScript Access]].

To setup `xmpResoruce` you must first include the XMPL javascript code (`xmp.min.js`, or other versions of it). 
     
Then in your application module, include a reference to the `xmp.services` module, which contains the service. For example:

````javascript
var myApp = angular.module('myApp', ['xmp.services']);
````

Finally from any definition (directive, service, whatnot) that requires the usage of `xmpResource`, add it as an injected source. For example:

````javascript
myApp.controller('aController', 
   ['$scope','xmpResource',function ($scope,xmpResource) {
   // do something with xmpResource
}]);
````

#The access object

To carry out the `xmpResource` tasks, it must have a connection to a certain XMPL server and in it to a certain project (campaign). There are two ways to pass connection data to `xmpResource`:

1. You can pass `access` data object in any method call via an optional `options` variable.
2. `xmpResource` has a member named `access` which holds a default access data object. When methods are called without an `access` containing `options` variable, this default is used. The default may be defined at configuration time, or later via setting the `access` member directly.

An access object looks like this:

````javascript
{ 
    url: 'YYYYY',
    accessToken: 'XXXXX', 
    serviceToken: 'ZZZZZ'
}
````

The `url` member holds the address of the XMPL server, more precisely it's REST services layer base URL.    
`accessToken` is an identifier of the project, and provided so that `xmpService` knows exactly which project to draw data from.
`serviceToken` is a login key that is retrieved in an initial login process with `xmpService`.

You can get a definition of the access object to use for your project from Circle. Download an `xmpcfg.js` file from Circle as explained [here](https://github.com/XMPieLab/XMPL-SDK/wiki/Getting-Started#2-download-the-configuration-file) and open it in a text editor to review the `url` and `accessToken`.

Note that `serviceToken` is missing. `serviceToken` is not initially provided. It is something that you get by making a first login call to `xmpResource`. Prior to using any other method of `xmpResource` in a page you must call its `login` method, to retrieve a `serviceToken`. Then set this token as the `serviceToken` member of the access data object, and you are ready to make other calls.

Another note. For some methods (where specified) your `accessToken` member is not just the identifier provided in the `xmpcfg.js` file. Rather, to make the call you are required to also prefix the access token with a temporary `circle` token that is dependent on a user login. This is not the case for most methods, and is explained below in [Extra Circle token](https://github.com/XMPieLab/XMPL-SDK/wiki/xmpResource-Reference#extra-circle-token).

#Configuration and properties
	
`xmpResource` allows for an optional configuration. You can configure it in your module definition, using the `config` method of an AngularJS module. For example, the following configures default access data per the `access:xmpcfg` object defined in xmpcfg.js:

````javascript
var myApp = angular.module('myApp', ['xmp.services'])
.config(['xmpResourceProvider', function(inProvider) {
	// xmpcfg.access is defined externally at the xmpcfg.js
    inProvider.configure({
      access:xmpcfg.access
    });
}]);
````

This sets up a default access object that `xmpResource` can use to access the remote server.
Other members that can be set at configuration time in the same manner are:

* `timeout` - Timeout for HTTP requests. In milliseconds.
* `debugEnabled` - Enable debug messages for library. Will be written to console.
* `dontCacheGets` - Instruction to avoid caching get requests. Use this in case that you are updating the Project data outside of XMPL methods (for example, if the data source is a SQL server that you update from another source).


Any of the initial configuration options becomes a member of the same name of `xmpResource` that you can access and modify at any later time.

#methods
general comment [access data, callbacks, promise]
login

#get recipient data
##getRecipientADORs
##getRecipientsCount
##getRecipientsIDFromIndex
##getRecipientQueryStatus
##getAssetFetchingURL

#getting project data
##getSchema
##getDocuments
##getEmailDocuments
##getEmailTouchpoints
##getEmailFooters

#changing recipient data
##saveRecipientADORs
##addRecipient

#generation jobs
##startGenerationJob
##getGenerationJobStatus
##getGeneratedFileFetchingURL
##fetchGeneratedFile

#tracking
##addDefaultTrackingParameters
##trackEvent

#email	
##sendEmail
##changeUnsubscribeStatus

#debugging:
##debug
##error

#adors scan:
##populateRecipientADORsInExpression
##declareRecipientADORsInExpression
##declareRecipientResolvedADORsInExpression
##declareRecipientADORsInAttributes
##populateRecipientADORsInAttributes
##declareRecipientADORsInJQueryElement
##createDefaultRetrieveDictionaries
##populateRecipientADORsInJQueryElement


# Extra Circle token