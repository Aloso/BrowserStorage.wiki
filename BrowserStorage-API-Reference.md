<table><tr><td>
<h3>Table of Contents</h3>

* [BrowserStorage](#browserstorage)
  * [Normal version](#normal-version)
  * [Compression version](#compression-version)
* [BrowserStorage.get](#browserstorageget)
* [BrowserStorage.getOrDefault](#browserstoragegetordefault)
* [BrowserStorage.getOrElse](#browserstoragegetorelse)
* [BrowserStorage.forEach](#browserstorageforeach)
* [BrowserStorage.contains](#browserstoragecontains)
* [BrowserStorage.length](#browserstoragelength)
* [BrowserStorage.isEmpty](#browserstorageisempty)
* [BrowserStorage.set](#browserstorageset)
* [BrowserStorage.remove](#browserstorageremove)
* [BrowserStorage.clear](#browserstorageclear)
* [BrowserStorage.addListener](#browserstorageaddlistener)
* [BrowserStorage.removeListener](#browserstorageremovelistener)
* [BrowserStorage.addType](#browserstorageaddtype)

</td></tr></table>

## BrowserStorage

There are **two versions** of the function:

### Normal version
```javascript
BrowserStorage(label: string,
               deleteWhenBrowserCloses: boolean)
```
Returns a BrowserStorage object. It uses `localStorage`/`sessionStorage` to store values. If the browser doesn't support them, it uses cookies instead.

Arguments:
* `label` - this is the name of the `localStorage`/`sessionStorage`/cookie entry used by this BrowserStorage instance.
* `deleteWhenBrowserCloses` - **optional**. If `true`, `sessionStorage` or a session cookie is used. Otherwise, `localStorage` or a cookie with an expiration date 365 days in the future is used.

Returns: A `BrowserStorage` object

### Compression version
```javascript
BrowserStorage(label: string,
               deleteWhenBrowserCloses: boolean,
               compressor: function(string),
               decompressor: function(string))
```
Returns a BrowserStorage object with compression enabled. It uses `localStorage`/`sessionStorage` to store values. If the browser doesn't support them, it uses cookies instead.
  
Note that it is essential that `compressor(decompressor(str)) === str` has to be true for every `string`. Besides, it is desirable that the compressed string is shorter than the uncompressed string.

Note that compression is **disabled if cookies are used**. The reason is that in some browsers, cookies with non-latin characters don't work. Because that, `encodeURIComponent()` is performed on every string that is stored as a cookie. This usually cancels out the compression.
  
Arguments:
* `label` - see above.
* `deleteWhenBrowserCloses` - see above.
* `compressor` - a function that takes a string as argument and returns a string.
* `decompressor` - a function that takes a string as argument and returns a string.

Returns: A `BrowserStorage` object


## BrowserStorage.get
```javascript
BrowserStorage.get(key: string,
                   disableCache: boolean)
```
Arguments:
* `key` - the name of the variable to be returned
* `disableCache` - if true, the internal cache is updated.
    * default value: `false`

Returns: A stored value. If the value doesn't exist, `null` is returned.


## BrowserStorage.getOrDefault
```javascript
BrowserStorage.getOrDefault(key: string,
                            defaultVal: *,
                            disableCache: boolean)
```
Arguments:
* `key` - the name of the variable to be returned
* `defaultVal` - a default value
* `disableCache` - if true, the internal cache is updated.
    * default value: `false`

Returns: A stored value. If the value doesn't exist, `defaultVal` is returned


## BrowserStorage.getOrElse
```javascript
BrowserStorage.getOrElse(key: string,
                         callback: function(key),
                         disableCache: boolean)
```
Arguments:
* `key` - the name of the variable to be returned
* `callback` - a function
* `disableCache` - if true, the internal cache is updated.
    * default value: `false`

Returns: A stored value. If the value doesn't exist, `undefined` is returned and `callback` is called with `key` as its only argument.


## BrowserStorage.forEach
```javascript
BrowserStorage.forEach(callback: function(key, value),
                       disableCache: boolean)
```
Arguments:
* `callback` - this function is called once for each storage entry.
* `disableCache` - if true, the internal cache is updated.
    * default value: `false`

Returns: The BrowserStorage itself


## BrowserStorage.contains
```javascript
BrowserStorage.contains(key: string,
                        disableCache: boolean)
```
Arguments:
* `key` - the name of the variable to be looked up
* `disableCache` - if true, the internal cache is updated.
    * default value: `false`

Returns: `true` if the value exists, otherwise `false`


## BrowserStorage.length
```javascript
BrowserStorage.length(disableCache: boolean)
```
Arguments:
* `disableCache` - if true, the internal cache is updated.
    * default value: `false`

Returns: the number of entries in the storage


## BrowserStorage.isEmpty
```javascript
BrowserStorage.isEmpty(disableCache: boolean)
```
Arguments:
* `disableCache` - if true, the internal cache is updated.
    * default value: `false`

Returns: `true` if the storage is empty, otherwise `false`


## BrowserStorage.set
```javascript
BrowserStorage.set(key: string,
                   value: *)
```
Defines a value in the storage. The value can be accessed via the `key`. If the key already exists, it is overwritten.

This function triggers a BrowserStorage event in different browser tabs.

This function _always_ updates the cache to prevent data loss due to concurrent modifications.

Arguments:
* `key` - the name of the variable
* `value` - the value of the variable

Returns: The BrowserStorage itself


## BrowserStorage.remove
```javascript
BrowserStorage.remove(key: string)
```
Removes a value from the storage. If the key doesn't exist, nothing happens.

This function triggers a BrowserStorage event in different browser tabs.

This function _always_ updates the cache to prevent data loss due to concurrent modifications.

Arguments:
* `key` - the name of the variable

Returns: The BrowserStorage itself


## BrowserStorage.clear
```javascript
BrowserStorage.clear()
```
Removes all values from the storage by deleting the item/cookie altogether.

This function triggers a BrowserStorage event in different browser tabs.

Returns: The BrowserStorage itself


## BrowserStorage.addListener
```javascript
BrowserStorage.addListener(callback: function(event: StorageEvent))
```
Adds a function to the event listeners that are called when the storage is modified in a different browser tab.

If the cookie fallback is used, event listeners are called with a delay of up to 500 msec. and without an `Event` object.

Arguments:
* `callback` - this function is called every time the storage is modified from a different browser tab.

Returns: The BrowserStorage itself


## BrowserStorage.removeListener
```javascript
BrowserStorage.removeListener(callback: function(event: StorageEvent))
```
Removes a function from the event listeners that are called when the storage is modified in a different browser tab. If it isn't part of the list, nothing happens.

Arguments:
* `callback` - this function is **no longer** called every time the storage is modified from a different browser tab.

Returns: The BrowserStorage itself


## BrowserStorage.addType
```javascript
BrowserStorage.addType(identifier: int,
                       type: Function,
                       serialize: function(T): string,
                       deserialize: function(string): T)
```
Enable type `T` to be (de)serialized by this storage object.

Arguments:
* `identifier` - a unique integer >= 50.  If you change the string representation of the type, you should also change this number to avoid conflicts.
* `type` - the constructor function of the type. A storage object can **not** store different types with the same name.
* `serialize` - a function that returns the string representation of the object.
* `deserialize` - a function that returns the original object when given its string representation

Returns: The BrowserStorage itself