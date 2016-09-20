# Fliplet Core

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