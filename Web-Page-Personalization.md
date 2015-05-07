Assuming that you have a Project setup with a Plan, that Plan would define a list of ADORs. These ADORs are the variables that can be used in a web page in order to personalize it.    
In this section we will review all ADOR types that can be placed in a web page, and how to place them.

As an example we will use the [**"index.html"**](https://github.com/XMPieLab/XMPL-SDK/blob/master/Sample%20Site/index.html) web page of the SDK **"Sample Site"** . If you want to install it, follow the steps of [[Getting Started]] with the **"Sample Campaign"** materials as the project materials and the SDK **"Sample Site"** folder as the site folder.

# Setup

To setup a web page for personalization there are initial items to take care of. we'll quickly review them here, for more info go to [[Your First Personalized Page]].

A setup web page looks like this:

````html
<!doctype html>
<html lang="en" ng-app="xmp.app">
<head>
	<meta charset="utf-8">
	<title>Sample Recipient Page</title>
	<link href="./deps/xmp/css/xmp.css" rel="stylesheet" media="screen">
	<link href="./css/main.css" rel="stylesheet" media="screen">
</head>
<body>
	<div ng-controller="XMPPersonalizedPage" xmp-cloak>
        .....
        </div>
  	<script src="./deps/jquery/jquery-1.10.2.min.js"></script>
  	<script src="./deps/xmp/js/xmp.min.js"></script>
	<script src="./xmpcfg.js"></script>
</body>
</html>
````

The following lists the steps for setting up personalization:

1. in the `html` tag there's `ng-app` attribute. It should be setup with the value of `xmp.app`
2. in `head` there's a link to the `xmp.css` file. It is required for styling some elements of the XMPL library
3. in `body` at the bottom there are script references
    - jQuery - required for XMPL 
    - xmp.min.js - XMPL library code
    - xmpcfg.js - defines connection info for XMPL

In addition all content that uses ADORs will be surrounded by a single element (in this example - div, but in can also be the body, or some other element), that will have the attribute of `ng-controller`. In this case we are using `XMPPersonalizedPage` as the value of the controller, to note that this page loads recipient ADORs as it loads, according to the recipient ID marked at the page URL (`rid=XXXXX`)


# Adding ADORs