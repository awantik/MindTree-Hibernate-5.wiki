* Hibernate OGM provides JPA support to NoSQL solutions. 
* It reuses Hibernate OGM's engine but persists entities into a NoSQL datastore instead of relational database.
* OGM talks to NoSQL backends via store-specific dialects. 
    Key/value : Infinispan
    Document  : MongoDB
    Graph     : Neo4j
* Hibernate OGM supports several ways of searching entities & returning them as Hibernate managed objects
    JP-QL queries ( convert them into backend queries )
    datastore specific native queries
    full-text queries, using Hibernate Search as indexing engine
* At times when JPA is not enough, Hibernate OGM extends it with family specific & product specific option.
* Mix-and-match, NoSQL & Neo4j

###JP-QL
* Hibernate OGM parses the JP-QL string & calls appropriate translator function to build native queries. 
* For complex query, the Teiid query engine is used as an intermediate engine

###What Hibernate OGM supports
* store data in key/value 
* store data in document
* Graph database - Neo4j
* Support for collections
* Support forJP-QL queries
* Support for Hibernate text-search
  
