# Standard Library

Several libraries containing useful macros are included with YAML Macros.

## arguments

The `arguments` library contains macros to access arguments passed to the engine, as well as control structures and utility functions that make use of arguments.

### `!argument(name, default=None)`

Retrieves the named argument and returns its value. If there is no argument by that name, returns `default`.

Examples:

```yaml
- !argument foo
- !argument [ foo, 42 ]
- !argument { name: foo, default: 42 }
```

### `!format(string, bindings=*)`

Performs Python's `string.format` replacement with `string` as the template and `bindings` as the arguments. If `bindings` is omitted, the current arguments are used.

### `!if(condition, then, else=None)`

Evaluates `condition`, then returns `then` if `condition` is truthy or `else` if `condition` is falsy.

### `!foreach(collection, value, *, as=None)`

For each item in `collection`, evaluate `value` with that item in the arguments. Returns an array of the results.

The name of the bound arguments is determined by `as`:

- If `as` is omitted, the item's value is bound to the argument `item`.
- If `as` is a single value, the item's value is bound to that name.
