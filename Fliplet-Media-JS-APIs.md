The `fliplet-media` package contains the following namespaces:

- [Folders](#folders)
- [Files](#files)

---

## Folders

### Get the list of folders belonging to an organization or an app

```js
// By default, belonging to the current app. If not set, to the current organization
Fliplet.Media.Folders().then(function (folders) {});

// Belonging to an organization
Fliplet.Media.Folders({ organizationId: 1 }).then(function (folders) {});

// Belonging to an app
Fliplet.Media.Folders({ appid: 1 }).then(function (folders) {});
```