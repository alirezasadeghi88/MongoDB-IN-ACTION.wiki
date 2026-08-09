Welcome to the MongoDB-IN-ACTION wiki!
MongoDB’s key features
A database is defined in large part by its data model.MongoDB’s data model is document-oriented.shows a sample document representing an article on a social news site, a document is essentially a set of property names and
their values.
ongoDB’s key features
A database is defined in large part by its data model.MongoDB’s data model is document-oriented. a document is essentially a set of property names and
their values. The values can be simple data types, such as strings, numbers, and dates.But these values can also be arrays and even other documents C. These latter con 
structs permit documents to represent a variety of rich data structures
Ad hoc queries
To say that a system supports ad hoc queries is to say that it’s not necessary to define in
advance what sorts of queries the system will accept. Relational databases have this
property; they will faithfully execute any well-formed SQL query with any number of
conditions. Ad hoc queries are easy to take for granted if the only databases you’ve ever used have been relational. But not all databases support dynamic queries.