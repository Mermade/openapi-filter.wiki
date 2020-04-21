# Overrides Example

-o --overrides allows for flags like: x-override-description, which will override siblings with the name after the override defined.

For example ( using -o x-override- ) :

```yaml
openapi: 3.0.0
info:
  title: API
  version: 1.0.0
  description: This is our API
  x-override-description: This is our secret API
```

Turns into:

```yaml
openapi: 3.0.0
info:
  title: API
  version: 1.0.0
  description: This is our secret API
  x-override-description: This is our secret API
```

Justification: Sometimes we have private things like enum options. This lets us do things like:

```yaml
name: options
type: string
enum:
  - A
  - B
x-internal-enum:
  - A
  - B
  - C
```
