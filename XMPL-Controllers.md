Webpages that contain XMPL tags always use the `ng-controller` attribute at the top most element. The value may be `XMPPersonalizedPage` for a page that is intended to start off as a personalized page, or `XMPAnonymousPage` for anonymous pages, normally user-registration forms, that are initially not personalized but may become personalized at a later stage.

With either of the values the page behavior becomes controlled by a controller (a plain AngularJS controller) of either of the types. For example, on page load The `XMPPersonalizedPage` controller scans the page's HTML tags for XMPie ADOR references and retrieves the recipient data for these ADORs. The recipient identity is determined through the browser URL, which should have the recipient ID as a parameter. It defines activities such as updating recipient data, event tracking and adding referred recipients, that the HTML tags and attributes (in AngularJS - directives) referred to. For example, the `update` form submit behavior calls the controller method for performing the actual recipient update. The controllers also hold the recipient data as well as the referred recipient data. When you are using `xmp.r` or `xmp.referredRecipient` in ADOR references, you are actually using that data structure. Sharing the data at the controller, instead of at each individual directive, allows for a single retrieval to be performed. 

In this entry we will look into the details of the controllers, to allow you to build some advanced behaviors. Topics included:

1. The `xmp` data structure
2. Sharing `xmp` data with a parent controller
3. Using controllers with `ngView`


# The `xmp` Data Structure

In all expressions that involve getting or setting data for the recipient, or referred recipient, the reference to an ADOR starts with `xmp`. For example, `xmp.r["First Name"]` will be a reference to the `First Name` ADOR of the recipient.

the `xmp` prefix is an actual member of the XMPL controller. `xmp.r` is simply a reference to the `r` member of `xmp` which contains ADOR values. If you read the [[Refer a Friend]] entry, you also saw the `referredRecipient` member of `xmp`, which stored the ADOR values for the referred recipient. 

Here is the full list of `xmp` members: 

1. `r` - recipient object. The member names are ADOR names, and they contain values (either for update or values that were read or will be inserted for a new recipient).
2. `referredRecipient` - referred recipient object. similar to `r`, but for a referred recipient. Normally used either in refer forms, or in elements that are shown post submit to acknowledge the reference.
3. `recipientID` - recipient ID. In `XMPPersonalizedPage` it is initialized with the recipient ID realized from the URL, after the initial ADORs get succeeded. In `XMPAnonymousPage` it is initialized after a successful add of a recipient.
4. `referredRecipientID` - referred recipient ID. in a page that uses the refer form, it will be populated with a referred recipient ID after submit is carried out. If the page is redirected from a page with a refer form, it will be a member through a value that got passed with a cookie.
5. `ready` - a boolean flag that is set to false initially and is set to true after the recipient data and referred recipient data are retrieved, where relevant (in anonymous page there's no recipient data retrieve, and if no referred recipient data is used, no referred recipient data is retrieved). Use it to determine if data is available or not. (note that data that is provided as an async job, like uImage ADOR values, may still not be available at this point).
6. `recipientReady` and `recipientFailed` - general status flags for determining whether the query to get the recipient data was finished, and whether it failed.
7. `referredRecipientReady` and `referredRecipientFailed` - general status flags for determining whether the query to get the referred recipient data was finished, and whether it failed.
8. `status.adorFailure` - general status that if true states there there was a failure to retrieve an ADOR - either from the initial retrieve or from async jobs (normally, uImage ADORs)
9. `status.r` - an Object with keys for each ADOR retrieved. The value for each key is the current loading status of the ADOR. It can be `loading`, `loaded` or `failed`. This is useful for creating GUI that changes based on the loading status for ADORs that take time to load, like uImage ADORs.
10. `status.referredRecipient` - same as `status.r` but for the referred recipient ADORs.

For those of you who wish to use the `xmp` object in AngularJS programming, note that the `xmp` object is a member of the scope of the base XMPie controller. There is a useful method and event to use to run code after the recipient ID and referred recipient ID and their respective data retrieves are setup. The scope of the controller defines `xmpReady` which is a function that accepts a single callback, running it when the data is ready. 
You can also subscribe to the controller scope `xmpReady` event. Note that the event is actually broadcast on the root scope of the page, so you can listen to a higher level.


# Sharing the `xmp` Data Structure

If you program your own angularJS controller for the page, and want to share the `xmp` data structure of a child or neighboring XMPL controller, create a joint high level controller and create an `xmp` object (empty) on it. When the XMPL controller is initialized it will use this object instead of creating its own `xmp`. The data will then be available for sharing.

As an example see [indexParentController.html](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/indexParentController.html).

Note that this page defines its own controller in [sampleParent.js](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/js/sampleParent.js#L7), and in it the xmp structure:

````javascript
var spaControllers = angular.module('sampleParentController', [])
 .controller('ParentController', ['$scope',function ($scope) {

  $scope.xmp = {};
}]);
````

**Important!** Any ADOR that you want to use in the external parent that is not also used in the XMPL controller, you must declare for retrieving. The controller mechanism of XMPL knows to scan its internals for finding ADOR references, but it does not look outside of its scope.

Use the `xmp-load-ador` attribute, with a value that is a list of comma separated ADOR names, on the XMPL controller, listing all ADORs that are used exclusively on the external controller. Like this:

````html
<div ng-controller="ParentController">
    <div class="section">
        <div class="section-title">Text ADOR in parent</div>
            <div class="section-content">
	        <div>{{xmp.r['First Name']}}</div>
	        <div>hello {{xmp.r['First Name']}} {{xmp.r['Last Name']}}</div>
    	    </div>
        </div>
        <div ng-controller="XMPPersonalizedPage" xmp-cloak
	     xmp-load-ador="xmp.r['First Name'],xmp.r['Last Name']">
            <div class="section">
                <div class="section-title">Image ADOR in personalized controller</div>
                <div class="section-content">
                    <img xmp-image-asset="xmp.r['MainImage']"/>
                </div>
           </div>
       </div>
</div>
````

In this example the `XMPPersonalizedPage` uses only the `MainImage` ADOR. The external controller (`ParentController`) uses `First Name` and `Last Name`. To get `XMPPersonalizedPage` to retrieve not just the `MainImage` ador the `xmp-load-ador` attribute is used. Its value is set to `xmp.r['First Name'],xmp.r['Last Name']` listing the two extra ADORs to load.

# Using Controllers with `ngView`

The XMPL controllers `XMPPersonalizedPage` and `XMPAnonymousPage` can be used ONLY with `ng-controller` declaration. They cannot be used in conjunction with AngularJS ngView controllers. This is because both require the ability to access the HTML element, in order to scan ADOR references, and an ngView does not have an element (it may be more than one...in any case there is not element reference available).

In this case use `XMPPersonalizedView` and `XMPAnonymousView` as controller names with matching functionality. These controllers are almost identical to the respective `ng-controller` controllers, only that they are especially adapted for `ng-view` usage where they scan the `ngView` area.

You can see a usage example in the sample site with  [spa.html](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/spa.html) and [spa.js](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/js/spa.js).

In [spa.js](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/js/spa.js) we see the controller references in the routing table:

````javascript
 $routeProvider
    .when('/:recipientID/edit', {
      controller:'XMPPersonalizedView',
      templateUrl:'editSPA.html'
    })
    .when('/register/', {
      controller:'XMPAnonymousView',
      templateUrl:'registerSPA.html'
    })
    .when('/:recipientID', {
      controller:'XMPPersonalizedView',
      templateUrl:'viewSPA.html'
    })
    .otherwise({
      redirectTo:'/register/'
    });
````

The default and edit pages use the `XMPPersonalizedView` and the registration page uses `XMPAnonymousView` - much like their respective sample pages that use plan `ng-controllers`.