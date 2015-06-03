The following provides a full reference for all markup that you can add to your web page when including XMPL.

# setup

Setup related attributes. For more information on setting up an XMPL page read [[Your First Personalized Page]].

###ng-app

`ng-app` attribute marks the angular application. It should be placed on the topmost element that includes angular application, e.g. the `HTML` or `BODY` tags. To use the default XMPL application it's value should be `xmp.app` 

###ng-controller
`ng-controller` attribute marks the controller that implements the element behavior, where the element is the one on which the attribute is placed. Two possible controllers are available with XMPL:
- `XMPPersonalizedPage`, which implements a personalized web page. Identifies the recipient based on the page URL or cookies, and Fetches ADORs at page load time.
- `XMPAnonymousPage`, which implements an anonymous web page. Visitor to the page is not an existing recipient. Normally will contain a registration form to allow adding more recipients.


#basics

###{{XXXX}}

Using double curly brackets as an attribute value, or in text content will be translated to the value of the expression that is between the brackets. For Example, `{{xmp.r['First Name']}}`, will be translated to the value of the `First Name` ADOR for the viewing recipient.

### xmp-src
The `xmp-src` attribute can be used in an `img` element to declare a variable image url. The attribute value may contain ADOR references to provide the image variability. For example:
````html
<img xmp-src="images/{{xmp.r['image_offer'}}">
````

The HTML declaration defines an image object, which source is an image in the site images folder which particular name is determined by the `image_offer` ADOR. For instance, if for the viewing recipient the value is `goat.jpg`, then the displayed image would be from `images/goat.jpg`.


### xmp-href
The `xmp-href` attribute can be used in an `a` (anchor) element to declare a variable target URL (`href`). The attribute value may contain ADOR references to provide the url variability. For example:
````html
<a xmp-href="{{xmp.r['offer_page'}}">click here</a>
<a xmp-href="offers/{{xmp.r['offer_page'}}">click here</a>
````

The example shows two methods of using `xmp-href`. The first - the ADOR contains the full URL to the target page, and the second - the ADOR contains part of the URL to the target page.

### xmp-class
### xmp-show
### xmp-repeat

#assets

###xmp-image-asset
###xmp-text-asset
###xmp-html-asset

#forms

###xmp-write-ador
###xmp-update
###xmp-register
###xmp-refer

#success/failure behavior modifiers

###xmp-success-triggered-email
###xmp-success-url
###xmp-failure-url
###xmp-success-track-action
###xmp-failure-track-action
###xmp-success-js
###xmp-success-ng
###xmp-failure-js
###xmp-failure-ng

#tracking

###xmp-tracking-page-name
###xmp-tracking-action


#social media share

###xmp-facebook-share
###xmp-twitter-share

#pdf on demand

###xmppdfondemand

#email

###xmp-email
###xmp-unsubscribe
###xmp-clicked-triggered-email

#forced async loading

###xmp-async
###xmp-load-async-ador


#page load behavior tweaks

###xmp-update-on-page-load
###xmp-cloak
###xmp-load-ador
###xmp-load-ador-timeout
###xmp-no-caching
###xmp-turn-off-default-error