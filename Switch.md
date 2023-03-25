## Switch

A switch type node allows to validate the content of a jinja variable,
and from the result to transit to another node.

content:

```
- id: switch-1
  type: switch
  validation: '{{ opt }}'
  cases:
  - id: 1
    o_connection: m1
  - id: 2
    o_connection: m2
  - id: default
    o_connection: m3
```