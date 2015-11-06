Searching has been added to `bookshelf-pagemaker` to support `datatables`. Either a query string passed as an `Express Request` to `paginate` or a search object passed to `search` must be used.

--

#### Search object

* `SearchObject` [`Object[]`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Array of search objects
  * [`field="_all"`] [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - If omitted, the field will be set to `_all` which will search all fields
  * [`type="basic"`] [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - `basic` or `regex` search
  * `search` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - search value