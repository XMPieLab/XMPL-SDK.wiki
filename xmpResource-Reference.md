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

#Methods

The `xmpResource` methods carry out some data retrieve or manipulation over the data at the remote server. Using an underlying AngularJS `resource` object, They are all performing asynchronous HTTP calls (at least by default) and return *promise* objects. If you are familiar with Angular JS *promise* objects, you can use the result like you do with other *promise* objects. In addition any such method accepts callback for both success and failure scenarios, and allow you to implement using the call result in this manner instead of *promises*.

All methods require the existence of access data, either as a default defined in `xmpResource.access` member (which you setup through `config` or directly on the member) OR that you passed to the method as an option.
Note that initially (As the page loads) the access data contains only the `url` member and the `accessToken`. You must add a `serviceToken` member with the result of a call to the `login` method of `xmpResource`. There is a shortcut for `getRecipientADORs` call that allows combining `login` with to save the need for two calls - but other cases **require** an initial call to login. Important - call `login` only once. When you already have the `serviceToken` then for the page session it is no longer required to make another call.

## login 

**Prototype**: 
````javascript
login(
    [inChachedServiceToken],
    [inCachedRID],
    [inWithRIDDeciphering],
    [inOptions],
    [inRunWhenSuccess],
    [inRunWhenFailed])`
````

**Parameters**:
- `inChachedServiceToken`: [optional, null] A cached service token from a previous call to login, server may return it if not expired 
- `inCachedRID`: [optional, null] A cached recipient ID from a previous call to login, if passed then RID deciphering will use it as the returned RID in case one cannot be deciphered from the URL
- `inWithRIDDeciphering`: [optional, false], Boolean, determining whether login should try to decipher a recipient ID from the page URL in addition to returning the service Token. This is good for pages using URLs in the form of XMPie page URLs, in which case the call can retrieve the intended recipient ID.
- `inOptions`: [optional,null] Options object can contains a single `access` member which may be used for the login instead of the default pre-configured access object.
- `inRunWhenSuccess`: [optional, null], callback to call on success. `inRunWhenSuccess(result,httpResponseHeaders)`
- `inRunWhenFailed`: [optional,null], callback to call on failure. `inRunWhenFailed(httpResponse)`

**Return value**:    
a Promise object:
````javascript
{
    serviceToken:the_service_token,
    recipientID:the_recipient_id
} 
````

`serviceToken` has the fresh service token, that should be added to the access object.
`recipientID` has the recipient ID in case `inWithRIDDeciphering` is true.

**Description**:    
Login is the first call to the service, aiming to get a service token.
In addition, if passing a site URL it can retrieve a recipient ID from it, if formed like XMPie purls.
The method accepts previous cached RID and service token - pass null if there's no such cache. `inWithRIDDeciphering` will tell the method to ask for RID deciphering from the current site url. Pass false if you don't want such deciphering - do that, as the server will fail if the URL misfits.

For the sake of convenience, `xmpResoruce.access.serviceToken` is set with the retrieved token. This will allow calling	later methods without having to pass it in the options structure (as is the case for service URL and access token which are normally	configured in the initial configure method).

#get recipient data
##getRecipientADORs
**Prototype**: 
````javascript
getRecipientADORs(
    inRecipientID,
    [inOptions],
    [inRunWhenSuccess],
    [inRunWhenFailed])`
````

**Parameters**:
- `inRecipientID`: The recipient ID of the recipient for whom to get the ADORs
- `inOptions`: [optional, null] options object. See below for details
- `inRunWhenSuccess`: [optional, null], callback to call on success. `inRunWhenSuccess(result,httpResponseHeaders)`
- `inRunWhenFailed`: [optional,null], callback to call on failure. `inRunWhenFailed(httpResponse)`

**Return value**:    
a Promise object containing a key value mapping where the key is the ADOR name, and the value is the result. For example:

````javascript
{
    "first name":"gal",
    "last name":"kahana",
    "courses":[
       {"name":"calculus","hours":"8"},
       {"name":"logic","hours":"4"},
       {"name":"C++","hours":"10"}
    ]
}
````
The result returns `first name` and `last name` ADORs, which are regular values, and `courses` which is a table ADOR - represented as an array with key value objects for each item.

**Description**: 

getRecipientADORs requests ADOR values for `inRecipientID` per the `inOptions` options structure provided.
options may have:    
* `access` [optional] - access data for the call. If null will use the service default.
* `adors` [optional] - array of requested ADORs. if not provided, all ADORs will be retrieved
* `async` [optional] - if not passed, a result is returned that when complete will have the recipient data key/value object. if true, an async request will start a query job on the server, and return with a job ID. 
later that ID may be requeried mutliple times with `getRecipientQueryStatus`. 					`getRecipientQueryStatus` will return a status. when the status is ready it will also return the key value pair that are the recipient values for the ADORs list.
* `login` [optional] - login data, for login + query
* `resolved` [optional] - array of ador names. Adors in this list should go through asset resolving. Note that it may be that 'resolved' will appear but 'adors' will not
* `noCache` [optional] - boolean. don't use cache for this retrieve
* `idIsIndex` [optional] - boolean. Notes that the recipient ID passed is actually not its ID, but rather its index in the arbitrary collection of recipients. This should be used for simple iterations, from 0 to the recipients count which can be retrieved through `getRecipientsCount`.

returned result, if non-async, is a dictionary of key-value, where a key is ADOR name, and value is the ADOR value. If async, will return job id, status, and if done, also the dictionary with key-value providing the ADOR names/values.

####uImage

Note that in case of ADORs that are implemented as uImage, the return value will not be a string, but rather an object defining	an async job, like this:    
````javascript
{
    "uImage":true,
    "jobID":THE_ASYNC_JOB_ID,
    ["status":CURRENT_STATUS]
}
````

* 'uImage' is a flag to mark this object as uImage (this will enable future devs).
* 'jobID' is an async job id started for this uImage calculation.
* 'status' is an optional data providing

If this is the case, use an async job loop to wait for the actual value. See `getRecipientQueryStatus` for getting status and final value.


####login

`getRecipientADORs` may be optionally used for login, and spare the need for an initial `login` call. This is useful when the page calls `getRecipientADORs` as an initial,mostly, phase, to save the need for extra REST call.  
in this case pass the login requirements via the `inOptions` structure:

````javascript
inOptions = 
{
    ....
    login:{
        cached:	{
	    serviceToken:inChachedServiceToken,
	    recipientID:inCachedRID
        }
    }
}
````
	
Note that in this cases `inRecipientID` will be NULL as you don't have it yet. [it is determined by login]

When using this form of login the return result will be an object with two members:
* `login` - login result, like this:
````javascript
{
    serviceToken:the_service_token,
    recipientID:the_recipient_id
}
````

* `result` - ADORs collection.

##getRecipientsCount
**Prototype**: 
````javascript
getRecipientsCount(
    [inOptions],
    [inRunWhenSuccess],
    [inRunWhenFailed])`
````

**Parameters**:
- `inOptions`: [optional,null] Options object can contains a single `access` member which may be used instead of the default pre-configured access object.
- `inRunWhenSuccess`: [optional, null], callback to call on success. `inRunWhenSuccess(result,httpResponseHeaders)`
- `inRunWhenFailed`: [optional,null], callback to call on failure. `inRunWhenFailed(httpResponse)`

**Return value**:    
a Promise object containing a single `result` member with the recipients count, for example:

````javascript
{
    result:30
}
````

**Description**: 

Retrieve the number of recipients for the project. Good for later iteration with `getRecipientADORs` using index instead of recipient IDs (from 0 to this count-1). Can also be used with `getRecipientsIDFromIndex` to fetch recipient IDs.

##getRecipientsIDFromIndex
**Prototype**: 
````javascript
getRecipientsIDFromIndex(
    inIndex,
    [inOptions],
    [inRunWhenSuccess],
    [inRunWhenFailed])`
````

**Parameters**:
- inIndex: [number], a recipient index, per an arbitrary order of the recipient list, that you want to return the recipient ID for.
- `inOptions`: [optional,null] Options object can contains a single `access` member which may be used instead of the default pre-configured access object.
- `inRunWhenSuccess`: [optional, null], callback to call on success. `inRunWhenSuccess(result,httpResponseHeaders)`
- `inRunWhenFailed`: [optional,null], callback to call on failure. `inRunWhenFailed(httpResponse)`

**Return value**:    
a Promise object containing a single `result` member with the recipient ID, for example:

````javascript
{
    result:"Jack.Bruce"
}
````

**Description**: 

Retrieve the recipient ID for a given recipient index. The index is according to an arbitrary order of the recipient list and runs from 0 to the result of `getRecipientsCount`.

##getRecipientQueryStatus
**Prototype**: 
````javascript
getRecipientQueryStatus(
    inOptions,
    [inRunWhenSuccess],
    [inRunWhenFailed])`
````

**Parameters**:
- `inOptions`: Options object is mandatory this time with a single mandatory member - `jobID` which indicates the Job ID to check status for. Another optional member is `access` which may be used for instead of the default pre-configured access object.
- `inRunWhenSuccess`: [optional, null], callback to call on success. `inRunWhenSuccess(result,httpResponseHeaders)`
- `inRunWhenFailed`: [optional,null], callback to call on failure. `inRunWhenFailed(httpResponse)`

**Return value**:    
a Promise object containing a the status, and possibly values for the query:

````javascript
{
    jobID: /* the job id*/,
    status: /*either 0 (done success),1 (in progress) or 2 (done error)*/
    [recipientID]: /* if status is 0, will have the recipient ID matching the ADOR values */
    [values]: /* if status is 0, a key value object with ADOR values */
}
````
**Description**: 
`getRecipientQueryStatus` should be used after a call to `getRecipientADORs` where `async` was passed in the options object, starting an asynchronous job retrieving ADOR values. 

Initially the call to `getRecipientADORs` will return a result that is the same as the one for `getRecipientQueryStatus` including the job ID to start tracking, unless the status is already no longer *no progress*. Then make occasional calls to `getRecipientQueryStatus` to get the status of the job. When finally the status equals 0 (done success) there will be another field named `values` with the ADOR values as a key value object. final status of 1 means failure.

##getAssetFetchingURL
**Prototype**: 
````javascript
getAssetFetchingURL(
    inAssetName,
    [inOptions])`
````

**Parameters**:
- `inAssetName`: string. The name of an asset, as retrieved from a recipient ADORs get.
- `inOptions`: [optional,null] Options object can contains a single `access` member which may be used instead of the default pre-configured access object.

**Return value**:    
A URL for the asset named.

**Description**: 
After receiving an ADOR value that is an asset name from `getRecipientADORs` you will want to be able to fetch the asset. Use this method to get a URL that you can use as source for this asset, for using in your page, for example as an `src` attribute for an `img` element or for Ajax getting.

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