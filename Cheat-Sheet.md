This is page is intended for developers who are already familiar with the XMPL language.  This page acts as a quick reminder for the website creation workflow and as a source for copy and pasting of code snippets.
# Download library 
1. [Download library here](https://github.com/XMPieLab/XMPL-SDK/zipball/master)
1. Copy the **deps** folder (located in the Sample Site folder) to your website root folder.

# Download config file
1. Download the configuration file: **Build > Library > Website > Configuration file**
1. Copy it to the root folder of your website.

# Header
To the head tag add:
````html
<head>
    <link href="./deps/xmp/css/xmp.css" rel="stylesheet" media="screen">
    <link href="./main.css" rel="stylesheet" media="screen">
    <script src="./deps/jquery/jquery-1.10.2.min.js"></script>
    <script src="./deps/xmp/js/xmp.min.js"></script>
    <script src="./xmpcfg.js"></script>
</head>
````
# Body or div
Add the following attributes to the body or div tag of the section that needs to be personalized:
````html
<body ng-app="xmp.app" ng-controller="XMPPersonalizedPage" 
xmp-cloak xmp-tracking-page-name="Landing">
:
</body>
````
# ADORs
#### Text 
````html
{{xmp.r.MyAdor}} 
````

#### Image 
Using assets:
````html
<img xmp-image-asset="xmp.r.MyAdor"/>  
````

Using website images:
````html
<img ng-src="xmp.r.MyAdor"/>
````


#### Style 
When the ADOR value is the class name:
````html
<span xmp-class="xmp.r.MyStyle"> Your Text Here </span>
````

Use of expression to determine the class name:
````html
<span xmp-class="xmp.r.Gender=='F'?'FemaleTxt':'MaleTxt'"> Your Text Here </span>
````

#### Visibility 
Show a tag only if the expression is true:
````html
<div xmp-show="xmp.r.Membership=='Gold'">
:
</div>
````

#### Table ADOR
````html
````

# Update
````html
	<form xmp-update >
		First Name: <input type="text" xmp-write-ador="xmp.r.Fname">
		<input class="btn-primary" type="submit" value="save" xmp-success-url="thanks.html">
	</form> 
````
# Self Registration
````html
````
# Refer a Friend
````html
````