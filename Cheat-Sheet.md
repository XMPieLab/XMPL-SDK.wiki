This page is intended for developers who are familiar with the XMPL language. This page acts as a quick reminder for the website creation workflow, and as a source for code snippets which can be easily copied and pasted.
# Download the Library 
1. Download the XMPL library compressed folder, xmp.zip, from [here](https://github.com/XMPieLab/XMPL-SDK/raw/master/xmp.zip).
2. Create a`deps\xmp` folder under the site root folder. Extract to it the xmp.zip folder.

# Download the Config File
1. In Circle, open the project that you wish to connect to.
1. Download the XMPL configuration file for the project: **Build > Library > Website > Configuration file**. The downloaded file name should be `xmpcfg.js`.
1. Copy it to the root folder of your website.

# Header
Add the following references to the jQuery javascript file, the XMPL library javascript and CSS files, and the configuration file:
````html
<head>
    <link href="./deps/xmp/css/xmp.css" rel="stylesheet" media="screen">
    <script src="http://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
    <script src="./deps/xmp/js/xmp.min.js"></script>
    <script src="./xmpcfg.js"></script>
</head>
````
# Body or div
Add the following attributes to the body or div tag of the section that needs to be personalized:
````html
<body ng-app="xmp.app" 
      ng-controller="XMPPersonalizedPage" 
      xmp-cloak 
      xmp-tracking-page-name="Landing">
....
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
<img ng-src="images/{{xmp.r.MyAdor}}"/>
````


#### Style 
When the ADOR value is the class name:
````html
<span xmp-class="xmp.r.MyStyle"> Your Text Here </span>
````
In this case also make sure to add all possible ADOR values as class definitions in your site's CSS.

Use of expression to determine the class name:
````html
<span 
xmp-class="{'gold':xmp.r.Member=='Gold', 'plain':xmp.r.Member!='Gold'}"> 
Your Text Here </span>
````
In this case also make sure to add the class options to your site css.

#### Visibility 
Show a tag only if the expression is true:
````html
<div xmp-show="xmp.r.Membership=='Gold'">
:
</div>
````

#### Table ADOR
````html
<ul>
    <li xmp-repeat="item in xmp.r['Fuel Consumption']">
        {{item.Date}}:  {{item.Liter}} Liters                       
    </li>
</ul>
````

# Update
````html
	<form xmp-update>
		First Name: <input type="text" xmp-write-ador="xmp.r.Fname">
		<input class="btn-primary" type="submit" 
                       value="save" xmp-success-url="thanks.html" xmp-tracking-action="form submitted">
	</form> 
````
# Self Registration
The self registration requires an XMPAnonymous controller:
````html
<body ng-app="xmp.app"
      ng-controller="XMPAnonymousPage"
      xmp-cloak
      xmp-tracking-page-name="Registration">
````

And the form is as follows:
````html
	<form xmp-register>
		First Name: <input type="text" xmp-write-ador="xmp.r.Fname">
		<input class="btn-primary" type="submit" 
                       value="save" xmp-success-url="thanks.html">
	</form> 
````
# Refer a Friend
````html
	<form xmp-refer>
		First Name: <input type="text" 
                                   xmp-write-ador="xmp.referredRecipient.Fname">
		<input class="btn-primary" type="submit" 
                       value="save" xmp-success-url="thanks.html">
	</form> 
````


# Method
To add a method, you can use angular controllers.

Add the script.
````javascript

            //adding a controller to xmp.app
            var app = angular.module('xmp.app');
            app.controller('FuelCalc', function($scope) {

                //define a method
                $scope.fuelSum = function() {
                    var sum = 0;
                    angular.forEach($scope.xmp.r['Fuel Consumption'], 
                                    function(value,key) {
                                            sum = sum + Number(value.Liter);
                                    }); //for each
                    return sum;
                };

            }); //controller

````

Use the method in the body of the HTML.
````html
<div ng-controller="FuelCalc">
       Your total consumption is {{fuelSum()}} Liters
</div>
````

# Directive / Google Charts
Below I show how to add Google Chart directive.  However it serves to show how to add a directive in general.

Use a _mychart_ directive attribute in the HTML code, that receives the table ADOR and 3 labels as parameters.
````html
<div mychart  table="xmp.r['Fuel Consumption']" xlabel="Date" ylabel="Liter"></div>
````

The the javascript that defines the directive, in this case running google charts.
```javascript
angular.module('xmp.app').directive('mychart', function() {
    function link(scope, element, attrs) {
        var chart = function (rawElement) {
            //extract the parameters from the tags
            var param = attrs['table'];
            var data =  eval("scope." + param);


            var table = [
                [attrs['xlabel'], attrs['ylabel']]
            ];
            angular.forEach(data, function (value, key) {
                var row = [ value.Date, Number(value.Liter)];
                table.push(row);
            });
            var data = google.visualization.arrayToDataTable(table);

            var options = {
                width: 400,
                height: 200,
                bars: 'horizontal' // Required for Material Bar Charts.
            };

            var chart = new google.visualization.BarChart(rawElement);
            chart.draw(data, options);
        }; //draw basics

        //this callback is called when the ADORs are populated
        scope.xmpReady(function () {
            var rawElement = element[0];
            chart(rawElement);
        });
    };

    return {
        link: link,
        restrict: 'A'
    };
}); //directive

```

Add reference to the Google Charts scripts in the header
```html
        <script type="text/javascript" src="https://www.google.com/jsapi"></script>
```