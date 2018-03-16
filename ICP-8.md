                                   !!!!Advanced Software Engineering ICP 8!!!!

Name: Vineeth Reddy Kottam

Class Id: 15

LabId: 7-1

Mail-id: vkpcw@mail.umkc.edu

Professor: Yug Yung Lee

**Objective:**

_Creating an application to store and search values in MondoDb._

**Features:**

_MongoDb._ , Node.js

MongoDb Creation: 

Steps:

Step:1 Signup into MLAB and create a account.

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP9/Documentation/MLAB%20Account.PNG)

Step: 2 create a mongo database for further usage:

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP9/Documentation/DataBase.PNG)

Step: 3 create a user in the database.

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP9/Documentation/User%20Creation.PNG)

step: 4 we can check the number of documents inserted by the user in collections.

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP9/Documentation/Collection.PNG)

step: 5 Check the inserted data in click of the user in collections.

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP9/Documentation/Document.PNG) 

**Code Snippets:**

Creating mongodb connetion:



`var MongoClient = require('mongodb').MongoClient;
var assert = require('assert');
var url = 'mongodb://vineeth1:1234@ds125896.mlab.com:25896/icp9';
MongoClient.connect(url, function(err, db) {
    assert.equal(null, err);
    console.log("Connected correctly to server.");
    db.close();
});`


