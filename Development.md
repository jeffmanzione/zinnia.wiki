# Development

## Building and testing

```shell
bazel build //...
bazel test //...
```

* Library tests live in `zinnia/test/*_test.zn` and use [[module-test]].
  Register a new test file in `zinnia/test/BUILD` with `zinnia_test`.
* The C tests (parser, semantic analyzer and so on) are `cc_test` targets
  next to the code they test.
* Format C with `clang-format --style=Google`.
* Source files use CRLF line endings. Keep them that way when editing.

## CI

`.github/workflows/ci.yml` runs on every push and pull request:

* **Build and test**: `bazel build //...` and then
  `bazel test --test_output=errors //...`. The Bazel cache key includes the GCC
  version, because Bazel caches the C toolchain configuration and a runner
  compiler upgrade would otherwise break the build.
* **Build dev image**: builds `zinnia/docker`.

## Dependencies

Zinnia depends on several small C libraries by the same author, published to
[jeffmanzione/bazel-registry](https://github.com/jeffmanzione/bazel-registry):

| Module | Repository | Purpose |
| --- | --- | --- |
| `jeffmanzione_c_data_structures` | c-data-structures | Arrays, maps, sets and other generic containers |
| `jeffmanzione_memory_wrapper` | memory-wrapper | Allocation tracking |
| `jeffmanzione_language_tools` | language-tools | Lexer and parser generators |
| `jeffmanzione_file_utils` | file-utils | File and path helpers |
| `jeffmanzione_intern` | intern | String interning (on the Bazel Central Registry) |
| `jeffmanzione_rzalloc` | rzalloc | Arena allocation (on the Bazel Central Registry) |

To bump one, change its version in `MODULE.bazel`. The registry is served from
`raw.githubusercontent.com`, which can lag a minute or so behind a merge.

To build against a local checkout of a dependency:

```shell
bazel test --override_module=jeffmanzione_language_tools=../language-tools //...
```

## Releasing a dependency

Each library repository has a **Release** workflow (`release.yml`). Run it
from the Actions tab or with:

```shell
gh workflow run release.yml -R jeffmanzione/language-tools -f version=1.0.4
```

The workflow:

1. Builds and tests the library.
2. Creates a release commit with the version set in `MODULE.bazel`, and tags
   it `v<version>`. The branch itself stays at `0.0.0`.
3. Publishes a GitHub release with `<module>-<version>.tar.gz` and `.zip`
   archives.
4. Triggers the registry's **Add module version** workflow
   (`add-version.yml`). That workflow adds `source.json`, `MODULE.bazel` and
   `presubmit.yml` for the version, checks it with `bazel mod graph` and
   `bazel fetch`, and opens a pull request.

Merge the registry pull request, then bump the version in zinnia's
`MODULE.bazel`.

Pass `dry_run=true` to build, test and package without tagging or publishing.
Check that a library has changed since its last release before releasing it.

Step 4 needs a `REGISTRY_TOKEN` secret in each library repository: a token
that can run workflows on `bazel-registry`.

## Project layout

| Path | Contents |
| --- | --- |
| `zinnia/lang/` | Lexer definitions, grammar and semantic analyzer |
| `zinnia/program/` | Bytecode, assembly I/O and the optimizer |
| `zinnia/vm/` | The interpreter, isolates, frames, scopes and module manager |
| `zinnia/value/` | Values, objects, strings, tuples and native modules |
| `zinnia/heap/` | Heap and garbage collector |
| `zinnia/lib/` | The standard library, in Zinnia |
| `zinnia/test/` | Standard library and language tests |
| `zinnia/package/`, `zinnia/bundle/` | `zinnia-package` and `zinnia-bundle` |
| `zinnia/zinnia.bzl` | Bazel rules |
| `examples/` | Example programs, each with a `BUILD` file |

See [[VM Internals]] for how the pieces fit together.
