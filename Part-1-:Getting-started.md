# Part 1 :Getting started

This part of the book provides a broad, practical introduction to MongoDB.
It also introduces the JavaScript shell and the Ruby driver, both of which are
used in examples throughout the book. 
 In chapter 1, we’ll look at MongoDB’s history, design goals, and application
use cases. We’ll also see what makes MongoDB unique as we contrast it with
other databases emerging in the “NoSQL” space. 
 In chapter 2, you’ll become conversant in the language of MongoDB’s shell.
You’ll learn the basics of MongoDB’s query language, and you’ll practice by cre
ating, querying, updating, and deleting documents. We’ll round out the chapter
with some advanced shell tricks and MongoDB commands. 
 Chapter 3 introduces the MongoDB drivers and MongoDB’s data format,
BSON. Here you’ll learn how to talk to the database through the Ruby program
ming language, and you’ll build a simple application in Ruby demonstrating
MongoDB’s flexibility and query power. 

---

## CHAPTER 1: A database for
the modern web

### 1.2MongoDB’s key features

- A database is defined in large part by its data model. 

#### 1.2.1The document data model

- MongoDB’s data model is document-oriented. a document is essentially a set of property names and
their values. The values can be simple data types, such as strings, numbers, and dates.
But these values can also be arrays and even other documents C. These latter con
structs permit documents to represent a variety of rich data structures.The technique of separating an object’s
data into multiple tables likes this is known as normalization. A normalized data set,
among other things, ensures that each unit of data is represented in one place only. What’s important to note here is that a document
oriented data model naturally represents data in an aggregate form, allowing you to
work with an object holistically: all the data representing a post, from comments to
tags, can be fitted into a single database object.ments need not conform to a prespecified schema. With a relational database, you
store rows in a table. Each table has a strictly defined schema specifying which col
umns and types are permitted. If any row in a table needs an extra field, you have to
alter the table explicitly. MongoDB groups documents into collections, containers
that don’t impose any sort of schema. In theory, each document in a collection can
have a completely different structure; in practice, a collection’s documents will be rel
atively uniform. But this lack of imposed schema confers some advantages. First, your application
code, and not the database, enforces the data’s structure. This can speed up initial
application development when the schema is changing frequently. Second, and more
significantly, a schemaless model allows you to represent data with truly variable prop
erties

#### 1.2.2Ad hoc queries

- To say that a system supports ad hoc queries is to say that it’s not necessary to define in
advance what sorts of queries the system will accept. Relational databases have this
property; they will faithfully execute any well-formed SQL query with any number of
conditions. Ad hoc queries are easy to take for granted if the only databases you’ve ever used have been relational. But not all databases support dynamic queries.The equivalent query in MongoDB is specified using a document as a matcher. The
special $gt key indicates the greater-than condition.
