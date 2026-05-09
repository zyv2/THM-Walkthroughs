What is NoSQL

A NoSQL database refers to a non-relational database that is short for non SQL and Not only SQL. It is a data-storing and data-retrieving system. NoSQL databases are commonly used nowadays for big Data and IoT devices due to their powerful features such as fast queries, ease of use to developers, scale easily, and flexible data structure. 

Today, we will cover the basic concepts of NoSQL databases and information gathering, enumeration, and exploiting NoSQL vulnerabilities.  

Understanding NoSQL

Various types of NoSQL databases can be covered, including MongoDB, Couchbase, RavenDB, etc. However, in this task, we will focus on MongoDB database, a free and popular document-store NoSQL database.

Similar to relational databases (such as MySQL and MSSQL), MongoDB consists of databases, tables, fields but with different names where 

- Collections are similar to tables or views in MySQL and MSSQL.
- Documents are similar to rows or records in MySQL and MSSQL.
- Fields are similar to columns in MySQL and MSSQL.

The following graph shows a visual example of these terms as we have a database named AoC3 that has two collections: users, roles. The users collection has two documents (2 records). Documents in MongoDB are objects stored in a format called [BSON](https://bsonspec.org/), which supports [JSON](https://www.json.org/json-en.html) data types for document storing.

![](https://tryhackme-images.s3.amazonaws.com/user-uploads/5d617515c8cd8348d0b4e68f/room-content/753375399860b87237241fbd9ab2af72.png)  

Also, it is useful to briefly look at and compare the query [operators](https://docs.mongodb.com/manual/reference/operator/query/) between MongoDB and MySQL:

- $and equivalent to AND in MySQL
- $or equivalent to OR in MySQL
- $eq equivalent to = in MySQL



# Interacting

Local
```
mongo

# show databases

show databases

> db.users.insert({id:"1", username: "admin", email: "admin@thm.labs", password: "idk2021!"})

> db.users.insert({id:"2", username: "user", email: "user@thm.labs", password: "password1!"})

> db.users.find()

> db.users.update({id:"2"}, {$set: {username: "tryhackme"}});
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.users.find()
{ "_id" : ObjectId("68cfd852ef8d645d08be1295"), "id" : "1", "username" : "admin", "email" : "admin@thm.labs", "password" : "idk2021!" }
{ "_id" : ObjectId("68cfd864ef8d645d08be1296"), "id" : "2", "username" : "tryhackme", "email" : "user@thm.labs", "password" : "password1!" }
> db.users.remove({'id':'2'})
WriteResult({ "nRemoved" : 1 })
> db.users.find()
{ "_id" : ObjectId("68cfd852ef8d645d08be1295"), "id" : "1", "username" : "admin", "email" : "admin@thm.labs", "password" : "idk2021!" }

# auth tech

> db.users.findOne({username: "admin", password: "adminpass"})
null
> db.users.findOne({username: "admin", password: "idk2021!"})
{
        "_id" : ObjectId("68cfd852ef8d645d08be1295"),
        "id" : "1",
        "username" : "admin",
        "email" : "admin@thm.labs",
        "password" : "idk2021!"
}
> 

```


Before exploiting the NoSQL injection, there are MongoDB operators that we need to be familiar with that are heavily used in the injections, which are:  

$eq - matches records that equal to a certain value

$ne - matches records that are not equal to a certain value

$gt - matches records that are greater than a certain value.

$where - matches records based on Javascript condition

$exists - matches records that have a certain field

$regex - matches records that satisfy certain regular expressions.




# Exploit

 `http://example.thm.labs/search?username=admin&role[$ne]=user`

Note that we inject the MongoDB operator [$ne] (not equal) in the role parameter. We can also use the same concept to pass the MongoDB operators in the POST requests.

We built a playground web application to search for the user(s) with a specific role! To perform NoSQL injection, first, you need to bypass the login page, as we discussed in the previous section.

Let's see the normal case where we search for username is equal ben with the user role.

  `http://example.thm.labs/search?username=ben&role=user`

As a result, the web application returns the expected result from MongoDB. Now let's inject MongoDB to show unexpected results! We will try to list all usernames that have a user role!

  `http://example.thm.labs/search?username[$ne]=ben&role=user`