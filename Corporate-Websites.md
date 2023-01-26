>You're currently viewing **XMPL V3**

>Attention: [XMPL V5 beta](https://github.com/XMPieLab/XMPL-NG/wiki) is now available!

# Anonymous Controller
An anonymous controller is used for web pages that are generic -- that are not aware of the recipient visiting them.    Note that during the visit of an anonymous controller the recipient might be revealed (by registration of the recipient, or by passing the recipient as a parameter from an external source).  Once the recipient is identified the page becomes a personalized page. This is commonly used in corporate websites.

# Corporate Website
The following methods and attributes add the corporate website functionality to the anonymous controller.

1. `xmp-remember-recipient` – if set, after xmp-register the recipient is stored in a cookie, and following visits to the page will remember the recipient and show personalized info.

    For example:
    ````html
    <body ng-app="xmp.app"
      xmp-cloak
      xmp-remember-recipient
      ng-controller="XMPAnonymousPage" >
    ````

2. `forgetRecipient()` - if called, clears the cookie, making the page anonymous.

    For example:
    ````html
    <div ng-show="xmp.recipientID">
        Hello {{xmp.r.Fname}}   <br>
        <a href="" ng-click="forgetRecipient()">I'm not {{xmp.r.Fname}}</a>
    </div>
    ````

3. `setRecipient(_recipientId_)` - makes the page personalized to the specified recipient.

4. `rememberRecipient()` - manually force the controller to register the current recipient in the cookie (instead of using xmp-remember-recipient).


# Conditional Rendering
Sometimes you need to toggle the behavior based on whether the user is still anonymous or has identified.  In the former case there is no RecipientID, while in the latter there is.  This section will explain how to do just that.

You can define that a generic image will be showed for anonymous user and a uImage will be shown for identified users.  You can also define to show the generic while the uImage has not loaded yet (it loads asynchronously).

````html
<img ng-show="!xmp.recipientID || xmp.status.r.MyAdor!== 'loaded'" class="splash" src="<?php echo $post->_banner ?>" alt="XMPie"/>
<div ng-show="xmp.recipientID && xmp.status.r.MyAdor=== 'loaded'" style="width:100%;height:700px;overflow:hidden;">
	<img  class="splash" xmp-image-asset="xmp.r.MyAdor" alt="XMPie" style=""/>
</div>
````
You can use similar expressions to control the style.  In the example below the fonts are shift to white to suit the color of the underlying uImage.
````html
ng-style="!!xmp.recipientID && xmp.status.r.MyAdor=== 'loaded' && {'color':'white'}"
````

# WordPress
Your website is on WordPress?  You might consider the open source project that enables XMPL in wordpress. See: [XMPL-Wordpress](https://github.com/XMPieLab/XMPL-Wordpress/wiki)