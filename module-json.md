# `module json`

JSON serialization.

```zinnia
import json
```

## `jsonify(value)`

Returns `value` encoded as a JSON string.

| Zinnia value | JSON |
| --- | --- |
| `None` | `null` |
| `True`, `False` | `true`, `false` |
| `Int`, `Float` | a number |
| `String`, `IString` | a string, with `"`, `\`, newlines, carriage returns and tabs escaped |
| `Array`, `Tuple` | an array |
| `struct.Map` | an object, with `str()` of each key |
| any other object | an object of its declared fields |

```zinnia
class Point {
  new(field x, field y) {}
}

io.println(json.jsonify({'name': 'origin', 'at': Point(0, 0), 'tags': [1, True, None]}))
; {"name":"origin","at":{"x":0,"y":0},"tags":[1,true,null]}
```

Parsing JSON is not supported yet.
