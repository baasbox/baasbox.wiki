Baasbox offers a javascript extension api.

You can implement scripts to expose custom endpoints that interact with standard BaasBox functionalities.

### Hello world
You can create a sample script posting it's content at the endpoint `/admin/plugin` with a json body:
```json
{"code": "...the code of your script",
 "name": "sample.script"}
```
A script like the following will expose a new endpoint that accepts `GET` http method at `/plugin/sample.script` that always returns a json response with "Hello World" content.

```javascript
http().get(function(request){
  return {status: 200, content: 'Hello World!'};
});
```

### API

BaasBox exposes some server apis to custom scripts, that enables you to interact with other functionalities. Some of the apis are equivalent to the rest endpoints, but you can do more with scripts.

### Database API

Apis that allow you to interact with the server database.

#### Handling collections
You can create,drop or check for the existence of a specific collection through the `Box.DB` api.

```javascript
// create a new collection named 'name'
var success = Box.DB.createCollection('name'); 
// drop an existing collection named 'name'
var success = Box.DB.dropCollection('name');
// create a collection named 'name' if it does not exists yet:
var success = Box.DB.ensureCollection('name');
// returns true if the collection 'name' exists'
var exists = Box.DB.existsCollection('name');
```

#### Transactions

Is it possible to execute multiple statement against the database in a transaction:

These are the pretty self explanatory apis.
```javascript
Box.DB.beginTransaction();
var insideTransactionBlock = Box.DB.isInTransaction();
Box.DB.commit();
Box.DB.rollback();
```
Or you can wrap a transactional code block in a function:
```javascript
var result = Box.DB.runInTransaction(function(ABORT){
  // code to execute transactionally
  return ABORT; //return ABORT or throw an exception to rollback your transaction or any other value to commit. 
});
```

#### Admin

Some apis like creating collections or dropping them require you to be an administrator.
But you may want to expose endpoints which do something that is normally not available to other roles.
For such cases a special api is exposed:

```javascript
var result = Box.runAsAdmin(function(){
 // inside this block of code you are an administrator
 var isTrue =Box.isAdmin();
 return 2;
});
```
### Documents API
### Users API
### Local storage
## Misc functions

You may need to log informations about your running script. You can see those logs directly in the console.
To log something from your script you can use:
```javascript
Box.log('my message');
```

## Use cases