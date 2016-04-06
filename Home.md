Welcome to the AngularDatePicker wiki!


# Guid To Use
`var calander=angular('calander',['datepicker'])`<br/>
`calander.controller('MyController'['$scope',function($scope){`<br/>
 `$scope.cutomdate="2016/04/06"`<br/>
`}]);`

<b>HTML</b>

`<html>`<br/>
`<body>`<br/>
 `<input type="text" ng-model="cutomdate" date-picker date-format="YYYY/M/D" />`<br/>
`</body>`<br/>
`</html>`<br/>

<b>Date Formats</b>
<ul>
 <li>YYYY:['2001','2002',....,'2016']</li>
<li>YY:['01','02',....,'16']</li>
<li>d:['1,2,3,4',5,6,7]</li>
<li>do:['1st ,2nd ,3rd ,4th,5th,6th,7th]</li>
<li>dd:['su','mo','tu','we','th','fr','sa']</li>
<li>ddd:['sun','mon','tue','wed','thr','fri','sat']</li>
<li>dddd:['sunday','monday','tuesday','wednesday','thursday','friday','saturday']</li>
<li>D:[1,2,3,4,5,6,.....,31]</li>
<li>Do:[1st,2nd,3rd,4th,5th,6th,.....,31st]</li>
<li>DD:[01,02,03,04,....,31]</li>
<li>M:</li>
<li>Mo:</li>
<li>MM:</li>
<li>MMM:</li>
<li>MMMM:</li>
</ul>