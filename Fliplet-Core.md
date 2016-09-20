The `fliplet-core` package contains the following namespaces:

- Env
- User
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


```
var appId = Fliplet.Env.get('appId');
```

### Set an environment variable

```
Fliplet.Env.set('appId', 2);
```

## User

### Get the user auth token

```
var userAuthToken = Fliplet.User.getAuthToken();
```

### Set the user auth token

```
Fliplet.User.setAuthToken('eu--abcdef');
```

### Set the user details

```javascript
Fliplet.User.setUserDetails({
  auth_token: 'eu--abc',
  id: 2,
  email: 'foo@example.org'
});
```

## Studio

### Forward an event to Fliplet Studio

```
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

});