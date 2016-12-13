The `fliplet-media` package contains the following namespaces:

- [Folders](#folders)
- [Files](#files)

---

## Folders

### Get the list of folders belonging to an organization or an app

```js
// By default, belonging to the current app.
// If not set, to the current organization
Fliplet.Media.Folders().then(function (folders) {});

// Belonging to an organization
Fliplet.Media.Folders({ organizationId: 1 }).then(function (folders) {});

// Belonging to an app
Fliplet.Media.Folders({ appid: 1 }).then(function (folders) {});
```

### Create a new folder

```js
// Create a folder belonging to the current app
Fliplet.Media.Folders.create({ name: 'foo' }).then(function (folder) { });
```

### Delete a folder

```js
// Delete a folder given its id
Fliplet.Media.Folders.delete(1).then(function onComplete() { });
```

## Files

### Upload one or more files

Files can be added using the standard HTML APIs for [FormData](https://developer.mozilla.org/en/docs/Web/API/FormData).

```js
Fliplet.Media.Files.upload({
  data: FormData,
  folderId: 1 // optional folderId
}).then(function (files) {

});
```

### Delete a file

```js
// Delete a file given its id
Fliplet.Media.Files.delete(2).then(function onComplete() { });
```

### Get images to offline cache
Size options see [GM Resize docs](http://aheckmann.github.io/gm/docs.html#resize) 
```js
Fliplet.Media.Files.getCachedImages({
  folderId: 456,
  files: ['John.jpg', 'Alice.jpg'],
  size: '80x80>',
  onProgress: function onProgress (fileName, data) {
    /*
    fileName = “John.jpg”
    data = { url: “//local/path/to/file/for/john” }
    */

    // this is the best place to update the src of your img tags
    // since the function will be called every time an image has been
    // downloaded to the device storage
  }
}).then(function onFinish (images) {
  /*
  images {
    "John.jpg": {
      url: "//local/path/to/file/for/john"
    },
    "Alice.jpg": {
      url: "//local/path/to/file/for/alice"
    }
  }
  */
})

```