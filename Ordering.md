Simple and complex ordering can be accomplished by the `order` method or by an `Express request` passed to the `paginate` method. Either way an array of order configurations must be created.

---

#### Order configuration

* `OrderConfig` [`Object[]`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - Array of order configurations
  * `field` [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - field name
  * [`direction="asc"`] [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - The direction to order the field `asc` or `desc`

---

#### As a query string parameter

```
?order=<column>[.<direction>][, ...]
```

---

#### Example

Query String

```
?order=lastname,name.desc
```

Translates to Order configuration

```
[
    {
        field: 'lastname'
        direction: 'asc'
    },
    {
        field: 'name'
        direction: 'desc' 
    }
]
```

