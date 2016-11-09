The `fliplet-datasources` package contains the following namespaces:

- [Data Sources](#data-sources)

---

## Data Sources

### Get the list of data sources for the current organization

```js
Fliplet.DataSources.get().then(function (dataSources) {});
```

### Create a new data source

```js
Fliplet.DataSources.create({
  name: 'foo',
  organizationId: 1 // optional
}).then(function (dataSource) {

});
```

### Connect to a data source, given its ID

```js
Fliplet.DataSources.connect(1).then(function (connection) {
  // check below for usages of the connection
});
```

Once you get a connection, you can use the following methods to find, insert, update and delete data.

### Select records from a data source

```js
connection.find({
  where: { name: 'John' }
}).then(function (records) {

});
```

### Find a record by its ID

```js
connection.findById(1).then(function (record) {

});
```

### Replace the contents of the data source with new records

```js
connection.replaceWith([
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob', email: 'bob@example.org' },
]).then(function onComplete() {

});
```

### Insert a single record into the data source

```js
connection.insert({
  id: 3,
  name: 'Bill'
});
```

You can also pass a `FormData` object to upload files using a multipart request.

### Update a record

```js
connection.update(3, {
  name: 'Bill'
});
```

### Import a file into the data sources

```js
connection.import(FormData).then(function onSuccess() {});
```

### Remove a record by its ID

```js
connection.removeById(1).then(function onRemove() {});
```