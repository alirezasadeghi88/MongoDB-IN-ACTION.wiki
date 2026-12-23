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

## REST and HTTP

- HTTP itself defines some useful capabilities that play very well with the REST style.
For example, the HTTP verbs (e.g., GET, POST, and PUT) already have well
understood meanings in the HTTP specification as to how they should work with
resources. The REST architectural style actually tells us that methods should behave
the same way on all resources, and the HTTP specification happens to define a bunch
of methods we can use. GET retrieves a resource in an idempotent way, and POST
creates a new resource. This means we can avoid lots of different createCustomer or
editCustomer methods. Instead, we can simply POST a customer representation to
request that the server create a new resource, and initiate a GET request to retrieve a
representation of a resource. Conceptually, there is one endpoint in the form of a
Customer resource in these cases, and the operations we can carry out upon it are
baked into the HTTP protocol.
HTTP also brings a large ecosystem of supporting tools and technology. We get to
use HTTP caching proxies like Varnish and load balancers like mod_proxy, and
many monitoring tools already have lots of support for HTTP out of the box. These
building blocks allow us to handle large volumes of HTTP traffic and route them
smartly, in a fairly transparent way. We also get to use all the available security con
trols with HTTP to secure our communications. From basic auth to client certs, the
HTTP ecosystem gives us lots of tools to make the security process easier, and we’ll
explore that topic more in Chapter 9. That said, to get these benefits, you have to use
HTTP well. Use it badly, and it can be as insecure and hard to scale as any other tech
nology out there. Use it right, though, and you get a lot of help.
Note that HTTP can be used to implement RPC too. SOAP, for example, gets routed
over HTTP, but unfortunately uses very little of the specification. Verbs are ignored,
as are simple things like HTTP error codes. All too often, it seems, the existing, well
understood standards and technology are ignored in favor of new standards that can
only be implemented using brand-new technology—conveniently provided by the
same companies that help design the new standards in the first place!

## Hypermedia As the Engine of Application State

- Another principle introduced in REST that can help us avoid the coupling between
client and server is the concept of hypermedia as the engine of application state (often
abbreviated as HATEOAS, and boy, did it need an abbreviation). This is fairly dense
wording and a fairly interesting concept, so let’s break it down a bit.
Hypermedia is a concept whereby a piece of content contains links to various other
pieces of content in a variety of formats (e.g., text, images, sounds). This should be
pretty familiar to you, as it’s what the average web page does: you follow links, which
are a form of hypermedia controls, to see related content. The idea behind HATEOAS
is that clients should perform interactions (potentially leading to state transitions)
with the server via these links to other resources. It doesn’t need to know where
exactly customers live on the server by knowing which URI to hit; instead, the client
looks for and navigates links to find what it needs.
This is a bit of an odd concept, so let’s first step back and consider how people inter
act with a web page, which we’ve already established is rich with hypermedia controls.
Think of the Amazon.com shopping site. The location of the shopping cart has
changed over time. The graphic has changed. The link has changed. But as humans
we are smart enough to still see a shopping cart, know what it is, and interact with it.
We have an understanding of what a shopping cart means, even if the exact form and
underlying control used to represent it has changed. We know that if we want to view
the cart, this is the control we want to interact with. This is why web pages can
change incrementally over time. As long as these implicit contracts between the cus
tomer and the website are still met, changes don’t need to be breaking changes.