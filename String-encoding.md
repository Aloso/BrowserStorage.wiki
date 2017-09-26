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