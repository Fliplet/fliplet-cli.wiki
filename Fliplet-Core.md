The `fliplet-core` package contains the following namespaces:

- [Environment](https://github.com/Fliplet/fliplet-cli/wiki/Fliplet-Core#environment)
- [User](#user)
- Studio
- API
- Widget
- Organizations
- App
- Apps
- Pages
- Navigator

---

## Environment

### Get an environment variable

These variables are usually available on components and providers: `development`, `preview`, `provider`, `platform`, `organizationId`, `appId`, `user`.


```js
var appId = Fliplet.Env.get('appId');
```

### Set an environment variable

```js
Fliplet.Env.set('appId', 2);
```

## User

### Get the user auth token

```js
var userAuthToken = Fliplet.User.getAuthToken();
```

### Set the user auth token

```js
Fliplet.User.setAuthToken('eu--abcdef');
```

### Set the user details

```js
Fliplet.User.setUserDetails({
  auth_token: 'eu--abc',
  id: 2,
  email: 'foo@example.org'
});
```

## Studio

### Forward an event to Fliplet Studio

```js
Fliplet.Studio.emit('foo', { bar: 1 });
```

## API

### Make an API request to the Fliplet APIs

```js
// Returns a promise
Fliplet.API.request({
  url: 'v1/user',
  method: 'PUT',
  data: { email: 'new@email.org' }
}).then(function onSuccess(response) {
  console.log(response);
});
```

## Widget

### Emit an event to the parent widget or Fliplet Studio

### Get the widget instance id

### Get the widget instance data

### Display a message in Fliplet Studio

### Toggle the save button

### Autosize

### Open a provider

### Attach an event on save request

### Save data

### Close the interface when done