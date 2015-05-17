Welcome to XMPL SDK.   

XMPL is a Javascript library that adds personalization to your HTML page. Use the library custom tags and attributes to add such features as variable text and image. Show or hide various areas of the page based on the offer that you wish to make for the target recipient. You can also change the font, color or any other style aspects with style variables. 

Other features that the library supports include:

* Update recipient data through update forms
* Add new recipients to your database via Registration and Referral forms
* Make updates to the data based on the recipients behavior
* Use XMPie tracking infrastructure through tracking tags
* Posting on Facebook or sharing via Twitter

The library uses AngularJS as an infrastructure for providing the custom tags and attributes. In addition it defines a services layer that is implemented as an AngularJS Service. This can be used independently in your AngularJS webpage, as well as from your non-AngularJS plain javascript code, providing you various XMPie services as variable data handling and tracking.

The library communicates with the XMPie campaign via an XMPL server. The server defines a collection of REST services for the library that you can use independently, if you wish to perform custom or client side activity without involving the XMPie client library. This SDK include also information about these REST services.

Use the following links to get started:
* [[Getting Started]]. How to setup a website for using XMPL
* [[Your First Personalized Page]]. How to create a simple personalized web page

To learn how to use the various library features use these links:    
* [[Web Page Personalization]]. How to personalize a web page with ADORs
* [[Updating Recipient Data]]. Various options of causing updates to recipient data
* [[Adding New Recipients Through Registration]]. creating registration forms
* [[Refer a Friend]]. create pages that allow recipients to refer other persons to your site
* [[Social Media Tags]]. Add social media sharing to your webpage
* [[Web Analytics]]. How to gather information about the users interaction with the site
* [[XMPL Controllers]]. Deeper look into the objects controlling the XMPL pages behavior, and how to utilize them for implementing more advanced behaviors
* [[JavaScript Access]]. How to access the XMPL services and controller data from your JavaScript code


Technical overviews of the library:
* [[XMPL Library Infrasracture]]. A discussion of the contents of the library
* [[How does it work?]]. Explaining how an XMPL web page works!