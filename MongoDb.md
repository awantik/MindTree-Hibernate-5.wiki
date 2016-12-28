###Introduction
* NoSQL Database
* Open-source document database
* Written in C++
* cross-platform
* high-performance
* high availability
* ease of scalablity

###Document
* It's like one entry in RDBMS
* It's a key-value pair
* Dynamic schema - means the entries needn't be same

###Collection
* A collection consists of many documents
* Similar to table in RDBMS
* A collection exits within a database

###Database
* A database consist of many collections
* It's physical holder of collections.
* A single mongoDb can have multiple databases

###Advantages of MongoDB over RDBMS
* Schema less
* No complex joins
* Scaling

###Why MongoDB?
* Document Oriented structure
* Big Data applications
* Content Management & Delivery
* Mobile & Social Infrastructure
* User Data management
* Data Hub

###Data Modeling
* Data in mongodb has flexible schema, they do not need to have same fields
* Combine objects into one document, if you are using them together.
* If objects are unrelated completely, put them in different documents.
* Feel free to duplicate data since disk space is cheap.

###Example for understanding
* Blog have unique title, details & url
* Multiple tags on each blog
* Blog will have name of publisher & num of likes
* Every post have comments given by users with data,time, etc.

* Tables in RDBMS - Comments, Blog, Tags
-------------  
|           |
| Comments  |
-------------

-------------
|           |
| Blogs     |
-------------

-------------
|           |
| Comments  |
-------------

In MongoDB

    {
      _id: BLOG_ID,
      title: 'Learning Hibernate',
      details: 'Some useful information goes here',
      url: 'www.github.com',
      comments : [
        {
          user:'awi',
          date:'22111985'
          comment:'too good stuff',
          likes:100,
        },
        {
          user:'bwi',
          date:'23111985'
          comment:'good stuff',
          likes:200,
        }
      ]
  
