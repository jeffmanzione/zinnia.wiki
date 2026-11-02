# `module dynamic`

Loads a C shared library at runtime as a Zinnia module.

```zinnia
import dynamic
```

## `import_c_library({file_name, module_name, init_fn_name=None})`

Opens the shared library `file_name` and returns a module named
`module_name`. If given, `init_fn_name` names the library's initialization
function, which registers its functions and classes. See [[Native Modules]].

```zinnia
import dynamic

self._custom = dynamic.import_c_library(
  file_name: './examples/dynamic/_custom.dll',
  module_name: '_custom',
  init_fn_name: 'init_custom')

function sin(x) {
  self._custom.sin(x)
}
```

To link C code into a program at build time instead, use `zinnia_cc_library`
(see [[Bazel Rules]]).
