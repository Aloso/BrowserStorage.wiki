Storage events are quite different from other types of events: They are triggered whenever a value in `localStorage` or `sessionStorage` is set, modified or deleted. However, they are NOT triggered in the browser tab in which the modification was made.

To use storage events with BrowserStorage, use the functions `addListener(callback)` and `removeListener(callback)`:

```javascript
myStorage.addListener(function() {
    updateMyView();
});
```

With this, you can make sure that changes immediately appear in all browser tabs that use the same storage object.

Now, what about cookies? Cookies don't trigger events. If BrowserStorage is in cookie mode, it checks every half second if there are changes. If there are, it calls the registered event listeners. Up to half a second of delay is usually not a problem.

But if it is important that the website is always completely up to date, **there's a catch**: BrowserStorage **caches** values so it doesn't have to parse and deserialize the data too often. This means, if BrowserStorage is in cookie mode and the cookie containing the storage is changed in a different tab, **the cache becomes outdated** for up to 500 milliseconds. This means that the following functions return the WRONG RESULT:

* `get(key)`
* `getOrDefault(key, defaultVal)`
* `getOrElse(key, callback)`
* `forEach(callback)`
* `contains(key)`
* `isEmpty(key)`
* `length()`

If this is an issue, all of these functions offer an additional, optional argument `disableCache`. If set to `true`, the cache is updated before a value is retrieved:

```javascript
// this value is definitely up to date!
var importantVal = storage.getOrDefault("foo", defaultVal, true);
```

With this, you can ensure shorter reaction times:

```javascript
setInterval(function() {
  // update cache, discard result of the function
  storage.contains("", true);
}, 50);
```

Note that if you do that, you don't receive most of the storage events. A better approach would be:

```javascript
setInterval(function() {
  storage.contains("", true);
  updateMyView(); // if there were changes, display them on the website
}, 50);
```