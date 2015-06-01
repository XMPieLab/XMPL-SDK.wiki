# Download library 
[Download library here](https://github.com/XMPieLab/XMPL-SDK/zipball/master)
Copy the **deps** folder to your library.
# Download config file
From Circle following: Build > Library > Website > Download Configuration file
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
# Body
Add a div (or body) tag.
````html
<div ng-app="xmp.app" ng-controller="XMPPersonalizedPage" xmp-cloak>
````
# ADORs
## Text ADOR
````html
{{xmp.r.MyAdor}} 
````

## Image ADOR
Using assets:
````html
<img xmp-image-asset=”xmp.r.MyAdor”/>  
````

Using website images:
````html
<img ng-src=”xmp.r.MyAdor”/>
````


## Style:
````html
````

## Visibility:
````html
````

## Update:
````html
````

## Refer:
````html
````
