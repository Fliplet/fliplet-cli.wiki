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

Once you get a connection, you can use the following methods to find, insert, update and delete data:

#### Select records from a data source

```js
connection.find({
  where: { name: 'John' }
}).then(function (records) {

});
```