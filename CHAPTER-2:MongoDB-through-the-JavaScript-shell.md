# CHAPTER 2:MongoDB through the JavaScript shell

- The previous chapter hinted at the experience of running MongoDB. If you’re
ready for a more hands-on introduction, this is it. Using the MongoDB shell, this
chapter teaches the database’s basic concepts through a series of exercises. You’ll
learn how to create, read, update, and delete (CRUD) documents and, in the pro
cess, get to know MongoDB’s query language. In addition, we’ll take a preliminary
look at database indexes and how they’re used to optimize queries. Then we’ll end
the chapter by exploring some basic administrative commands, and I’ll suggest a
few ways of getting help as you continue on. Think of this chapter as both an elabo
ration of the concepts already introduced and as a practical tour of the most com
mon tasks performed from the MongoDB shell.

## 2.1 Diving into the MongoDB shell

- MongoDB’s JavaScript shell makes it easy to play with data and get a tangible sense for
documents, collections, and the database’s particular query language. Think of the
following walkthrough as a practical introduction to MongoDB.
 We’ll begin by getting the shell up and running. Then we’ll look at how JavaScript
represents documents, and you’ll learn how to insert these documents into a MongoDB
collection. To verify these inserts, you’ll practice querying the collection. Then it’s on
to updates. Finally, you’ll learn how to clear and drop collections.

## REST

- REpresentational State Transfer (REST) is an architectural style inspired by the Web.
There are many principles and constraints behind the REST style, but we are going to
focus on those that really help us when we face integration challenges in a microservi
ces world, and when we’re looking for an alternative style to RPC for our service
interfaces.
Most important is the concept of resources. You can think of a resource as a thing
that the service itself knows about, like a Customer. The server creates different repre
sentations of this Customer on request. How a resource is shown externally iscompletely decoupled from how it is stored internally. A client might ask for a JSON
representation of a Customer, for example, even if it is stored in a completely different
format. Once a client has a representation of this Customer, it can then make requests
to change it, and the server may or may not comply with them.
There are many different styles of REST, and I touch only briefly on them here. I
strongly recommend you take a look at the Richardson Maturity Model, where the
different styles of REST are compared.