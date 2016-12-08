##There are 3 ways to achieve it
* Annotating members of primary key with @Id
* Create a separate class with Primary Key Elements & use @EmbeddedId
* Using Embeddable class

###1st Approach
* Annotating each member with @Id
* Mentioning the Id class with @IdClass
* Id Class should always be serializable 

###2nd Approach
* Annotating the primary key with @EmbeddedId
* Primary class should be serializable

###3rd Approach
* Annotate the Primary Key class with @Id
* Primary Key Class should be @Embeddable & Serializable 

Notes:
* Embedded Class should be serializable 
* Should have implemented hashcode & equals
