Searching has been added to `bookshelf-pagemaker` to support `datatables`. Either a query string passed as an `Express Request` to `paginate` or a search object passed to `search` must be used.

--

#### Search object

* `SearchObject` - Array of search objects
  * [`field="_all"`] - If omitted, the field will be set to `_all` which will search all fields
  * [`type="basic"`] - `basic` or `regex` search
  * search - search value