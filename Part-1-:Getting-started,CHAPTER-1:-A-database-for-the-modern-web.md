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

#### 1.2.3 Secondary indexes

- Secondary indexes in MongoDB are implemented as B-trees. B-tree indexes, also
the default for most relational databases, are optimized for a variety of queries, includ
ing range scans and queries with sort clauses. By permitting multiple secondary
indexes, MongoDB allows users to optimize for a wide variety of queries.
 With MongoDB, you can create up to 64 indexes per collection. The kinds of
indexes supported include all the ones you’d find in an RDMBS; ascending, descend
ing, unique, compound-key, and even geospatial
indexes are supported. 

<img width="140" height="117" alt="image" src="https://github.com/user-attachments/assets/b0eccf6a-efd8-415a-ad80-1ca7f84d50f7" />

#### 1.2.4 Replication 

- MongoDB provides database replication via a topology
known as a replica set. Replica sets distribute data across
machines for redundancy and automate failover in the
event of server and network outages. Additionally, repli
cation is used to scale database reads.  
Replica sets consist of exactly one primary node and
one or more secondary nodes. Like the master-slave
replication that you may be familiar with from other
databases, a replica set’s primary node can accept both
reads and writes, but the secondary nodes are read-only.
What makes replica sets unique is their support for
automated failover: if the primary node fails, the cluster
will pick a secondary node and automatically promote it
to primary. When the former primary comes back
online, it’ll do so as a secondary

#### 1.2.5 Speed and durability

-  In MongoDB’s case, users control the speed and durability trade-off by choosing
write semantics and deciding whether to enable journaling. All writes, by default, are
fire-and-forget, which means that these writes are sent across a TCP socket without
requiring a database response. If users want a response, they can issue a write using a
special safe mode provided by all drivers. This forces a response, ensuring that the write
has been received by the server with no errors. Safe mode is configurable; it can also
be used to block until a write has been replicated to some number of servers. For
high-volume, low-value data (like clickstreams and logs), fire-and-forget-style writes
can be ideal. For important data, a safe-mode setting is preferable. 
 In MongoDB v2.0, journaling is enabled by default. With journaling, every write is
committed to an append-only log. If the server is ever shut down uncleanly (say, in a
power outage), the journal will be used to ensure that MongoDB’s data files are restored
to a consistent state when you restart the server. This is the safest way to run MongoDB.

---

### 1.3 MongoDB’s core server and tools

#### Database drivers

- If the notion of a database driver conjures up nightmares of low-level device hacking,
don’t fret. The MongoDB drivers are easy to use. Every effort has been made to pro
vide an API that matches the idioms of the given language while also maintaining rela
tively uniform interfaces across languages. For instance, all of the drivers implement
similar methods for saving a document to a collection, but the representation of the
document itself will usually be whatever is most natural to each language. In Ruby,
that means using a Ruby hash. In Python, a dictionary is appropriate. And in Java,
which lacks any analogous language primitive, you represent documents using a spe
cial document builder class that implements LinkedHashMap.

#### Command-line tools

- MongoDB is bundled with several command-line utilities:
 mongodump and mongorestore—Standard utilities for backing up and restoring
a database. mongodump saves the database’s data in its native BSON format and
thus is best used for backups only; this tool has the advantage of being usable
for hot backups which can easily be restored with mongorestore.
 mongoexport and mongoimport—These utilities export and import JSON, CSV,
and TSV data; this is useful if you need your data in widely supported formats.
mongoimport can also be good for initial imports of large data sets, although
you should note in passing that before importing, it’s often desirable to adjust
the data model to take best advantage of MongoDB. In those cases, it’s easier to
import the data through one of the drivers using a custom script.
 mongosniff—A wire-sniffing tool for viewing operations sent to the database.
Essentially translates the BSON going over the wire to human-readable shell
statements.
 mongostat—Similar to iostat; constantly polls MongoDB and the system to
provide helpful stats, including the number of operations per second (inserts,
queries, updates, deletes, and so on.), the amount of virtual memory allocated,
and the number of connections to the server.

---

### 1.4Why MongoDB?

- According to its creators, MongoDB has been
designed to combine the best features of key-value stores and relational databases.
Key-value stores, because of their simplicity, are extremely fast and relatively easy to
scale. Relational databases are more difficult to scale, at least horizontally, but admit a
rich data model and a powerful query language. If MongoDB represents a mean
between these two designs, then the reality is a database that scales easily, stores rich
data structures, and provides sophisticated query mechanisms.

#### 1.4.MongoDB versus other databases

- The number of available databases has exploded, and weighing one against another
can be difficult. Fortunately, most of these databases fall under one of a few catego
ries. In the sections that follow, I describe simple and sophisticated key-value stores,
relational databases, and document databases, and show how these compare and con
trast with MongoDB.

##### SIMPLE KEY-VALUE STORES

Simple key-value stores do what their name implies: they index values
 based on a sup
plied key. A common use case is caching. The best-known simple key-value store is memcached (pronounced mem-cash-dee).
Memcached stores its data in memory only, so it trades persistence for speed.memcached nodes running across multiple servers can act as a single data
store, eliminating the complexity of maintaining cache state across machines.

##### SOPHISTICATED KEY-VALUE STORES

- 
It’s possible to refine the simple key-value model to handle complicated read/write
schemes or to provide a richer data model. In these cases, we end up with what we’ll
term a sophisticated key-value store. One example is Amazon’s Dynamo, described in a
widely studied white paper entitled Dynamo: Amazon’s Highly Available Key-value Store.
The aim of Dynamo is to be a database robust enough to continue functioning in the
face of network failures, data center outages, and other similar disruptions. This
requires that the system can always be read from and written to, which essentially
requires that data be automatically replicated across multiple nodes. If a node fails, a
user of the system, perhaps in this case a customer with an Amazon shopping cart,
won’t experience any interruptions in service. Dynamo provides ways of resolving the
inevitable conflicts that arise when a system allows the same data to be written to mul
tiple nodes. At the same time, Dynamo is easily scaled. Because it’s masterless—all
nodes are equal—it’s easy to understand the system as a whole, and nodes can be
added easily. Although Dynamo is a proprietary system, the ideas used to build it have
inspired many systems falling under the NoSQL umbrella, including Cassandra, Proj
ect Voldemort, and Riak.

##### RELATIONAL DATABASES

- Much has already been said of relational databases in this introduction, so in the inter
est of brevity, I need only discuss what RDBMSs have with common with MongoDB and
where they diverge. MongoDB and MySQL10 are both capable of representing a rich
data model, although where MySQL uses fixed-schema tables, MongoDB has schema
free documents. MySQL and MongoDB both support B-tree indexes, and those accus
tomed to working with indexes in MySQL can expect similar behavior in MongoDB.
MySQL supports both joins and transactions, so if you must use SQL or if you require
transactions, then you’ll need to use MySQL or another RDBMS. That said,
MongoDB’s document model is often rich enough to represent objects without
requiring joins. And its updates can be applied atomically to individual documents,
providing a subset of what’s possible with traditional transactions. Both MongoDB and
MySQL support replication. As for scalability, MongoDB has been designed to scale
horizontally, with sharding and failover handled automatically. Any sharding on
MySQL has to be managed manually, and given the complexity involved, it’s more
common to see a vertically scaled MySQL system.

##### DOCUMENT DATABASES

- Few databases identify themselves as document databases. As of this writing, the only
well-known document database apart from MongoDB is Apache’s CouchDB.
CouchDB’s document model is similar, although data is stored in plain text as JSON,
whereas MongoDB uses the BSON binary format. Like MongoDB, CouchDB supports
secondary indexes; the difference is that the indexes in CouchDB are defined by writ
ing map-reduce functions, which is more involved than the declarative syntax used by
MySQL and MongoDB. They also scale differently. CouchDB doesn’t partition data
across machines; rather, each CouchDB node is a complete replica of every other.

#### 1.4.2

- Use cases and production deployments
Let’s be honest. You’re not going to choose a database solely on the basis of its fea
tures. You need to know that real businesses are using it successfully. Here I provide
a few broadly defined use cases for MongoDB and give some examples of its use in
production.

##### WEB APPLICATIONS

- MongoDB is well suited as a primary data store for web applications. Even a simple
web application will require numerous data models for managing users, sessions, app
specific data, uploads, and permissions, to say nothing of the overarching domain.
Just as this aligns well with the tabular approach provided by relational databases, so
too does it benefit from MongoDB’s collection and document model. And because
documents can represent rich data structures, the number of collections needed will
usually be less than the number of tables required to model the same data using a
fully normalized relational model. In addition, dynamic queries and secondary
indexes allow for the easy implementation of most queries familiar to SQL developers.
Finally, as a web application grows, MongoDB provides a clear path for scale.

##### AGILE DEVELOPMENT

- Regardless of what you may think about the agile development movement, it’s hard to
deny the desirability of building an application quickly. A number of development
teams, including those from Shutterfly and The New York Times, have chosen
MongoDB in part because they can develop applications much more quickly on it than
on relational databases. One obvious reason for this is that MongoDB has no fixed
schema, so all the time spent committing, communicating, and applying schema
changes is saved.
 In addition, less time need be spent shoehorning the relational representation of
data into an object-oriented data model or dealing with the vagaries, and optimizing
the SQL produced by, an ORM. Thus, MongoDB often complements projects with
shorter development cycles and agile, mid-sized teams.

##### ANALYTICS AND LOGGING

- I alluded earlier to the idea that MongoDB works well for analytics and logging, and
the number of application using MongoDB for these is growing fast. Often, a well
established company will begin its forays into the MongoDB world with special apps
dedicated to analytics. Some of these companies include GitHub, Disqus, Justin.tv,
and Gilt Groupe, among others.
 MongoDB’s relevance to analytics derives from its speed and from two key features:
targeted atomic updates and capped collections. Atomic updates let clients efficiently
increment counters and push values onto arrays. Capped collections, often useful for
logging, feature fixed allocation, which lets them age out automatically. Storing
logging data in a database, as compared with the file system, provides easier organiza
tion and much greater query power. Now, instead of using grep or a custom log search
utility, users can employ the MongoDB query language they know and love to examine
log output.

##### CACHING

- 
A data model that allows for a more holistic representation of objects, combined with
faster average query speeds, frequently allows MongoDB to be run in place of the more
traditional MySQL/memcached duo. For example, TBE, mentioned earlier, has been
able to dispense with memcached, serving page requests directly from MongoDB.

##### VARIABLE SCHEMAS

- Here you’re pulling down a small sample of the Twitter stream and piping that
directly into a MongoDB collection. Since the stream produces JSON documents,
there’s no need to munge the data before sending it to database. The mongoimport
tool directly translates the data to BSON. This means that each tweet is stored with its
structure intact, as a separate document in the collection. So you can immediately
operate on the data, whether you want to query, index, or perform a map-reduce
aggregation on it. And there’s no need to declare the structure of the data in advance.
 If your application needs to consume a JSON API, then having a system that so eas
ily translates JSON is invaluable. If you can’t possibly know the structure of your data
before you store it, then MongoDB’s lack of schema constraints may greatly simply
your data model.

#### 1.5Tips and limitations

- 
For all these good features, it’s worth keeping in mind a system’s trade-offs and limita
tions. Some limitations should be noted before building a real-world application on
MongoDB and running in production. Most of these are consequences of MongoDB’s
use of memory-mapped files.
 First, MongoDB should usually be run on 64-bit machines. 32-bit systems are capa
ble of addressing only 4 GB of memory. Acknowledging that typically half of this mem
ory will be allocated by the operating system and program processes, this leaves just
2 GB of memory on which to map the data files. So if you’re running 32-bit, and if you
have even a modest number of indexes defined, you’ll be strictly limited to as little as
1.5 GB of data. Most production systems will require more than this, and so a 64-bit
system will be necessary.1