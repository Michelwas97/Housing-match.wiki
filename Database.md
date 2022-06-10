# Database :floppy_disk:
For the housing match we need to be able to store several kinds of data into a database. The database that I am going to use is [MongoDB](https://www.mongodb.com/what-is-mongodb).

>MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need - MongoDB

MongoDB is a free to use, document-oriented NoSQL database that stores data in JSON-like documents. MongoDB is not a relational database, it does not have a schema defined beforehand. This means it doesn't matter how you create your documents. Downside to this fact is that there are no relations that we can use to connect users to each other when one likes the other, Therefore we have to fake that the one liking a student is actually connected to the liked person.

## The database structure
There is one cluster with one collection which holds all information needed to find and filter a house.
~~~
{
  "_id": {
    "$oid": "ObjectID"
  },
  "prijs": number,
  "education": "string",
  "stad": "string"
  "favorited": boolean
}
~~~