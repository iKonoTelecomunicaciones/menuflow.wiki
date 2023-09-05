## Switch

A switch type node allows validating the content of a jinja variable,
and from the result to transit to another node.

Content:

```yaml
- id: switch-1
  type: switch
  validation: '{{ opt }}'
  validation_attempts: 3
  cases:
  - id: 1
    o_connection: m1
  - id: 2
    o_connection: m2
  - id: default
    o_connection: m3
  - id: attempt_exceeded
    o_connection: m4
```