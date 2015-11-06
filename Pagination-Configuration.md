## Pagination Configuration
---
`bookshelf-pagemaker` allows you to completely customize your pagination output, pagination configurations are customizable.

* [`Format`](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/Pagination-Configuration#format)
* [`Usage`](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/Pagination-Configuration#usage)
* [`Paged Example`](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/Pagination-Configuration#default-paged-example)
* [`Datatables Example`](https://github.com/bhoriuchi/bookshelf-pagemaker/wiki/Pagination-Configuration#datatables-example)

---

## Usage
A custom pagination configuration can be passed as the second argument to the main `bookshelf-pagemaker` function. Alternately one of the supported paginations (`paged`, `offset`, or `datatables`) can be specified using the name as a string

```js
// define a custom pagination configuration
var custom = {
    ...
};

pm(MyModel, custom).forge()
.paginate()
.end()
.then(function(page) {
    // code to display the page
});
```

## Format

* `usePages` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if pages or limit/offset will be used
* `input` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash of input configurations. These configurations determine how received data is processed
  * `search` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing search configuration
    * `param` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter name to look for
    * `fields` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing search field configuration
      * `value` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for the search value
      * `regex` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for the regex value
  * `order` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing order configuration
    * `param` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter name to look for
    * `defaultDirection` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Direction to default order to (`asc` or `desc`)
    * `fields` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing search field configuration
      * `column` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for the column name
      * `direction` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for the search direction
  * `columns` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing column configuration
    * `param` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter name to look for
    * `fields` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing search field configuration
      * `data` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for the column data
      * `name` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for the column name
      * `searchable` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for the searchable name
      * `orderable` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for the orderable name
* `fields` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing pagination output field configurations
  * `start` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing start output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `param` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for offset
    * `defaultValue` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Default value to use
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
  * `length` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing length output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `param` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for page size
    * `defaultValue` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Default value to use
    * `maximum` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Maximum allowed records per page
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
  * `recordsTotal` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing recordsTotal output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
  * `recordsFiltered` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing recordsFiltered output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
  * `data` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing data output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
  * `error` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing error output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
  * `pagesTotal` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing pagesTotal output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
  * `pagesFiltered` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing recordsTotal output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
  * `currentPage` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing currentPage output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
    * `param` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for page
    * `defaultValue` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Default value to use
  * `previous` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing previous output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
  * `next` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing next output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
* `rows` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing optional row output configuration. Each row will have fields added. This is mainly for `datatables`
  * `rowId` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing rowId output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `get` [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) - Function that takes the model and current record as its inputs and returns a value to use as output
  * `rowClass` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing rowClass output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `get` [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) - Function that takes the model and current record as its inputs and returns a value to use as output
  * `rowData` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing rowData output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `get` [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) - Function that takes the model and current record as its inputs and returns a value to use as output
  * `rowAttr` [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) - Hash containing rowAttr output configuration
    * `show` [`Boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) - determines if the field will be shown
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `get` [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) - Function that takes the model and current record as its inputs and returns a value to use as output
* `transforms` [`Object[]`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Optional array of input values to transform and display
    * `displayName` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Name used to display the field
    * `displayOrder` [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) - Order to show the field
    * `param` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - Query string parameter for the transform
    * `transform` [`Function`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) - Function that takes the input value as its inputs and returns a value to use as output

---

### Default Paged example

```js
{
  usePages:true,
  input:{
    search:{
      param:'search',
      fields:{
        value:'value',
        regex:'regex'
      }
    },
    order:{
      param:'order',
      defaultDirection:'asc',
      fields:{
        column:'column',
        direction:'dir'
      }
    },
    columns:{
      param:'columns',
      fields:{
        data:'data',
        name:'name',
        searchable:'searchable',
        orderable:'orderable'
      }
    }
  },
  fields:{
    start:{
      show:false,
      displayName:'start',
      param:'start',
      defaultValue:0
    },
    length:{
      show:true,
      displayName:'limit',
      param:'limit',
      defaultValue:10,
      maximum:50,
      displayOrder:3
    },
    recordsTotal:{
      show:false,
      displayName:'recordsTotal'
    },
    recordsFiltered:{
      show:false,
      displayName:'recordsFiltered'
    },
    data:{
      show:true,
      displayName:'resources',
      displayOrder:6
    },
    error:{
      show:false,
      displayName:'error'
    },
    pagesTotal:{
      show:true,
      displayName:'pagesTotal',
      displayOrder:4
    },
    pagesFiltered:{
      show:true,
      displayName:'pagesFiltered',
      displayOrder:5
    },
    currentPage:{
      show:true,
      displayName:'current',
      param:'page',
      defaultValue:1,
      displayOrder:1
    },
    previous:{
      show:true,
      displayName:'previous',
      displayOrder:0
    },
    next:{
      show:true,
      displayName:'next',
      displayOrder:2
    }
  }
}
```
---

### Datatables example

```js
{
  usePages:false,
  input:{
    search:{
      param:'search',
      fields:{
        value:'value',
        regex:'regex'
      }
    },
    order:{
      param:'order',
      defaultDirection:'asc',
      fields:{
        column:'column',
        direction:'dir'
      }
    },
    columns:{
      param:'columns',
      fields:{
        data:'data',
        name:'name',
        searchable:'searchable',
        orderable:'orderable'
      }
    }
  },
  fields:{
    start:{
      show:false,
      displayName:'start',
      param:'start',
      defaultValue:0
    },
    length:{
      show:false,
      displayName:'length',
      param:'length',
      defaultValue:10,
      maximum:50
    },
    recordsTotal:{
      show:true,
      displayName:'recordsTotal',
      displayOrder:1
    },
    recordsFiltered:{
      show:true,
      displayName:'recordsFiltered',
      displayOrder:2
    },
    data:{
      show:true,
      displayName:'data',
      displayOrder:3
    },
    error:{
      show:true,
      displayName:'error'
    },
    pagesTotal:{
      show:false,
      displayName:'pagesTotal'
    },
    pagesFiltered:{
      show:false,
      displayName:'pagesFiltered'
    },
    currentPage:{
      show:false,
      displayName:'currentPage',
      param:'page',
      defaultValue:1
    },
    previous:{
      show:false,
      displayName:'previous'
    },
    next:{
      show:false,
      displayName:'next'
    }
  },
  rows:{
    rowId:{
      show:true,
      displayName:'DT_RowId',
      get:function(model, record) {
        if (model.idAttribute && record.hasOwnProperty(model.idAttribute)) {
          return record[model.idAttribute];
        }
        return null;
      }
    },
    rowClass:{
      show:true,
      displayName:'DT_RowClass',
      get:function(model, record) {
        if (typeof (model._rowClass) === 'function') {
          return model._rowClass(model, record);
        }
        return null;
      }
    },
    rowData:{
      show:true,
      displayName:'DT_RowData',
      get:function(model, record) {
        if (typeof (model._rowData) === 'function') {
          return model._rowData(model, record);
        }
        return null;
      }
    },
    rowAttr:{
      show:true,
      displayName:'DT_RowAttr',
      get:function(model, record) {
        if (typeof (model._rowAttr) === 'function') {
          return model._rowAttr(model, record);
        }
        return null;
      }
    }
  },
  transforms:[
    {
      displayName:'draw',
      displayOrder:0,
      param:'draw',
      transform:function(value) {
        return !isNaN(value) ? parseInt(value, 10) : 1;
      }
    }
  ],
}
```