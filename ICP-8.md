                                   !!!!Advanced Software Engineering ICP 8!!!!

Name: Vineeth Reddy Kottam

Class Id: 15

LabId: 7-1

Mail-id: vkpcw@mail.umkc.edu

Professor: Yug Yung Lee

**Objective:**

_Creating an application using client-server model from MEAN stack framework._

**Features:**

_Used Api medic API to get the disease on entering the symptoms entered by the user._ , Node.js

**Code Snippets:**

HTML Part:

The below code is about the textbox to enter symptoms and a button to show the desired results on click of button.

`<input type="text" id="txt_placeName" placeholder="Enter ISSUE ID" style="margin-left: 100px"/>
    <button id="btn_getReview" ng-click="getVenues()">Get Description of that issue</button>`

JS Part:

Here we connected to Api Medic by passing the below json url. we can find the disease by entering the respective id to the symptom.

`var handler = $http.get("https://sandbox-healthservice.priaid.ch/issues/"+placeEntered+"/info?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6ImJoYXZlc2hyZWRkeTk5OUBnbWFpbC5jb20iLCJyb2xlIjoiVXNlciIsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL3NpZCI6IjI5MTAiLCJodHRwOi8vc2NoZW1hcy5taWNyb3NvZnQuY29tL3dzLzIwMDgvMDYvaWRlbnRpdHkvY2xhaW1zL3ZlcnNpb24iOiIyMDAiLCJodHRwOi8vZXhhbXBsZS5vcmcvY2xhaW1zL2xpbWl0IjoiOTk5OTk5OTk5IiwiaHR0cDovL2V4YW1wbGUub3JnL2NsYWltcy9tZW1iZXJzaGlwIjoiUHJlbWl1bSIsImh0dHA6Ly9leGFtcGxlLm9yZy9jbGFpbXMvbGFuZ3VhZ2UiOiJlbi1nYiIsImh0dHA6Ly9zY2hlbWFzLm1pY3Jvc29mdC5jb20vd3MvMjAwOC8wNi9pZGVudGl0eS9jbGFpbXMvZXhwaXJhdGlvbiI6IjIwOTktMTItMzEiLCJodHRwOi8vZXhhbXBsZS5vcmcvY2xhaW1zL21lbWJlcnNoaXBzdGFydCI6IjIwMTgtMDItMjYiLCJpc3MiOiJodHRwczovL3NhbmRib3gtYXV0aHNlcnZpY2UucHJpYWlkLmNoIiwiYXVkIjoiaHR0cHM6Ly9oZWFsdGhzZXJ2aWNlLnByaWFpZC5jaCIsImV4cCI6MTUyMDYyNjc4MywibmJmIjoxNTIwNjE5NTgzfQ.FxtPiLdOEtlSgKrd1LLLArJ9SrcKAxinlQ3PWOfyUCM&language=en-gb&format=json");
                handler.success(function (data) {
                            $scope.venueList[0] = {
                                "name": data.Description
                            };
                })
                handler.error(function (data) {
                    alert("There was some error processing your request. Please try after some time.");
                });`

JS Part for NUMBERS API:

`var handler = $http.get("http://numbersapi.com/"+ placeEntered +"/"+ searchQuery +"/date?json");

                handler.success(function (data) {
                            $scope.venueList[0] = {
                                "text": data.text,
                                "year": data.text,
                                "type": data.text,
                                "number": data.text,
                                "found": data.text,
                            };


                })`

Screen shots:

1. Run server.js by giving a port number.Here I used port number 8081, so run http://127.0.0.1:8081/

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP8/Documentation/Running%20server.PNG)

2. After running server to display the Html page run  http://127.0.0.1:8081/ by adding the respective html file.

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP8/Documentation/Main%20screen.png)

3. Enter the id respective to the symptom and display the disease he has.

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP8/Documentation/Results%20screen.PNG)

4. Screen shot related to NUMBERS API. Here we enter Month and Date of a specific day and we get specialty of that day.

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP8/Documentation/Numbers%20API.png) 

Technical Partner Github link: https://github.com/vp5dt/ICP_Assignment/tree/master/ICP8

Technical Partner Wiki link: https://github.com/vp5dt/ICP_Assignment/wiki/ICP8-MEAN-application

