# Clangd

We have a `.clangd` file mirroring clang tidy check.
On top of that, we use clangd on our IDE (vscode or nvim) as a linter.

We didn't manage to get reliable lints on vscode for unused headers.
An alternative would be [Include What You Use - IWYU](https://github.com/include-what-you-use/include-what-you-use)

# Clang tidy

- [clang-tidy](https://clang.llvm.org/extra/clang-tidy/) is a static analysis tool which goes beyond a format linter and can help finding bugs and performance issue. The main check categories are
  - bugprone : suspicious casts, invalid/dangling pointers...
  - performance : unnecessary copy, ...
  - readability : naming, const correctness
  - best practices from [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)

- As for clang-format, it can be configured via a `.clang-tidy` file at the root of the project
- Desactivate a check
  - globally by adding `-` prefix to the check in `.clang-tidy`
  - once inline by adding a `// NOLINT(<rule>)` in the code

clang-tidy is slower than cppcheck but is more accurate

## Compilation database

clang-tidy and clangd need a compilation database `compile_commands.json` to trace back the flags and includes used at each file compilation

### Using scan-build

```bash
pip install scan-build

# add PATH - update path with something like /home/<user>/.local/bin'
export PATH=$PATH:<path>
```

Generate the compilation database with `intercept-build make <target>`

# Clang tidy checks 

## bugprone
- `bugprone-assignment-in-if-condition` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/assignment-in-if-condition.html)
- `bugprone-bool-pointer-implicit-conversion` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/bool-pointer-implicit-conversion.html)
- `bugprone-branch-clone` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/branch-clone.html)
- `bugprone-casting-through-void` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/casting-through-void.html)
- `bugprone-chained-comparison` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/chained-comparison.html)

- !`bugprone-copy-constructor-init` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/copy-constructor-init.html)
- !`bugprone-dangling-handle` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/dangling-handle.html)
- !`bugprone-derived-method-shadowing-base-method` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/derived-method-shadowing-base-method.html)

- `bugprone-dynamic-static-initializers` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/dynamic-static-initializers.html)
- ?`bugprone-easily-swappable-parameters` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/easily-swappable-parameters.html)
- !`bugprone-empty-catch` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/empty-catch.html)
- !`bugprone-exception-escape` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/exception-escape.html)
- `bugprone-fold-init-type` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/fold-init-type.html)
- `bugprone-forward-declaration-namespace` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/forward-declaration-namespace.html)
- ??`bugprone-forwarding-reference-overload` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/forwarding-reference-overload.html) // c++ 11 probably
- `bugprone-implicit-widening-of-multiplication-result` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/implicit-widening-of-multiplication-result.html)
- `bugprone-inaccurate-erase` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/inaccurate-erase.html)
- ?`bugprone-inc-dec-in-conditions` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/inc-dec-in-conditions.html)
- `bugprone-incorrect-roundings` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/incorrect-roundings.html)
- !`bugprone-infinite-loop` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/infinite-loop.html)
- `bugprone-integer-division` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/integer-division.html)
- `bugprone-invalid-enum-default-initialization` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/invalid-enum-default-initialization.html)
- !`bugprone-macro-parentheses` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/macro-parentheses.html)
- !`bugprone-misleading-setter-of-reference` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/misleading-setter-of-reference.html)
- `bugprone-misplaced-widening-cast` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/misplaced-widening-cast.html)
- `bugprone-multi-level-implicit-pointer-conversion` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/multi-level-implicit-pointer-conversion.html)
- `bugprone-multiple-new-in-one-expression` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/multiple-new-in-one-expression.html)
- `bugprone-multiple-statement-macro` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/multiple-statement-macro.html)
- !`bugprone-narrowing-conversions` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/narrowing-conversions.html)
- `https://clang.llvm.org/extra/clang-tidy/checks/bugprone/non-zero-enum-to-bool-conversion.html` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/non-zero-enum-to-bool-conversion.html)
- ??`bugprone-nondeterministic-pointer-iteration-order` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/nondeterministic-pointer-iteration-order.html)
- !`bugprone-not-null-terminated-result` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/not-null-terminated-result.html)
- !`bugprone-parent-virtual-call` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/parent-virtual-call.html)
- `bugprone-pointer-arithmetic-on-polymorphic-object` [link]()
- `bugprone-redundant-branch-condition` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/redundant-branch-condition.html)
- `bugprone-reserved-identifier` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/reserved-identifier.html)
- !`bugprone-return-const-ref-from-parameter` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/return-const-ref-from-parameter.html)
- ??`bugprone-signal-handler` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/signal-handler.html)
- `bugprone-signed-char-misuse` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/signed-char-misuse.html)
- `bugprone-sizeof-container` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/sizeof-container.html)
- `bugprone-sizeof-expression` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/sizeof-expression.html)
- `bugprone-standalone-empty` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/standalone-empty.html)
- !`bugprone-string-constructor` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/string-constructor.html)
- `bugprone-string-literal-with-embedded-nul` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/string-literal-with-embedded-nul.html)
- `bugprone-suspicious-enum-usage` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/suspicious-enum-usage.html)
- `bugprone-suspicious-include` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/suspicious-include.html)
- `bugprone-suspicious-memset-usage` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/suspicious-memset-usage.html)
- `bugprone-suspicious-missing-comma` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/suspicious-missing-comma.html)
- `bugprone-suspicious-semicolon` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/suspicious-semicolon.html)
- `bugprone-suspicious-string-compare` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/suspicious-string-compare.html)
- !`bugprone-swapped-arguments` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/swapped-arguments.html)
- `bugprone-switch-missing-default-case` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/switch-missing-default-case.html)
- `bugprone-terminating-continue` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/terminating-continue.html)
- `bugprone-throw-keyword-missing` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/throw-keyword-missing.html)
- !`bugprone-too-small-loop-variable` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/too-small-loop-variable.html)
- `bugprone-unchecked-string-to-number-conversion` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/unchecked-string-to-number-conversion.html)
- `bugprone-undefined-memory-manipulation` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/undefined-memory-manipulation.html)
- !`bugprone-unhandled-self-assignment` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/unhandled-self-assignment.html)
- `bugprone-unintended-char-ostream-output` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/unintended-char-ostream-output.html)
- !`bugprone-unsafe-functions` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/unsafe-functions.html)
- !`bugprone-unused-local-non-trivial-variable` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/unused-local-non-trivial-variable.html)
- ??`bugprone-unused-raii` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/unused-raii.html)
- ?`bugprone-unused-return-value` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/unused-return-value.html)
- `bugprone-virtual-near-miss` [link](https://clang.llvm.org/extra/clang-tidy/checks/bugprone/virtual-near-miss.html)

## security

- `cert-err58-cpp` [link](https://clang.llvm.org/extra/clang-tidy/checks/cert/err58-cpp.html)
- `cert-oop58-cpp` [link](https://clang.llvm.org/extra/clang-tidy/checks/cert/oop58-cpp.html)

## guidelines

- !`cppcoreguidelines-avoid-const-or-ref-data-members` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/avoid-const-or-ref-data-members.html)
- !`cppcoreguidelines-avoid-non-const-global-variables` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/avoid-non-const-global-variables.html)
- !`cppcoreguidelines-init-variables` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/init-variables.html)
- !`cppcoreguidelines-macro-usage` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/macro-usage.html)
- !!`cppcoreguidelines-no-malloc` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/no-malloc.html)
- !`cppcoreguidelines-prefer-member-initializer` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/prefer-member-initializer.html)
- ?? `cppcoreguidelines-pro-bounds-array-to-pointer-decay` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/pro-bounds-array-to-pointer-decay.html)
- ?`cppcoreguidelines-pro-bounds-avoid-unchecked-container-access` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/pro-bounds-avoid-unchecked-container-access.html)
- `cppcoreguidelines-pro-bounds-constant-array-index` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/pro-bounds-constant-array-index.html)
- ?`cppcoreguidelines-pro-bounds-pointer-arithmetic` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/pro-bounds-pointer-arithmetic.html)
- `cppcoreguidelines-pro-type-const-cast` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/pro-type-const-cast.html)
- !`cppcoreguidelines-pro-type-cstyle-cast` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/pro-type-cstyle-cast.html)
- !`cppcoreguidelines-pro-type-member-init` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/pro-type-member-init.html)
- ?`cppcoreguidelines-pro-type-reinterpret-cast` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/pro-type-reinterpret-cast.html)
- !`cppcoreguidelines-pro-type-static-cast-downcast` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/pro-type-static-cast-downcast.html)
- ??`cppcoreguidelines-slicing` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/slicing.html)
- ?`cppcoreguidelines-special-member-functions` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/special-member-functions.html)
- ??`cppcoreguidelines-use-enum-class` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/use-enum-class.html)
- `cppcoreguidelines-virtual-class-destructor` [link](https://clang.llvm.org/extra/clang-tidy/checks/cppcoreguidelines/virtual-class-destructor.html)

### memory
- dereferencing a possibly null pointer
`core.NullDereference`
```c++
// wrong ❌
int* p = NULL;
int x = *p;
```
- constructing from null pointer
`cpluplus.StringChecker` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id60)

- leaks
`cplusplus.NewDelete` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id56)
`cplusplus.NewDeleteLeaks` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id57)
`cplusplus.ArrayDelete` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id53)
...

- unitialized variables
`core.UndefinedBinaryOperatorResult`
`core.UndefinedAssignment`
`core.uninitialized.ArraySubscript` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id46)
`core.uninitialized.Assign` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id47)
`core.uninitialized.Branch` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id48)
`core.CallAndMessage` [link](https://clang.llvm.org/docs/analyzer/checkers.html#core-callandmessage-c-c-objc)
`core.uninitialized.NewArraySize` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id51)
...

```c++
// wrong ❌
int x;
if (x > 0) {...}
```

- using a variable after free
`cplusplus.NewDeleteLeaks`
[link](https://clang.llvm.org/docs/analyzer/checkers.html#cplusplus-newdeleteleaks)

```c++
// wrong ❌
int* p = new int(5);
delete p;
std::cout << *p;
```

### resources
- fd leaks
`unix.Stream`

- ignored return values ??
`bugprone-ignored-return-value`
```c++
// wrong ❌
write(fd, buf, len); // how do we know if all bytes are read ?
// good ✅
```

### security and bound checks
- bound errors
`core.VLASize` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id45)
`security.ArrayBound` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id85)

### undefined behavior
- division by zero
`core.DivideZero` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id39)
- other operations
`core.UndefinedBinaryOperatorResult` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id44)
- shifting too many bits
- numeric types overflow
- variable shadowing -> use namespaces
- const correctness

## performance
`performance-unnecessary-copy-initialization`
```c++
// wrong ❌
std::string msg = getMessage(); // copies result unnecessarily
// good ✅ = move if function returns by value
std::string msg = std::move(getMessage());
```

## readability
- unused functions, variable
`readability-container-size-empty`
```c++
// wrong ❌
if (v.size() == 0) { /* ... */ }
// good ✅
if (v.empty()) { /* ... */ }
```
- dead code
`deadCode.DeadStores` [link](https://clang.llvm.org/docs/analyzer/checkers.html#id63)

`readability-implicit-bool-conversion`
```c++
// wrong ❌
if (x) { /* ... */ }
// good ✅
if (x != 0) { /* ... */ }
```

## best practices 