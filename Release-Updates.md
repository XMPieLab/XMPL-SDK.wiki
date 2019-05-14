### December 25, 2018

Added: [User Authentication (SecURL)](https://github.com/XMPieLab/XMPL-SDK/wiki/User-Authentication-%28SecURL%29).


### Version 1.9.1 (April 30, 2017)

Added: New callback functions for custom JavaScript code
**[JavaScript Access](https://github.com/XMPieLab/XMPL-SDK/wiki/JavaScript-Access)**


The following enhancement is relevant for developers who wish to access XMPL objects from their JavaScript code.

Versions 1.9.1 and above include two new callback functions for custom JavaScript code:
   * **angularComponenetsOnReady** - for users who develop customized script and define a new directive, controller or a new 
     Angular applicaton on top of the xmp.app application.
     This function will be be fired once Angular xmp.app modules are ready.
   * **xmplOnReady** - for users who develop customized script. 
     This function will be fired once xmp.app directives and controllers are ready in the browser.

Webpages written using custom JavaScript code in versions 1.8 and below should not be changed. The event $(document).ready can remain as is.

For more information and examples of these functions, see **[JavaScript Access](https://github.com/XMPieLab/XMPL-SDK/wiki/JavaScript-Access)** 
