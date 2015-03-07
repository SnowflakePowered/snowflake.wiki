Whenever accessing `snowflake`, you should wait until the object is available before accessing it. An easy way to do that is with this following Promise.

```javascript
function(callback) {
    var promise;
    promise = Promise.defer();
    window.setTimeout(function() {
        if (window.snowflake === undefined) {
            window.setTimeout(arguments.callee, 25);
        } else {
            promise.resolve(callback) //resolves the promise with any object that you've passed to the function.
        }
    }, 25);
    return promise.promise;
}
```

You are then able to access snowflake like so

```javascript
var data;
(function(callback) {
    var promise;
    promise = Promise.defer();
    window.setTimeout(function() {
        if (window.snowflake === undefined) {
            window.setTimeout(arguments.callee, 25);
        } else {
            promise.resolve(callback) //resolves the promise with any object that you've passed to the function.
        }
    }, 25);
    return promise.promise;
})(data).then(function(data) {
   snowflake.doSomethingWith(data);
});
```


