# BrowserStorage WIKI

## API Reference

### BrowserStorage

There are **two versions** of the function:

* Normal version:
  ```javascript
  BrowserStorage(label: string,
                 deleteWhenBrowserCloses: boolean)
  ```
  Returns a BrowserStorage object. It uses `localStorage`/`sessionStorage` to store values. If the browser doesn't support them, it uses cookies instead.

  Arguments:
  * `label` - this is the name of the `localStorage`/`sessionStorage`/cookie entry used by this BrowserStorage instance.
  * `deleteWhenBrowserCloses` - **optional**. If `true`, `sessionStorage` or a session cookie is used. Otherwise, `localStorage` or a cookie with an expiration date 365 days in the future is used.

* Compression mode:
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

