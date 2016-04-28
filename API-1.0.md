`bookshelf-pagemaker` is itself a function that takes as input a `bookshelf.js` model and optional `pagination configuration` and returns an extended model complete with pagination methods. Each method can be chained along with standard `bookshelf.js` methods. `paginate` should be called instead of `fetch` in the method chain and `end` should be called after pagination to return a promise containing the paginated output.

---

* [`pm`(`model`, [`pagination`] )](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/API-1.0#pmmodel-pagination-)
  * [`pm.paginate`( [`options`] )](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/API-1.0#pmpaginate-options-)
  * [`pm.end`( [`options`] )](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/API-1.0#pmend-options-)
  * [`pm.fields`( `fields` )](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/API-1.0#pmfields-fields-)
  * [`pm.href`( `uri` )](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/API-1.0#pmhref-uri-)
  * [`pm.limit`( `limit` )](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/API-1.0#pmlimit-limit-)
  * [`pm.offset`( `offset` )](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/API-1.0#pmoffset-offset-)
  * [`pm.order`( `order` )](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/API-1.0#pmorder-order-)
  * [`pm.search`( `search` )](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/API-1.0#pmsearch-search-)

---
<br>

#### `pm`(`model`, [`pagination`] )
Extends a user defined model with additional methods

&nbsp;&nbsp;**Parameters**

* `model` [`bookshelf.js model`](http://bookshelfjs.org/#Model) - A user defined model to add pagination methods to
* [`pagination="paged"`] [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) &#124; [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - The name of a supported pagination or a custom pagination object

&nbsp;&nbsp;**Returns** [`bookshelf.js model`](http://bookshelfjs.org/#Model) - An extended model

---

#### `pm.paginate`( [`options`] )
Performs all queries and returns the results in a paginated format

&nbsp;&nbsp;**Parameters**

* [`options`] [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - A hash of properties.
  * [`request={}`] [`Express Request`](http://expressjs.com/api.html#req) - Request from express or equivalent (i.e. [`restify`](http://restify.com/)) **NOTE** this only needs to be in the form of an express request. It can be a regular javascript object and defaults to `{}`
  * [`path`] [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Path to use when displaying URLs for the resource. This is useful if you have routes named differently than their corresponding tables.
  * [`useQuery`] **DEPRECATING** [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Use `request.query` instead of `request.params`. This option is being deprecated. By default pagemaker will use request.query. If you need to use a different request field use the `queryField` option
  * [`queryField`] [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - field in the request object to use for query values. Can be in dot notation.
  * [`withRelated`] [`String[]`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Array of bookshelf relations to load
  * [`require=false`] [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Rejects promise if true and no records returned
  * [`transacting`] [`Transaction`](http://bookshelfjs.org/#Bookshelf-instance-transaction) - Transaction to use
  * [`shallow=false`] [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Exclude relations
  * [`omitPivot=false`] [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Exclude pivot values

&nbsp;&nbsp;**Returns** [`bookshelf.js model`](http://bookshelfjs.org/#Model) - An extended model

---

#### `pm.end`( [`options`] )
Completes a pagination and returns a promise containing the paginated results

&nbsp;&nbsp;**Parameters**

* [`options`] [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - A hash of properties.
  * [`returnModel=false`] [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - Returns the bookshelf model instead of the results. Used for debugging or potentially chaining more methods.


&nbsp;&nbsp;**Returns** [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) - A promise that resolves to the paginated results

---

#### `pm.fields`( `fields` )
Removes or keeps the specified fields. Supports using dot notation and !notation

&nbsp;&nbsp;**Parameters**

* `fields` [`String[]`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Array of fields to keep or exclude if using ! notation

&nbsp;&nbsp;**Returns** [`bookshelf.js model`](http://bookshelfjs.org/#Model) - An extended model

---

#### `pm.href`( `uri` )
Adds a base URI to the current, next, and previous pages

&nbsp;&nbsp;**Parameters**

* `uri` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Base URI to add

&nbsp;&nbsp;**Returns** [`bookshelf.js model`](http://bookshelfjs.org/#Model) - An extended model

---

#### `pm.limit`( `limit` )
Sets maximum number of records per page

&nbsp;&nbsp;**Parameters**

* `limit` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Number of records per page

&nbsp;&nbsp;**Returns** [`bookshelf.js model`](http://bookshelfjs.org/#Model) - An extended model

---

#### `pm.offset`( `offset` )
Sets the offset to start at

&nbsp;&nbsp;**Parameters**

* `offset` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Offset to start at

&nbsp;&nbsp;**Returns** [`bookshelf.js model`](http://bookshelfjs.org/#Model) - An extended model

---

#### `pm.order`( `order` )
Orders columns

&nbsp;&nbsp;**Parameters**

* `order` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) &#124; [`Object[]`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Order string or and array of order objects

&nbsp;&nbsp;**Returns** [`bookshelf.js model`](http://bookshelfjs.org/#Model) - An extended model

---

#### `pm.search`( `search` )
Orders columns

&nbsp;&nbsp;**Parameters**

* `search` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) &#124; [`Object[]`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Search string or and array of Search objects

&nbsp;&nbsp;**Returns** [`bookshelf.js model`](http://bookshelfjs.org/#Model) - An extended model

---

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>