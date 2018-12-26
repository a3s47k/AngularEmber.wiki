# Welcome Ashen One

[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)

[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)](https://travis-ci.org/joemccann/dillinger)

Welcome to the AngularEmber wiki!
Here is my very first document line to explain my self to remind me what I have done what I forget!
Hope i won't forget you in future

# AngularJS
  - The very first version of AngularJS. Yes I start to learn AngularJS before learning a new version of it 
##  How to pass data from one to another controller($rootScope or service ?)
This is the example code for pass data between 2 controllers by $rootScope

The 1st controller
```sh
    function _controllerName($rootScope, $scope){
        $scope.onClickFunctionName = function(parameter){
            $rootScope.$broadcast('nameOfBroadCast',{
                any:{
                    parameter
                }
            });
        }
    }
```
The 2nd Controller
```sh
function _2ndController($scope, $http) {
	$scope.$on('nameOfBroadCast',function(event, args){
		var anyThing = args.any;
		console.log(anyThing);
	});
	}
```


Shared Service? Nah, maybe next time :)

