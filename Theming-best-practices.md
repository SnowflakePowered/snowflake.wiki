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

When accessing an object, you can either use CoffeeScript-style _this passing, fat arrows if ES6 is available, or assigning the object to the snowflake global. When doing so, please ensure that the object can **only be accessible through indexers.**

In order to do such, it is recommended to prefix the variable name with `~__`.

In `paper-snowflake-platform-selector`, we see usage of this to add a global reference to the scope so it is accessible inside a promise callback:

```javascript
snowflake['~__platform_selector'] = _this;
snowflake.getPlatformsArray().then(function(data) {
    snowflake['~__platform_selector'].platforms = data;
    return delete snowflake['~__platform_selector']; //delete the reference after you are finished
});
```