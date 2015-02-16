Angular Counter is a very small widget as counter. When you give your specific number to and counting speed it works.

It need **bootstrap** for styling.

The sample usage is 

`
//Javascript side
angular.module('app',[angular-count]).controller('baseCntrl',function($scope){
$scope.valueToCount=10;
});

//In html
<div ng-controller="baseCntrl">
<div count-up value-to-count="valueToCount" speed="10"/>
</div>
`