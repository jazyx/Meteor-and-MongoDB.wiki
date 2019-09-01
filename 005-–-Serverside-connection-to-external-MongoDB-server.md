# Aim

In this step, you will add a script that will connect to the external MongoDB server that you set up in the last step. You will see that you have can connect to any database, and that you can create and destroy collections.

# Actions 

### 1. Create a new JavaScript file at `mongo/server/mongo-test.js`:

```javascript
// Adapted from https://mongodb.github.io/node-mongodb-native/3.3/quick-start/quick-start/

const MongoClient = require('mongodb').MongoClient;

console.log("*** mongo-test.js is being loaded ***")

class MongoTest {
  constructor({
    host   = "localhost"
  , port   = 3001
  , dbName = "meteor"
  }) {
    console.log("+++ MongoTest is being instanciated +++")
    this.dbName = dbName
    this.url    = `mongodb://${host}:${port}`

    // Ensure DeprecationWarnings are not shown in the Terminal 
    const options = {
      useNewUrlParser:    true
    , useUnifiedTopology: true
    }
    this.client = new MongoClient(this.url, options)

    this.client.connect(this.connectionCallback.bind(this))
  }

  connectionCallback(error, result) {
    if (error) {
      return console.log(error)
    }

    console.log(`--- Connected successfully to ${this.url} ---`)
    this.db = this.client.db(this.dbName)
    this.runSmokeTests()
  }

  runSmokeTests() {
    const collectionName = "test"

    new Promise(( resolve, reject ) => {
      return this.dropCollection( collectionName, resolve )
    }).then(() => {
      return this.insertTest( collectionName )
    }).then( commandResult => {
      return this.findTest( commandResult, collectionName )
    }).then( cursor => {
      return this.showDocuments(cursor)
    }).then( () => {
      return this.listCollections()
    }).catch(
      error => console.log(error)
    ).then (() => this.closeConnection())
  }

  dropCollection(collectionName, resolve, reject) {
    const promise = this.db.dropCollection(collectionName)

    promise.then(
      () => console.log("Collection '"+collectionName+"' dropped")
    ).catch (
      reason => {
        console.log(
          "Collection '"+collectionName+"' not dropped:"
        , reason.codeName
        )
        return resolve(false)
      }
    ).then(() => resolve())
  }

  insertTest(collectionName) {
    const collection = this.db.collection(collectionName);
    const document = { hello: "world" }

    // Return a promise that will either be:
    // - resolved with a CommandResult object as the value
    // - or rejected with a MongoError
    return collection.insertOne(document)
  }

  findTest(commandResult, collectionName) {
    // // Expected:
    // commandResult.result = { n: 1, ok: 1 }
    // commandResult.ops  = [ { hello: 'world', _id: <hex number> } ]

    const error = commandResult.result.n !== 1
                ? "WARNING! insertOne error: result.n should be 1"
                : commandResult.ops.length !== 1
                  ? "WARNING! insertOne error: ops.length should be 1"
                  : null
    if (error) {
      console.log(error)
    }

    const collection = this.db.collection(collectionName);
    // Return a promise that will either be:
    // - resolved with a Cursor object as the value
    // - or rejected
    return collection.find()
  }

  showDocuments(cursor) {
    console.log("\nShowing all documents in collection 'test'...")

    // https://mongodb.github.io/node-mongodb-native/3.3/api/Cursor.html#forEach
    // MongoDB's cursor.forEach can take two arguments
    // 1. An iterator callback, executed for each document in the
    //    cursor
    // 2, An `end`  callback, which is called after the iteration 
    //    has finished

    return new Promise(
      (resolve) => {
        cursor.forEach(
          // Iterate through documents...
          document => {console.log(document)}

          // ... and finally resolve the promise so that the next
          // chained method can be called
        , () => resolve()
        )
      }
    )
  }

  listCollections() {
    console.log("\nShowing all collections...")
    const collectionsCursor = this.db.listCollections()

    return new Promise(
      (resolve, reject) => {
        collectionsCursor.forEach (
          // Iterate through collections...
          (collection) => {
            console.log(collection ? collection.name : collection)
          }

          // ... and finally resolve the promise so that the next
          // chained method can be called
        , () => resolve()
      )
    })
  }

  closeConnection() {
    console.log("\nTests complete. Closing connection to MongoDB.\n")
    this.client.close()
  }
}

const mongoTest = new MongoTest({
  host:   "localhost"
, port:   27017
, dbName: "custom"
})

export { mongoTest }
```

### 2. Modify `mongo/server/main.js` to activate the script that you have just created:

```javascript
import { Meteor } from 'meteor/meteor';
import Links from '/imports/api/links';
```
**`import { mongoTest } from './mongo-test.js'`**
```javascript
function insertLink(title, url) {
  Links.insert({ title, url, createdAt: new Date() });
}

Meteor.startup(() => {
  // ... existing code
});
```

## Output in Terminal window

```bash
$ meteor
[[[[[ ~/Repos/Meteor/mongo ]]]]]              

=> Started proxy.                             
=> Started MongoDB.                           
I20190901-11:43:24.961(3)? *** mongo-test.js is being loaded ***
I20190901-11:43:24.982(3)? +++ MongoTest is being instanciated +++
I20190901-11:43:25.011(3)? --- Connected successfully to mongodb://localhost:27017 ---
=> Started your app.

=> App running at: http://localhost:3000/
I20190901-11:43:25.019(3)? Collection 'test' not dropped: NamespaceNotFound
I20190901-11:43:25.047(3)? 
I20190901-11:43:25.048(3)? Showing all documents in collection 'test'...
I20190901-11:43:25.052(3)? { _id: 5d6b84adb110ab602e12dd64, hello: 'world' }
I20190901-11:43:25.053(3)? 
I20190901-11:43:25.053(3)? Showing all collections...
I20190901-11:43:25.056(3)? test
I20190901-11:43:25.056(3)? 
I20190901-11:43:25.056(3)? Tests complete. Closing connection to MongoDB.
```

Note that your new `mongo-test.js` script is instanciated before Meteor reports that your app is running.

Note also the line `Collection 'test' not dropped: NamespaceNotFound`. This happens only the first time you run your Meteor app, because the collection `test` in the db `custom` does not yet exist. If you restart Meteor or make a change to the js file and save it, the `mongo-test.js` script will be run again, but this time you will see `Collection 'test' dropped`. And because the `test` collection is dropped and then recreated, there wil be only one `{ hello: "world" }` document, and its `_id` will be different.

```bash
I20190901-11:43:44.509(3)? *** mongo-test.js is being loaded ***
I20190901-11:43:44.509(3)? +++ MongoTest is being instanciated +++
I20190901-11:43:44.562(3)? --- Connected successfully to mongodb://localhost:27017 ---
=> Meteor server restarted
I20190901-11:43:44.685(3)? Collection 'test' dropped
I20190901-11:43:44.686(3)? 
I20190901-11:43:44.686(3)? Showing all documents in collection 'test'...
I20190901-11:43:44.686(3)? { _id: 5d6b84c0e32f476057931213, hello: 'world' }
I20190901-11:43:44.687(3)? 
I20190901-11:43:44.687(3)? Showing all collections...
I20190901-11:43:44.687(3)? test
I20190901-11:43:44.687(3)? 
I20190901-11:43:44.687(3)? Tests complete. Closing connection to MongoDB
```