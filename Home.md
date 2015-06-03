Welcome to XMPL SDK.   

If you are already familiar with XMPL you may want to quickly consult our **[Cheat Sheet](https://github.com/XMPieLab/XMPL-SDK/wiki/Cheat-Sheet)**.  Otherwise, read on.

XMPL is a Javascript library that adds personalization to your HTML page. Use the library's custom tags and attributes to add features such as variable text and images. Show or hide various areas of the page based on the offer that you wish to make for the target recipient. You can also change the font, color or any other style aspects with style variables.

Additional features that the library supports include:

* Update recipient data through update forms
* Add new recipients to your database via registration and referral forms
* Update the data based on recipient behavior
* Use XMPie's tracking infrastructure through tracking tags
* Post on Facebook or share via Twitter

The library uses AngularJS as an infrastructure for providing the custom tags and attributes. In addition, it defines a services layer that is implemented as an AngularJS Service. This can be used independently in your AngularJS webpage, as well as from your non-AngularJS plain javascript code, providing you various XMPie services as variable data handling and tracking.

The library communicates with the XMPie campaign via an XMPL server. The server defines a collection of REST services for the library that you can use independently, if you wish to perform custom or client side activity without involving the XMPie client library. This SDK also includes information about these REST services.

Use the following links to get started:
* [[Getting Started]]. How to set up a website for using XMPL
* [[Your First Personalized Page]]. How to create a simple personalized webpage

To learn how to use the various library features, use these links:    
* [[Web Page Personalization]]. How to personalize a webpage with ADORs
* [[Updating Recipient Data]]. Various options for causing updates to recipient data
* [[Adding New Recipients through Registration]]. Creating registration forms
* [[Refer a Friend]]. Create pages that allow recipients to refer other persons to your site
* [[Social Media Tags]]. Add social media sharing to your webpage
* [[Web Analytics]]. How to gather information about user interaction with the site
* [[XMPL Controllers]]. A deeper look into the objects controlling the XMPL page behavior, and how to utilize them for implementing more advanced behaviors
* [[JavaScript Access]]. How to access the XMPL services and controller data from your JavaScript code
* [[PDF on demand]]. Add automatically generated personalized PDFs to your web page
* [[Triggered Emails]]. Setup automatic email sending triggered by click events, form submits or page load events.

Technical overviews of the library:
* [[XMPL Library Infrastructure]]. A discussion of the contents of the library
* [[How Does it Work]]. Explanation of how an XMPL webpage works

Reference:
* [[Markup reference]] - Reference for all attributes, elements and expressions that can be used in XMPL