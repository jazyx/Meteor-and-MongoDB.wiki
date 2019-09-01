In a Terminal window, start the `mongo` shell:
```bash
$ mongo
MongoDB shell version v4.2.0
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
# ... skipping various warnings
---
```
Create a database called `custom`, a collection called `test` and insert a document for your Meteor app to find.

**`> use custom`**  
`switched to db custom`  
**`> db.test.find()`**  
**`> db.test.insertOne( { message: "Retrieved from MongoDB server running  on port 27017" } )`**  
```bash
{
	"acknowledged" : true,
	"insertedId" : ObjectId("5d6bc85a3aa060277b9b21aa")
}
```
**`> db.test.find()`**
```bash
{ "_id" : ObjectId("5d6bc85a3aa060277b9b21aa"), "message" : "Retrieved from MongoDB server running  on port 27017" }
> 
```
