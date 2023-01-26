>You're currently viewing **XMPL V3**

>Attention: [XMPL V5 beta](https://github.com/XMPieLab/XMPL-NG/wiki) is now available!

In order to ensure that the recipient is remembered when he/she opens a different page or reopens the site, the browser saves the current recipient ID in cookies. 
If you want to insert or work with multiple recipients in the same browser, you can clear browser cookies using one the following ways:


Option 1


Add ````xmp-clear-all-cookies-onload```` to the body tag. On page load, the browser cookies are cleared.
````html
<body ng-controller="XMPAnonymousPage" xmp-clear-all-cookies-onload >
````


Option 2


Add ````xmp-clear```` to the button. On button click, the browser cookies are cleared.
````html
<button xmp-clear>Clear</button>
````
