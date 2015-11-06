In addition to custom methods, `bookshelf-pagemaker` also adds some custom attributes to the model for storing data between chained method calls that will ultimately be used by the `paginate` and `end` functions to output a page. For general use you will not need to access these attributes. In case you do, they are documented here.

* `Model`
  * `Extended Model`
    * `_model` - A clean copy of the model that will be used to get row count
    * `_pagination` - The pagination configuration object
    * `_pagination_var` - Hash of runtime variables used for pagination
      * `results` - Results of the previous method chain
      * `req` - Express request
      * `limit` - Limit to use
      * `offset` - Offset to use
      * `fields` - Fields to display
      * `order` - Order object
      * `search` - Search object