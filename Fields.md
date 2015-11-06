The `fields` method can be used to refine the fields to display. The method takes an array of fields that can be in dot notation and !notation. Fields in !notation will be the only fields excluded while fields without a ! prefix will be the only fields included

#### Basic Example
In the following example `id` and `name` will be the only fields returned in each record
```js
pm(MyModel).forge()
.fields([`id`, `name`])
.paginate()
.end()
```

#### Not Example
In the following example all fields **except** `id` will be returned in each record
```js
pm(MyModel).forge()
.fields([`!id`])
.paginate()
.end()
```

#### Dot Example
In the following example `id` and `group.id` will be returned from the model and a related model
```js
pm(MyModel).forge()
.fields([`id`, `group.id`])
.paginate({
    withRelated: ['group']
})
.end()
```
