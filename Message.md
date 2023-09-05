## Message

A message node allows a message to be sent,
these messages can be formatted using jinja variables.

Content:

```yaml
- id: m1
  type: message
  message_type: "m.text | m.notice"
  text: "Hello World!"
  o_connection: m2
```