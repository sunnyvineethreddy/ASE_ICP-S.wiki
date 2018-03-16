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

Inserting Data into DB:

`var MongoClient = require('mongodb').MongoClient;
var assert = require('assert');
var url = 'mongodb://vineeth1:1234@ds125896.mlab.com:25896/icp9';

var insertDocument = function(db, callback) {
    db.collection('userdetails').insertMany([
        {
            "userID":"sunnyvineethreddy1",
            "fname" : "vineeth",
            "lname" : "reddy",
            "city":"Kansas City",
            "mobile":"+1 816-682-6730"
    },
        {
            "userID":"sunnyvineethreddy2",
            "fname" : "vineeth",
            "lname" : "reddy",
            "city":"Kansas City",
            "mobile":"+1 816-682-6731"
        },
        {
            "userID":"sunnyvineethreddy3",
            "fname" : "vineeth",
            "lname" : "reddy",
            "city":"Kansas City",
            "mobile":"+1 816-682-6732"
        },
    {
        "userID":"sunnyvineethreddy",
        "fname" : "vineeth",
        "lname" : "reddy",
        "city":"Kansas City",
        "mobile":"+1 816-682-6735"
    },
        function(err, result) {
        assert.equal(err, null);
        console.log("Inserted a document into the userdetails collection.");
        callback();
    }]);
};
MongoClient.connect(url, function(err, client) {
    assert.equal(null, err);
    var database = client.db('icp9')
    insertDocument(database, function() {
        client.close();
    });
});`

Searching Data:

`/*
 * Created by mnpw3d on 20/10/2016.
 */

var MongoClient = require('mongodb').MongoClient;
var assert = require('assert');
var url = 'mongodb://vineeth1:1234@ds125896.mlab.com:25896/icp9';

var findUserwithPhone = function(db,callback) {
    var cursor = db.collection('userdetails').find({"mobile":"+1 816-682-6731"});
    cursor.each(function(err,doc) {
        assert.equal(err,null);
        if(doc != null)
        {
            console.log("User Name:" + doc.userID);
            console.log("First Name:" + doc.fname);
            console.log("Last Name:" + doc.lname);
            console.log("city:" + doc.city);
        }
    });
}

MongoClient.connect(url, function(err, client) {
    assert.equal(null, err);
    var database = client.db('icp9');
    findUserwithPhone(database, function() {
        client.close();
    });
});`

Screen shots:

![](https://github.com/sunnyvineethreddy/ASE_ICP-S/blob/master/ICP9/Documentation/Searched%20Data.PNG)

