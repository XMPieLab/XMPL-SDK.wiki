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
Add <html lang="en" ng-app="xmp.app">
Add <link href="./deps/xmp/css/xmp.css" rel="stylesheet" media="screen">
Add <script>…</script>
Add <div ng-controller="XMPPersonalizedPage" xmp-cloak> where you need personalization
Text ADOR: Add {{xmp.r.MyAdor}} 
Image ADOR with Asset: Add <img xmp-image-asset=”xmp.r.MyAdor”/>  
Image ADOR w/o Asset  <img ng-src=”xmp.r.MyAdor”/>
Style:
Visibility:
Update:
Refer: