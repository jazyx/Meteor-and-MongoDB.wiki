Create new Meteor app. In a Terminal window:

**`meteor create --react mongo && cd mongo`**

From https://mongodb.github.io/node-mongodb-native/

**`install mongodb --save`**

Edit `mongo/server/main.js`. Add some code to the `Meteor.startup` call:
```
Meteor.startup(() => {
  // ... existing code for Links collection ... //

  // From https://mongodb.github.io/node-mongodb-native/3.3/quick-start/quick-start/
```
**`  const MongoClient = require('mongodb').MongoClient;`**

**`  const assert = require('assert');`**

**`  // Connection URL`**

**`  const url = 'mongodb://localhost:3001'; // port used internally by meteor mongo`**

**`  // Database Name`**

**`  const dbName = 'myproject';`**

**`  // Create a new MongoClient`**

**`  const client = new MongoClient(url);`**

**`  // Use connect method to connect to the Server`**

**`  client.connect(function(err) {`**

**`    assert.equal(null, err);`**

**`    console.log("Connected successfully to server");`**

**`    const db = client.db(dbName);`**

**`    client.close();`**

**`  });`**
});
```
In a Terminal window:
**`$ meteor`**
```diff
[[[[[ ~/Repos/Meteor/mongo ]]]]]              

=> Started proxy.                             
=> Started MongoDB.                           
```
**`W20190831-17:09:34.030(3)? (STDERR) (node:11330) DeprecationWarning: current URL string parser is deprecated,`**

**`and will be removed in a future version. To use the new parser, pass option { useNewUrlParser: true } to`**

**`MongoClient.connect.`**

**`W20190831-17:09:34.055(3)? (STDERR) (node:11330) DeprecationWarning: current Server Discovery and Monitoring`**

**`engine is deprecated, and will be removed in a future version. To use the new Server Discover and Monitoring`**

**`engine, pass option { useUnifiedTopology: true } to the MongoClient constructor.`**

**`I20190831-17:09:34.065(3)? Connected successfully to server`**

```
=> Started your app.

=> App running at: http://localhost:3000/
```