The `fliplet-communicate` package contains the following namespaces:

- [Communicate](#communicate)

---

## Communicate

### Send an email

```js
const options = {
  to: [{
    email: "john@example.org",
    name: "John",
    type: "to"
  }],
  html: "<p>Example HTML content</p>",
  subject: "example subject"
};

Fliplet.Communicate.sendEmail(options);
```