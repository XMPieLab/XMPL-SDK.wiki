
Sometimes a personalized page is needed, but the RecipientID does not pass as a parameter in the URL, but is rather received from an external source.  The following controller adds this functionality to the Anonymous controller.

The added controller (LazyRecipient.js):
```javascript
//this controller allows to control the recipient that will be used in an XMPieAnonymousPage controller from the code
var app = angular.module('xmp.app');
app.controller('LazyRecipientController', ['$scope','xmpResource',function($scope,xmpResource) {
   //call this method to set the recipient
   $scope.setRecipientID = function(inRecipientID)
    {
        // get ADORs, per the collected controller adors
        var defaultADORs = Object.keys($scope.defaultAdorsForGet);

        //if no ADOR to load
        if(defaultADORs.length == 0)
            return;

        //update the load status for the recipients
        setupLoadStatus($scope.xmp,'r',defaultADORs,eADORsLoading);
        xmpResource.getRecipientADORs(inRecipientID,
                                      {
                                        adors:defaultADORs,
                                        resolved:Object.keys($scope.defaultAdorsForResolve)
                                      }).$promise.then(

            function(result)
            {
                $scope.xmp.recipientID = inRecipientID;

                var resultAnalysis = analyzeGetADORSResponse(result,'r');
                $scope.xmp.r = result;
                setupLoadStatus($scope.xmp,'r',resultAnalysis.readyADORs,eADORsLoaded);
                $scope.trackAsyncJobs(resultAnalysis.asyncJobs);

                // save in cookies
                $cookies.xmpRecipientID = $scope.xmp.recipientID;
            },
            function(reason)
            {
                setupLoadStatus($scope.xmp,'r',defaultADORs,eADORsFailed);
            }
        );
    };

}]); //controller

```

Usage example:
```html
<!DOCTYPE html>
<html>
<head lang="en">
    <!-- XMPie XMPL library -->
    <link href="https://ajax.xmcircle.com/ajax/libs/xmpl/1.0.0/xmp/css/xmp.css" rel="stylesheet" media="screen">
    <script src="http://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
    <script src="https://ajax.xmcircle.com/ajax/libs/xmpl/1.0.0/xmp/js/xmp.min.js"></script>
    <script src="./xmpcfg.js"></script>


    <script src="LazyRecipient.js"></script>
</head>
<body ng-app="xmp.app"
      ng-controller="XMPAnonymousPage"
      xmp-cloak>

<div ng-controller="LazyRecipientController">
    <div ng-show="xmp.recipientID">
        Hello {{xmp.r.Fname}} {{xmp.r.Lname}}!!!
    </div>
    <div ng-show="!xmp.recipientID">
        <form>
            <input type="text" placeholder="Type the RecipientID" ng-model="rid"/>
            <input type="button" value="Go" ng-click="setRecipientID(rid)"/>
        </form>
    </div>
</div>

</body>
</html>
```
