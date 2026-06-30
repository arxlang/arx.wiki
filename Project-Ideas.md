## Project Idea: A JIT Decorator for Pure Python Functions Using ASTx and pyirx

### Abstract

`arxjit` is a proposed Python package for the Arx ecosystem that provides a JIT-style decorator for compiling a restricted subset of pure built-in Python code through the Arx compiler stack.

The project is inspired by tools such as Numba’s `@jit` decorator, but it follows a different architecture. Instead of implementing a direct Python-to-LLVM pipeline inside `arxjit`, the package will reuse the existing Arx infrastructure:

```text
Python function
→ Python AST
→ ASTx
→ pyirx / IRx
→ compiled native function
→ Python-callable wrapper
```

The initial version of `arxjit` should focus only on pure Python functions using built-in scalar types and built-in language constructs. This means no NumPy, pandas, PyArrow, external libraries, dynamic Python objects, or arbitrary runtime behavior in the first version.

A minimal example could look like this:

```python
from arxjit import jit, i64

@jit(signature=i64(i64, i64), cache=True)
def add(a: int, b: int) -> int:
    return a + b
```

The goal is to support a small but useful subset of Python, including numeric values, typed arguments, arithmetic expressions, local variables, conditionals, loops, and return statements. The project should also implement caching so compiled functions can be reused efficiently.

This project would provide an important bridge between Python and Arx. It would make it possible to prototype functions in Python while compiling selected code paths through the Arx compiler infrastructure.

### License

Apache Software License 2.0: `LICENSE` file in the Arx repository.

### Code of Conduct

Code of Conduct: `CODE_OF_CONDUCT.md` file in the Arx repository.

### Current State

Arx is currently organized as a monorepo containing core packages such as:

* `astx`, the shared abstract syntax tree representation;
* `pyirx`, the Python interface for IRx and LLVM-based code generation;
* `arxlang`, the Arx language implementation.

The existing compiler stack already provides a natural path for this project. `arxjit` does not need to implement a new low-level compiler backend. Instead, it should focus on the Python frontend layer:

1. capture decorated Python functions;
2. parse them into Python AST;
3. validate that they use only the supported pure-Python subset;
4. lower Python AST nodes into ASTx nodes;
5. compile the ASTx representation through `pyirx`;
6. expose the compiled result as a Python-callable function;
7. cache compiled functions and compiled artifacts.

The first version should be intentionally limited. It should compile pure built-in Python functions only, with no support yet for PyArrow, NumPy, pandas, Python objects, classes, closures, generators, decorators inside decorated functions, or arbitrary imports.

### Tasks

* Proposed Issue 1: Create the `packages/arxjit` package

  * Add a new package under the Arx monorepo.
  * Configure packaging, testing, linting, and documentation.
  * Expose a minimal public API such as `arxjit.jit`.
  * Add basic examples and tests.

* Proposed Issue 2: Design the first `@jit` decorator API

  * Support simple usage with explicit signatures:

    ```python
    @jit(signature=i64(i64, i64))
    def add(a: int, b: int) -> int:
        return a + b
    ```

  * Support optional caching:

    ```python
    @jit(signature=i64(i64, i64), cache=True)
    def add(a: int, b: int) -> int:
        return a + b
    ```

  * Define the initial type API for built-in scalar types.

  * Decide how Python annotations interact with explicit signatures.

  * Preserve access to the original Python function for debugging and fallback behavior.

* Proposed Issue 3: Implement Python function source extraction

  * Retrieve the source code of decorated Python functions.
  * Normalize indentation.
  * Remove the decorator layer before parsing.
  * Parse the function source using Python’s built-in `ast` module.
  * Provide clear errors when source extraction is unavailable.

* Proposed Issue 4: Define and validate the supported pure-Python subset

  * Implement a validation layer for Python AST nodes.
  * Accept only supported built-in Python constructs.
  * Reject unsupported syntax with clear diagnostics.

  Initial supported constructs should include:

  * function definitions;
  * typed scalar arguments;
  * integer, float, and boolean literals;
  * local variable assignments;
  * arithmetic expressions;
  * comparison expressions;
  * boolean expressions;
  * `if` / `else`;
  * `while` loops;
  * `for` loops over `range`;
  * `return` statements.

  Initial unsupported constructs should include:

  * imports inside compiled functions;
  * calls to arbitrary Python functions;
  * classes;
  * methods;
  * attributes;
  * exceptions;
  * context managers;
  * generators;
  * async functions;
  * closures;
  * lambdas;
  * lists, dictionaries, tuples, and sets, unless explicitly added later;
  * NumPy, pandas, PyArrow, or other external libraries.

* Proposed Issue 5: Implement Python AST to ASTx lowering

  * Create a Python AST visitor for supported nodes.
  * Lower supported Python syntax into ASTx.
  * Map Python scalar types into ASTx-compatible types.
  * Support basic expression lowering:

    * constants;
    * variable references;
    * binary operations;
    * unary operations;
    * comparisons;
    * boolean expressions.
  * Support statement lowering:

    * assignments;
    * conditionals;
    * loops;
    * returns.
  * Add tests for every supported Python AST construct.

* Proposed Issue 6: Integrate `arxjit` with `pyirx`

  * Use `pyirx` to lower ASTx into IR.
  * Compile generated code into a native artifact.
  * Keep `arxjit` focused on frontend translation and runtime integration.
  * Avoid creating a separate backend inside `arxjit`.

* Proposed Issue 7: Build the Python runtime call bridge

  * Make compiled functions callable from Python.
  * Support scalar arguments and scalar return values.
  * Convert Python values into native values.
  * Convert native return values back into Python values.
  * Provide clear errors for type mismatches.
  * Add tests for successful calls and runtime type errors.

* Proposed Issue 8: Implement function specialization

  * Support one compiled version per explicit signature.
  * Store compiled specializations in the decorated wrapper.
  * Reuse compiled functions across repeated calls.
  * Add a path for future lazy specialization based on argument types.

* Proposed Issue 9: Implement caching

  * Add an in-memory cache for repeated calls within the same process.
  * Add optional file-based caching when `cache=True`.
  * Design stable cache keys based on:

    * normalized function source;
    * function name;
    * function signature;
    * Python version;
    * Arx package versions;
    * pyirx version;
    * target platform;
    * compiler options.
  * Add cache invalidation behavior.
  * Add tests for cache hits, cache misses, and source changes.

* Proposed Issue 10: Add diagnostics and debug tools

  * Provide helpful errors for unsupported Python syntax.
  * Include source locations when possible.
  * Add optional debug output for:

    * Python AST;
    * generated ASTx;
    * generated IR;
    * temporary build artifacts.
  * Make error messages useful for both users and Arx contributors.

* Proposed Issue 11: Add examples

  * Add examples for pure built-in Python functions:

    * `add`;
    * `mul_add`;
    * `factorial`;
    * `fib`;
    * `sum_range`;
    * `max_of_two`;
    * simple branching functions;
    * simple loop-based numeric functions.

* Proposed Issue 12: Add tests

  * Unit tests for the decorator API.
  * Unit tests for source extraction.
  * Unit tests for Python AST validation.
  * Unit tests for Python AST to ASTx lowering.
  * Integration tests for compiled functions.
  * Tests for caching behavior.
  * Tests for unsupported syntax diagnostics.
  * Tests for runtime type mismatch errors.

* Proposed Issue 13: Add documentation

  * Document installation from the monorepo.
  * Document the `@jit` API.
  * Document supported Python syntax.
  * Document unsupported Python syntax.
  * Document supported scalar types.
  * Document caching behavior.
  * Document debugging options.
  * Add a tutorial showing how a pure Python function is compiled through `arxjit`.

* Proposed Issue 14: Add initial benchmarks

  * Compare plain CPython calls with `arxjit` calls for simple numeric functions.
  * Measure first-call compilation overhead.
  * Measure repeated-call performance.
  * Measure file-cache reload behavior.
  * Clearly explain that early benchmarks are exploratory and focused on validating the architecture.

### Expected Outcomes

* A new `packages/arxjit` package in the Arx monorepo.
* A working `@jit` decorator for a restricted subset of pure built-in Python.
* A Python AST validation layer.
* A Python AST to ASTx lowering layer.
* Integration with `pyirx` for compilation.
* A Python-callable wrapper around compiled scalar functions.
* Support for explicit scalar signatures.
* Support for in-memory caching.
* Optional support for file-based caching.
* Clear diagnostics for unsupported Python constructs.
* Unit and integration tests.
* Documentation explaining usage, limitations, and examples.
* Initial benchmarks for simple numeric functions.
* A clear foundation for future support of PyArrow-backed data structures.

### Details

* Prerequisites:

  * Strong Python programming skills.
  * Familiarity with Python decorators.
  * Familiarity with Python’s `ast` module.
  * Basic compiler knowledge, especially ASTs, IRs, type checking, and code generation.
  * Basic understanding of LLVM concepts.
  * Familiarity with Python packaging.
  * Experience with testing tools such as `pytest`.
  * Some familiarity with FFI tools such as `ctypes` or `cffi`.
  * Interest in programming languages, scientific computing, and Python performance tooling.

* Duration: 350 hours

* Complexity: High

* Potential Mentor:

  * TBD — Arx maintainers

### Timeline

#### Week 1: Project Setup and API Design

* Study the current Arx monorepo structure.
* Study ASTx and pyirx examples.
* Create the initial `packages/arxjit` package.
* Add packaging, testing, linting, and documentation structure.
* Design the initial `@jit` decorator API.
* Define the first supported scalar types and signature format.
* Write the first design notes for the Python AST to ASTx pipeline.

#### Week 2: Source Extraction and Python AST Validation

* Implement decorated function source extraction.
* Parse decorated functions using Python’s built-in `ast` module.
* Normalize function source code.
* Implement the first AST validation pass.
* Define the supported pure-Python subset.
* Add clear errors for unsupported syntax.
* Add tests for source extraction and AST validation.

#### Week 3: Python AST to ASTx Lowering

* Implement the first Python AST to ASTx visitor.
* Support function definitions, arguments, constants, variables, assignments, arithmetic expressions, and return statements.
* Add type mapping for built-in scalar types.
* Add tests for expression lowering and simple function lowering.
* Add debug output for generated Python AST and ASTx.

#### Week 4: Control Flow and pyirx Integration

* Add support for conditionals.
* Add support for `while` loops.
* Add support for `for` loops over `range`.
* Integrate generated ASTx with `pyirx`.
* Compile simple functions through the Arx stack.
* Add integration tests for numeric functions with branching and loops.

#### Week 5: Runtime Bridge, Specialization, and Caching

* Expose compiled functions as Python-callable wrappers.
* Add scalar argument conversion.
* Add scalar return value conversion.
* Implement function specialization by explicit signature.
* Add in-memory caching.
* Add optional file-based caching with stable cache keys.
* Add tests for repeated calls, cache hits, cache misses, and source changes.

#### Week 6: Documentation, Benchmarks, and Final Polish

* Add user documentation for the `@jit` API.
* Document supported and unsupported Python features.
* Add examples for common pure-Python numeric functions.
* Add initial benchmark scripts.
* Improve diagnostics and error messages.
* Add final integration tests.
* Prepare the final report and future-work roadmap.

### Initial Supported Example

```python
from arxjit import jit, i64

@jit(signature=i64(i64, i64), cache=True)
def add(a: int, b: int) -> int:
    return a + b
```

### Larger Supported Example

```python
from arxjit import jit, i64

@jit(signature=i64(i64))
def factorial(n: int) -> int:
    acc = 1

    for i in range(1, n + 1):
        acc = acc * i

    return acc
```

### Scope Notes

The first version of `arxjit` should be intentionally conservative. It should not try to compile arbitrary Python. It should also not try to support external libraries in the initial implementation.

The core goal is to prove that this pipeline works:

```text
pure Python function
→ Python AST
→ ASTx
→ pyirx
→ compiled callable
```

Once this foundation is stable, the project can grow toward richer data structures and scientific computing workflows.

<html><head></head><body><h3>Issue Resolution Plan</h3>
Week | Issues to Resolve | Expected Result
-- | -- | --
Week 1 | Proposed Issue 1: Create the packages/arxjit packageProposed Issue 2: Design the first @jit decorator API | The new arxjit package exists in the monorepo with initial packaging, tests, documentation structure, and a clear public API design.
Week 2 | Proposed Issue 3: Implement Python function source extractionProposed Issue 4: Define and validate the supported pure-Python subset | Decorated Python functions can be extracted, parsed into Python AST, and validated against the first supported subset of pure built-in Python.
Week 3 | Proposed Issue 5: Implement Python AST to ASTx lowering | Simple pure-Python functions can be lowered from Python AST into ASTx, including arguments, scalar constants, variables, assignments, arithmetic expressions, and return statements.
Week 4 | Proposed Issue 6: Integrate arxjit with pyirx | Generated ASTx can be passed to pyirx and compiled through the existing Arx compiler stack. Basic numeric functions with conditionals and loops can compile successfully.
Week 5 | Proposed Issue 7: Build the Python runtime call bridgeProposed Issue 8: Implement function specializationProposed Issue 9: Implement caching | Compiled functions can be called from Python. Explicit-signature specializations are reused, and both in-memory and optional file-based caching are available.
Week 6 | Proposed Issue 10: Add diagnostics and debug toolsProposed Issue 11: Add examplesProposed Issue 12: Add testsProposed Issue 13: Add documentationProposed Issue 14: Add initial benchmarks | The package is documented, tested, benchmarked, and polished. Users can understand the supported subset, run examples, inspect debug output, and evaluate early performance behavior.

</body></html><html><head></head><body><h3>Issue Resolution Plan</h3>
Week | Issues to Resolve | Expected Result
-- | -- | --
Week 1 | Proposed Issue 1: Create the packages/arxjit packageProposed Issue 2: Design the first @jit decorator API | The new arxjit package exists in the monorepo with initial packaging, tests, documentation structure, and a clear public API design.
Week 2 | Proposed Issue 3: Implement Python function source extractionProposed Issue 4: Define and validate the supported pure-Python subset | Decorated Python functions can be extracted, parsed into Python AST, and validated against the first supported subset of pure built-in Python.
Week 3 | Proposed Issue 5: Implement Python AST to ASTx lowering | Simple pure-Python functions can be lowered from Python AST into ASTx, including arguments, scalar constants, variables, assignments, arithmetic expressions, and return statements.
Week 4 | Proposed Issue 6: Integrate arxjit with pyirx | Generated ASTx can be passed to pyirx and compiled through the existing Arx compiler stack. Basic numeric functions with conditionals and loops can compile successfully.
Week 5 | Proposed Issue 7: Build the Python runtime call bridgeProposed Issue 8: Implement function specializationProposed Issue 9: Implement caching | Compiled functions can be called from Python. Explicit-signature specializations are reused, and both in-memory and optional file-based caching are available.
Week 6 | Proposed Issue 10: Add diagnostics and debug toolsProposed Issue 11: Add examplesProposed Issue 12: Add testsProposed Issue 13: Add documentationProposed Issue 14: Add initial benchmarks | The package is documented, tested, benchmarked, and polished. Users can understand the supported subset, run examples, inspect debug output, and evaluate early performance behavior.

</body></html>


---

* Duration: 350 hours
* Complexity: High
* Size: Large
* Potential Mentor(s): Yuvi Mittal, Ivan Ogasawara

---

### Suggested Follow-up Project: PyArrow Support for arxjit

A natural follow-up project would be to add PyArrow support to `arxjit`.

This would allow compiled functions to work with Arrow-backed data containers and could connect directly with Arx’s broader goal of supporting data science and scientific programming workflows.

Possible future tasks include:

* supporting PyArrow scalar values;
* supporting Arrow arrays as function arguments;
* mapping Arrow types into Arx/ASTx/IRx types;
* compiling simple element-wise functions over Arrow arrays;
* supporting null handling;
* supporting Arrow buffers without unnecessary copies;
* exploring integration with Arx data containers backed by Arrow C++.

This should be treated as future work, not as part of the first `arxjit` implementation.

