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

All personalized information should be placed in tags inside the main tag containing the `ng-controller` definition.

## Variable Text

To place the text of an ADOR simply refer to it from inside curly brackets:

````html
<div>{{xmp.r['First Name']}}</div>
<div>hello {{xmp.r['First Name']}} {{xmp.r['Last Name']}}</div>
````

In the first div the text is completely set by the value of `First Name` ADOR. Note that the ADOR name is written as a key inside an `xmp.r` object. The `xmp.r` object contains all values retrieved for the recipient. With `xmp.r[XXXXX]` we're simply taking the `XXXXX` ador value for the recipient.

Note that you can do this for ALL adors, not just text ADORs. In addition, you can do it not only as part of an ADOR text, but also as the value of an attribute. 

## Variable Images

Variable images can either come from the uProduce server, as assets, or reside on the web site. Consider the following HTML snippet:

````html
<!-- fetching an asset from the server -->
<img xmp-image-asset="xmp.r['MainImage']"/>
<!-- fetching an asset from the site images folder, using the ADOR to determine the value -->
<img xmp-src="images/{{xmp.r['Image2']}}"/>
````

In the first `img` tag the attribute `xmp-image-asset` is used. Its value is an ADOR reference (note the lack of curly brackets). When evaluated the asset with the value of the ADOR `MainImage` for the recipient will be placed as the source of the image.

The second example shows variable image using local site images. The `src` attribute is of the image is set to the an image in the `images` folder, which name is stored in the value of `Image2` ADOR. You can use either `src`, `xmp-src` or `ng-src` to get pretty much the same effect (the last two wait to set `src` only when the attribute value is non empty). This is a good example of using the literal value as input for an attribute of an element, as was explained for text ADORs. It is quite meaningless that this ADOR is image...it could well be a text ADOR as well.

## Variable Text Files

You can define text files in uProduce as assets, to provide variable text, as an alternative to using text ADORs. Then define text file ADORs to refer to them. To use text file ADORs in a web page use the `xmp-text-asset` attribute, as in the following example:

````html
<div xmp-text-asset="xmp.r['Introduction']"></div>
````

In this example the value of `Introduction` ADOR is a reference to a text file asset. When used with `xmp-text-asset` the file is fetched and its content (either text or HTML) used as the contents of the tag using the attribute.

## Variable Style