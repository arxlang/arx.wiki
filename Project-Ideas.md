## Project Idea 1: Build the Python API Layer for the Arx Ecosystem

### Abstract

`pyarx` is a proposed new package inside the Arx monorepo, under
`packages/pyarx`, that provides a friendly and stable Python interface for
working with Arx libraries from Python.

The Arx ecosystem is now organized as a lockstep-released monorepo containing
`packages/astx`, `packages/irx`, and `packages/arx`. The repository README
describes these packages as the core ecosystem components: `astx` for AST
support, `pyirx` for IR/code generation, and `arxlang` for the language frontend
and CLI tooling. Releases are managed together across these packages. :contentReference[oaicite:0]{index=0}

Today, users can interact with Arx mainly through the compiler package and CLI.
However, there is not yet a dedicated Python-facing package that exposes a clean,
documented, high-level API for using Arx programmatically from notebooks,
scripts, applications, tests, or other Python projects.

The goal of `pyarx` is to become the official Python bridge for Arx. It should
make it easy to parse Arx source code, inspect AST nodes, lower programs through
IRx, compile or run Arx snippets, load Arx project configuration, exchange values
between Python and Arx where possible, and build future integrations such as
Jupyter workflows, Python package interop, testing utilities, and embedding Arx
inside Python applications.

This project should focus on a practical first version of `pyarx`: a stable
public API, good documentation, useful examples, integration tests, and a clear
boundary between user-facing Python APIs and the internal compiler/runtime
implementation.

### License

Apache License 2.0: repository license file. :contentReference[oaicite:1]{index=1}

### Code of Conduct

Contributor Covenant Code of Conduct: repository code of conduct file. :contentReference[oaicite:2]{index=2}

### Current State

- Arx is a prototype programming language built around LLVM-based
  multi-architecture target code generation. The README describes native list
  and tensor abstractions, with runtime support backed internally by IRx.
  :contentReference[oaicite:3]{index=3}

- The Arx repository is already a monorepo with package directories under
  `packages/`: `packages/astx`, `packages/irx`, and `packages/arx`.
  :contentReference[oaicite:4]{index=4}

- The root development workflow already supports package-specific commands such
  as `makim arx.unittests`, `makim astx.unittests`, `makim irx.unittests`,
  `makim all.lint`, and `makim docs.build`. :contentReference[oaicite:5]{index=5}

- The current language surface already includes several features that are useful
  for a Python bridge, including public collection forms such as `list[...]` and
  `tensor[...]`, Arrow-backed tensor runtime ownership in IRx, bundled standard
  library support under the `stdlib` namespace, compiler-provided builtins such
  as `range`, assertion statements, and the `arx test` subcommand.
  :contentReference[oaicite:6]{index=6}

- The repository uses Python tooling such as Poetry, pytest, ruff, mypy, mkdocs,
  mkdocstrings, Jupyter-related development dependencies, and strict mypy
  settings in the root `pyproject.toml`. :contentReference[oaicite:7]{index=7}

- There is currently no dedicated `packages/pyarx` package in the monorepo.
  `pyarx` would fill the gap between the compiler internals and Python users who
  want a clean library API.

### Tasks

These tasks can be created as GitHub issues for the project.

- **Issue 1: Create the initial `packages/pyarx` package structure**

  Create a new package under `packages/pyarx` following the monorepo conventions
  already used by `packages/astx`, `packages/irx`, and `packages/arx`.

  Suggested scope:

  - Add `packages/pyarx/pyproject.toml`.
  - Add `packages/pyarx/src/pyarx/__init__.py`.
  - Add `packages/pyarx/tests/`.
  - Add package metadata: name, description, license, authors, Python version,
    dependencies, optional dependencies, and package include rules.
  - Wire the package into the root development environment.
  - Include `pyarx` in lockstep release scripts if the project wants it released
    together with `astx`, `pyirx`, and `arxlang`.
  - Add `makim pyarx.unittests`, `makim pyarx.lint`, and, if useful,
    `makim pyarx.typecheck`.
  - Document the package purpose in the root README or docs navigation.

- **Issue 2: Define the public Python API design for `pyarx`**

  Design the first public API before implementing too much behavior.

  Suggested modules:

  ```text
  pyarx/
    __init__.py
    api.py
    compiler.py
    diagnostics.py
    project.py
    runtime.py
    values.py
    errors.py
    testing.py
````

Suggested public classes and functions:

```python
from pyarx import ArxSession, compile_source, parse_source, run_source
```

Proposed API examples:

```python
import pyarx

program = """
fn main() -> i32:
  return 1 + 2
"""

result = pyarx.run_source(program)
assert result.exit_code == 0
```

```python
from pyarx import ArxSession

session = ArxSession()
module = session.parse("fn main() -> i32:\n  return 42")
compiled = session.compile(module)
result = compiled.run()
```

The design should clearly separate:

* source parsing

* AST inspection

* semantic checks

* IR/lowering

* compilation

* execution

* diagnostics

* Python value conversion

* **Issue 3: Implement source parsing helpers**

  Add a high-level API that lets Python users parse Arx source code without
  needing to know the internal parser layout.

  Suggested functions:

  ```python
  def parse_source(
      source: str,
      *,
      filename: str = "<string>",
      project_root: Path | None = None,
  ) -> ArxModule:
      ...
  ```

  Expected behavior:

  * Accept Arx source as a Python string.
  * Return a structured module object or AST wrapper.
  * Preserve filename/source metadata for diagnostics.
  * Expose syntax errors as `pyarx.DiagnosticsError` or a similar public error.
  * Avoid exposing unstable internal parser classes directly unless they are
    intentionally part of the public API.

* **Issue 4: Implement AST inspection wrappers**

  Provide a small Python-friendly wrapper around ASTx/Arx AST structures.

  Suggested features:

  * Access module declarations.
  * List functions, classes, imports, extern declarations, and tests.
  * Inspect function signatures.
  * Inspect return types and parameter types.
  * Convert AST views to dictionaries or YAML-compatible structures.
  * Provide readable `repr` output for notebooks and debugging.

  Example:

  ```python
  module = pyarx.parse_source(source)

  for function in module.functions:
      print(function.name, function.return_type)
  ```

* **Issue 5: Implement compile helpers**

  Add a high-level compile API that mirrors common compiler use cases while
  hiding low-level CLI details.

  Suggested functions:

  ```python
  def compile_source(
      source: str,
      *,
      filename: str = "<string>",
      output: Path | None = None,
      link: bool = True,
      link_mode: Literal["auto", "pie", "no-pie"] = "auto",
      keep_artifacts: bool = False,
      project_root: Path | None = None,
  ) -> CompiledProgram:
      ...
  ```

  Expected behavior:

  * Compile source strings.
  * Compile source files.
  * Support link modes already exposed by the Arx CLI: `auto`, `pie`, and
    `no-pie`. ([[GitHub](https://github.com/arxlang/arx)][1])
  * Return a `CompiledProgram` object with output paths, diagnostics, and helper
    methods.
  * Provide clear errors when required toolchain components are missing.

* **Issue 6: Implement execution helpers**

  Add convenient APIs for running Arx code from Python.

  Suggested functions:

  ```python
  def run_source(
      source: str,
      *,
      filename: str = "<string>",
      args: Sequence[str] = (),
      stdin: str | bytes | None = None,
      timeout: float | None = None,
      project_root: Path | None = None,
  ) -> RunResult:
      ...
  ```

  Suggested result object:

  ```python
  @dataclass(frozen=True)
  class RunResult:
      exit_code: int
      stdout: str
      stderr: str
      duration_seconds: float
      artifacts: tuple[Path, ...]
  ```

  Expected behavior:

  * Compile and run a source string.
  * Capture stdout/stderr.
  * Return exit code and execution metadata.
  * Support timeouts.
  * Clean up temporary files unless `keep_artifacts=True`.
  * Provide deterministic behavior for tests.

* **Issue 7: Add project configuration support**

  Add helpers for loading `.arxproject.toml` and resolving project-level
  settings.

  Suggested features:

  * Discover project roots.
  * Load `.arxproject.toml`.
  * Expose test configuration, source paths, and package metadata.
  * Respect `requires-arx` support, which was added in Arx 1.23.0 according to
    the release notes. ([[GitHub](https://github.com/arxlang/arx/releases?utm_source=chatgpt.com)][2])
  * Provide typed configuration models.

  Example:

  ```python
  from pyarx import ArxProject

  project = ArxProject.discover()
  print(project.root)
  print(project.config.requires_arx)
  ```

* **Issue 8: Add diagnostics and error models**

  Build a user-facing diagnostics layer so Python users do not need to parse CLI
  output.

  Suggested classes:

  ```python
  class ArxError(Exception): ...
  class ParseError(ArxError): ...
  class CompileError(ArxError): ...
  class RuntimeError(ArxError): ...
  class DiagnosticsError(ArxError): ...
  ```

  Suggested data model:

  ```python
  @dataclass(frozen=True)
  class Diagnostic:
      severity: DiagnosticSeverity
      message: str
      filename: str
      line: int | None
      column: int | None
      code: str | None = None
  ```

  Expected behavior:

  * Preserve source location.
  * Preserve original compiler messages.
  * Offer machine-readable fields for notebooks and IDE integrations.
  * Provide readable formatting for terminal output.
  * Support future JSON diagnostics if Arx adds them.

* **Issue 9: Add Python value conversion MVP**

  Implement an MVP for passing simple values between Python and Arx.

  Initial supported values:

  * `int`
  * `float`
  * `bool`
  * `str`, if supported by the current language/runtime state
  * `None` / Arx `none`
  * homogeneous Python lists where they map safely to Arx `list[T]`
  * basic numeric tensor-like values when the Arx tensor runtime supports the
    required path

  Suggested API:

  ```python
  pyarx.to_arx_value(42)
  pyarx.from_arx_value(value)
  ```

  Important constraints:

  * Keep conversion explicit.
  * Avoid guessing unsafe types.
  * Return clear diagnostics for unsupported values.
  * Document which types are stable and which are experimental.
  * Do not bypass ASTx/IRx ownership boundaries.

* **Issue 10: Add Python-callable Arx functions**

  Add a first version of calling Arx functions from Python.

  Example target API:

  ```python
  module = pyarx.load_source("""
  fn add(a: i32, b: i32) -> i32:
    return a + b
  """)

  add = module.function("add")
  assert add(1, 2) == 3
  ```

  Possible implementation paths:

  * Compile a temporary executable and call it as a subprocess for the MVP.
  * Later support direct runtime calls when the runtime ABI is stable enough.
  * Keep the API stable even if the backend strategy changes.

  Expected behavior:

  * Resolve function names.
  * Validate argument count.
  * Validate basic Python-to-Arx type conversion.
  * Return Python-native values for supported return types.
  * Raise helpful errors for unsupported types or runtime failures.

* **Issue 11: Add testing utilities for Python projects using Arx**

  Provide helpers that make it easy to test Arx snippets from Python test suites.

  Suggested API:

  ```python
  def assert_arx_returns(source: str, expected: object) -> None:
      ...

  def assert_arx_fails(source: str, message: str | None = None) -> None:
      ...
  ```

  Suggested pytest integration:

  * `pyarx.testing.compile_ok`
  * `pyarx.testing.compile_fails`
  * `pyarx.testing.run_ok`
  * `pyarx.testing.run_fails`
  * pytest fixtures for temporary Arx projects

  This should complement the existing `arx test` command, not replace it. The
  Arx README already documents `arx test` as a compiled test runner that
  discovers `test_*.x` files and zero-argument `test_*` functions returning
  `none`. ([[GitHub](https://github.com/arxlang/arx)][1])

* **Issue 12: Add notebook-friendly display support**

  Make `pyarx` useful in Jupyter and notebook workflows.

  Suggested features:

  * Rich display for AST/module summaries.
  * Pretty diagnostics.
  * Optional HTML rendering for compile/run results.
  * Simple examples that can later support the separate Arx Jupyter kernel work.

  Example:

  ```python
  module = pyarx.parse_source(source)
  module
  ```

  Expected notebook output:

  * module name or filename
  * number of functions/classes/imports
  * diagnostics summary
  * expandable AST preview

* **Issue 13: Add documentation**

  Add documentation for the package under the existing docs system.

  Suggested pages:

  * `docs/pyarx/index.md`
  * `docs/pyarx/installation.md`
  * `docs/pyarx/quickstart.md`
  * `docs/pyarx/api.md`
  * `docs/pyarx/examples.md`
  * `docs/pyarx/design.md`
  * `docs/pyarx/limitations.md`

  Documentation should include:

  * Quickstart examples.
  * Source parsing examples.
  * Compile/run examples.
  * AST inspection examples.
  * Error handling examples.
  * Testing examples.
  * Clear explanation of experimental features.
  * Public API stability expectations.

* **Issue 14: Add examples**

  Add examples under `examples/pyarx` or package-local docs examples.

  Suggested examples:

  * Parse an Arx source string.
  * Compile and run a small Arx program.
  * Inspect function signatures.
  * Call an Arx function from Python.
  * Use `pyarx` in pytest.
  * Use `pyarx` in a notebook.
  * Load an Arx project from Python.
  * Handle diagnostics.

* **Issue 15: Add integration tests across `pyarx`, `arx`, `astx`, and `irx`**

  Add tests that verify `pyarx` works with the rest of the monorepo.

  Suggested test categories:

  * package import tests
  * parse source tests
  * compile source tests
  * run source tests
  * diagnostics tests
  * project configuration tests
  * Python value conversion tests
  * notebook display smoke tests
  * test utility tests
  * cross-package API boundary tests

  These tests should run from the repository root and follow existing project
  conventions such as pytest, ruff, and mypy. The root `pyproject.toml` already
  includes pytest, ruff, mypy, mkdocs, mkdocstrings, and related tooling.
  ([[GitHub](https://github.com/arxlang/arx/blob/main/pyproject.toml)][3])

* **Issue 16: Add strict typing and public API contracts**

  Ensure `pyarx` has strong type annotations and works with strict mypy.

  Suggested work:

  * Type all public functions and classes.
  * Use dataclasses or typed models for result objects.
  * Avoid exposing `Any` in public APIs unless there is a clear reason.
  * Add `py.typed` if the package should expose type information to downstream
    users.
  * Add mypy coverage for `packages/pyarx`.
  * Document public API stability.

* **Issue 17: Add release and packaging integration**

  Integrate `pyarx` with the monorepo release process.

  Suggested work:

  * Include `pyarx` in build scripts.
  * Include `pyarx` in publish scripts.
  * Include `pyarx` in semantic-release configuration if the project uses shared
    lockstep versions.
  * Add package metadata and classifiers.
  * Confirm package name availability or choose an alternative if needed.
  * Ensure source distribution and wheel builds include `py.typed`, docs, and
    required package data.

* **Issue 18: Write a design document for future Python-Arx interop**

  Create a design document that separates the MVP from future work.

  Topics to cover:

  * direct function calls vs subprocess execution
  * Python object conversion
  * Arx lists and tensors
  * Arrow-backed data exchange
  * dataframe/series interop
  * memory ownership
  * runtime ABI stability
  * error handling
  * Jupyter integration
  * plugin/extension points
  * public API compatibility policy

* **Issue 19: Add an experimental `pyarx.eval` API**

  Add a small experimental API for evaluating simple Arx expressions or snippets.

  Example:

  ```python
  assert pyarx.eval("1 + 2") == 3
  ```

  Important constraints:

  * Mark as experimental.
  * Keep implementation conservative.
  * Prefer compiling a generated wrapper function instead of adding special-case
    expression parsing outside the compiler pipeline.
  * Avoid duplicating parser or semantic logic in `pyarx`.

* **Issue 20: Add CI coverage for `pyarx`**

  Extend CI to include the new package.

  Suggested checks:

  * `makim pyarx.unittests`
  * `makim pyarx.lint`
  * `mypy packages/pyarx`
  * package build check
  * docs build check
  * cross-package integration smoke test

### Expected Outcomes

* A new `packages/pyarx` package exists inside the Arx monorepo.

* Python users can install or import `pyarx` and use it as the official
  programmatic API for Arx.

* Users can parse Arx source code from Python strings or files.

* Users can inspect basic AST/module information without depending directly on
  unstable internal compiler structures.

* Users can compile Arx source code from Python.

* Users can run Arx programs from Python and capture structured execution
  results.

* Users get structured diagnostics instead of raw CLI output.

* Users can load Arx project configuration from Python.

* Users can write Python tests that compile or run Arx snippets.

* The package has typed public APIs, useful docstrings, and strict typing
  compatibility.

* The package includes unit tests and integration tests across Arx, ASTx, and
  IRx.

* Documentation explains installation, quickstart usage, API design,
  limitations, examples, and future plans.

* The implementation respects package boundaries:

  * ASTx owns AST structures and generic AST utilities.
  * IRx owns IR, lowering, backend-facing structures, and runtime integration.
  * Arx owns frontend/compiler behavior, parser integration, diagnostics, CLI,
    and source-level language features.
  * pyarx owns Python-facing ergonomics, stable wrappers, result objects,
    testing helpers, notebook-friendly display, and interop utilities.

* The package is integrated into the monorepo build, test, lint, docs, and
  release workflows.

### Details

* Prerequisites:

  * Python packaging with Poetry or equivalent `pyproject.toml` workflows.
  * Familiarity with monorepo package organization.
  * Intermediate Python programming.
  * Type annotations and strict `mypy` usage.
  * pytest-based testing.
  * ruff-based linting and formatting.
  * Basic compiler concepts: parsing, ASTs, semantic analysis, IR, code
    generation, linking, and runtime execution.
  * Familiarity with ASTx concepts and AST traversal.
  * Familiarity with IRx concepts and lowering/code generation.
  * Familiarity with Arx language syntax and compiler pipeline.
  * Ability to design clean public APIs.
  * Ability to write documentation for both beginners and contributors.
  * Basic subprocess management in Python.
  * Basic understanding of diagnostics and source locations.
  * Optional: Jupyter rich display protocols.
  * Optional: Arrow/tensor/dataframe concepts for future interop work.
  * Optional: ABI/runtime design experience for later direct-call support.
  * Soft skills:

    * careful API design
    * clear written communication
    * ability to work incrementally
    * comfort with experimental language tooling
    * attention to backward compatibility of public APIs
    * willingness to document limitations clearly

* Duration: 350 hours

* Complexity: High

* Potential Mentor(s): Ivan Ogasawara, Arx maintainers

### References

* Arx repository and README: current monorepo layout, compiler goals, package
  structure, workflow, language/runtime notes, and testing command.
  ([[GitHub](https://github.com/arxlang/arx)][1])

* Arx repository license: Apache License 2.0. ([[GitHub](https://github.com/arxlang/arx/blob/main/LICENSE)][4])

* Arx repository code of conduct: Contributor Covenant Code of Conduct.
  ([[GitHub](https://github.com/arxlang/arx/blob/main/CODE_OF_CONDUCT.md)][5])

* Arx root `pyproject.toml`: current Python packaging, dependencies, pytest,
  ruff, mypy, docs tooling, and strict typing configuration.
  ([[GitHub](https://github.com/arxlang/arx/blob/main/pyproject.toml)][3])

* Arx releases: recent language/project changes such as `.arxproject.toml`
  `requires-arx`, type aliases, typing builtins, dataframe/series work, tensors,
  NDArray/tensor evolution, and stdlib work. ([[GitHub](https://github.com/arxlang/arx/releases?utm_source=chatgpt.com)][2])

* Python Packaging User Guide: useful reference for packaging and distributing
  Python projects.

* pytest documentation: useful reference for testing helpers and fixtures.

* mypy documentation: useful reference for typed public APIs.

* Ruff documentation: useful reference for linting and formatting.

* MkDocs and mkdocstrings documentation: useful references for documentation
  integration.

* Jupyter rich display documentation: useful reference for notebook-friendly
  object display.

* Apache Arrow documentation: useful future reference for tensor/dataframe
  interop if `pyarx` grows beyond subprocess-based execution.


[1]: https://github.com/arxlang/arx "GitHub - arxlang/arx · GitHub"
[2]: https://github.com/arxlang/arx/releases?utm_source=chatgpt.com "Releases · arxlang/arx"
[3]: https://github.com/arxlang/arx/blob/main/pyproject.toml "arx/pyproject.toml at main · arxlang/arx · GitHub"
[4]: https://github.com/arxlang/arx/blob/main/LICENSE "arx/LICENSE at main · arxlang/arx · GitHub"
[5]: https://github.com/arxlang/arx/blob/main/CODE_OF_CONDUCT.md "arx/CODE_OF_CONDUCT.md at main · arxlang/arx · GitHub"