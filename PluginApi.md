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

### Documents API

### Users API

### Collections API

### Local storage

## Misc functions

## Use cases