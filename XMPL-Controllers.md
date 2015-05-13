Web pages that contain XMPL tags always use the `ng-controller` attribute at the top most element. The value may be `XMPPersonalizedPage` for a page that is intended to start off as a personalized page, or `XMPAnonymusPage` for anonymous (!) pages, normally user registration forms, that are initially non-personalized but may become personalized afterwards.

With either of the values the page behavior becomes controlled by a controller (a plain AngularJS controller) of either of the types. For example, on page load The `XMPPersonalizedPage` controller scans the page HTML tags for XMPie ADOR references and retrieves the recipient data for these ADORs. The recipient identity is determined through the browser URL, which should have the recipient ID as a parameter. It defines activities such as Updating recipient data, events tracking and adding referred recipients, that the HTML tags and attributes (in AngularJS - directives) referred to. For example, the `update` form submit behavior calls the controller method for performing the actual recipient update. The controllers also hold the recipient data as well as the referred recipient data. When you are using `xmp.r` or `xmp.referredRecipient` in ADOR references you are actually using that data structure. Sharing the data at the controller, instead of at each individual directive, allow for a single retrieve to be performed. 

In this entry we will look into the details of the controllers, to allow building some advanced behaviors. Topics:

1. The `xmp` data structure
2. sharing `xmp` data with a parent controller
3. using controllers with `ngView`
4. `xmpReady` method
