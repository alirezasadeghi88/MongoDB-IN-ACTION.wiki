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

