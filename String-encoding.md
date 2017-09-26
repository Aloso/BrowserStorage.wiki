## Serializing objects

`localStorage`, `sessionStorage` and cookies have something in common: They can only store strings. So, to store other data, we need two functions for every data type we want to store: One function that **serializes** it (converts it to a string) and one that **deserializes** it (converts a string back to its original data type). This approach makes it theoretically possible to extend BrowserStorage with better data type support.

There is only one problem: When we get a string and want to deserialize it, how do we know what data type it is supposed to be?

For this, BrowserStorage prepends every serialized string with one unique, identifying character. The best choice for these characters are ASCII characters, especially numbers and letters from the english alphabet, to save space in cookie strings. `%` is a bad choice (you will understand this when you read on).

For example, booleans are stored as `"true"` and `"false"`. If the unique character for booleans is `"b"`, `true` becomes `"btrue"` and `false` becomes `"bfalse"`.

Currently, the following types can be (de)serialized:

* `String`
* `Number`
* `Boolean`
* `Object` (using `JSON.parse()` and `JSON.stringify()`)
* `Date` (by converting it to a UNIX timestamp)
* `undefined`
* `null` (technically, it's not a type)

`obj.constructor` is used to find out the type of a value. Before that, we have to check if `obj` is `null` or `undefined`, because these values do not have a `constructor`.

## Storing strings

Every BrowserStorage object uses only ONE `localStorage`/`sessionStorage` item or cookie. This has many advantages:

* If BrowserStorage uses cookies, all values have the same expiration date, so you can be sure that the data is always in a valid state.
* All values are merged to one string which is much harder to manipulate for the end user.
* Compressing one long string usually results in better compression rates than compressing many short strings.

Now let's see how the strings are merged together:

One item consists of a key and a value. These are merged together with `%b` in between. Then, all items are merged together with `%a` in between. Percent characters in keys and values are escaped with `%p`.

Example:

<table>
  <tr><th>Key</th><th>Value</th></tr>
  <tr><td>foo</td><td>bar</td></tr>
  <tr><td>sale</td><td>50% off!</td></tr>
  <tr><td>%test</td><td>%p</td></tr>
</table>

These items are encoded to the string `foo%bbar%asale%b50%p off!%a%ptest%b%pp`.

If the string is stored as a cookie, `encodeURIComponent()` is performed on the string afterwards.

If the string is _not_ stored as a cookie and compression is enabled, the string is compressed afterwards.