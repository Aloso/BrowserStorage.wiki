`localStorage` and `sessionStorage` are limited to 5 megabytes of data. However, there are situations when you might want to store **more** information. With BrowserStorage, this is not only possible, but very simple!

BrowserStorage merges all values together and stores them as one item, so we don't have to compress many small strings. And since javascript strings are always UTF-16, they have a lot of redundancy and therefore a big potential for compression.

I found a library that fits the needs for this task: It is [lz-string](https://github.com/pieroxy/lz-string) by pieroxy. I highly recommend using this library because it is quite small, has good performance and offers decent compression rates.

Now let's see how it is used:

```javascript
var storage = BrowserStorage("myValues", false, LZString.compress, LZString.decompress);
```

In order to use this, we have to include the right BrowserStorage version and lz-string:

```html
<script type="text/javascript" src="browserStorageCompression.js"></script>
<script type="text/javascript" src="lz-string by pieroxy.min.js"></script>
```

Notes:

* Compression is **disabled in cookie mode**. Reason: strings that are saved as cookie are encoded with `encodeURIComponent` to prevent errors due to character encoding. However, this cancels out the compression.
* In compression mode, BrowserStorage can **detect whether or not an already existing storage item is compressed** or not. This makes it possible to switch to compression mode while preserving existing data. However, this feature is disabled when BrowserStorage is used with a compression library other than LZString.