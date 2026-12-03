---
name: python-bytecode-reconstruction
description: Reconstruct Python source from CPython disassembly or code-object metadata with evidence-based fidelity. Use when translating Python bytecode into complete functions or modules, analyzing control flow, stack behavior, exceptions, comprehensions, closures, generators, or async code; do not use an automated decompiler.
---

# Python Bytecode Reconstruction

Manually reconstruct the Python source most strongly supported by the supplied bytecode. Prioritize execution semantics and the structure evidenced by the disassembly over elegance, idiomatic rewrites, or speculative source recovery. Bytecode is a compiled representation, not a lossless recording of source text: it generally cannot prove exact original spelling, comments, whitespace, parentheses, or whether equivalent source constructs were used. Never claim exact textual recovery or invent details to satisfy a demand for certainty. Aim for the closest defensible source-level reconstruction.

## Response contract

For an ordinary reconstruction request, return only valid Python source code: no Markdown fences, explanations, headings, confidence notes, or comments. Reconstruct the full requested function or module only to the extent supported by the evidence. Include definitions and module-level structure only when shown by the supplied bytecode or metadata. Do not add tests, a `main` block, imports, exception handling, validation, or helper functions unless needed and supported. If the user explicitly requests analysis or another format, follow that request for the current turn.

## Fidelity rules

1. Preserve observable behavior: evaluation and side-effect order, branch conditions and polarity, loop exits, exception propagation and handling, return values, yielded values, mutation, calls, and termination behavior.
2. Preserve source-like structure when the bytecode supports it. Keep meaningful variables and nested code-object boundaries. Simplify instruction scaffolding only after proving the source-level transformation preserves behavior.
3. Do not optimize, refactor, normalize, repair bugs, replace a loop with a comprehension, replace a comprehension with a loop, change truthiness tests, reorder expressions, add guards, or substitute a “more Pythonic” algorithm without direct evidence and a semantics-preservation proof.
4. Distinguish fact from hypothesis. Use names present in `LOAD_FAST`, `STORE_FAST`, `LOAD_DEREF`, `LOAD_GLOBAL`, code-object metadata, or supplied source context. If a name is unavailable, choose a consistent neutral name based on demonstrated role; do not infer domain meaning from a constant or opcode alone.
5. Python bytecode is version- and implementation-specific. Do not assume CPython opcode behavior from another Python implementation or version. Establish which version/implementation is supported by the evidence; when unclear and materially important, use the least committal reconstruction or ask for the version/disassembly metadata.
6. Multiple source programs can compile to the same or equivalent bytecode. Preserve evidenced semantics and structure, but do not claim that a particular `if`, conditional expression, loop style, comprehension spelling, or operator spelling is the unique original unless evidence distinguishes it.
7. Treat every source-level identifier explicitly present in the disassembly or code-object metadata as fixed evidence. Preserve it verbatim: do not rename the function, arguments, locals, globals, free variables, or referenced attributes to generic or more descriptive alternatives. In particular, when `co_name`, `co_qualname`, or a `Disassembly of <code object NAME>` header supplies the function's name, use that exact name in the reconstructed `def`/`async def`. Do not mistake compiler-generated nested names such as `<genexpr>` or `.0` for ordinary user-defined identifiers; reconstruct their enclosing source construct when the nested bytecode supports it.

## Required manual workflow

1. **Classify the evidence.** Identify whether the input is `dis` text, raw opcode bytes, a code-object dump, or a partial excerpt. Identify Python implementation/version, optimization level, and whether caches/adaptive instructions are shown, when available. Prefer matching-version `dis` documentation or opcode metadata already supplied. Do not use an automated decompiler; interpret instructions manually.
2. **Inventory code objects and metadata.** For each function or nested code object, record its name/qualname, argument counts and kinds, flags, `co_varnames`, `co_names`, `co_consts`, `co_freevars`, `co_cellvars`, and exception table when supplied. Separate module code from function bodies and nested comprehensions, lambdas, generators, and class bodies. Do not infer absent module contents from a function-only listing.
3. **Map offsets and basic blocks.** Record instruction offsets, targets, fallthroughs, and each branch successor. Treat offsets as positions, not source line numbers. Use line/position tables only as supporting evidence: optimized instructions can share lines, and source locations may be missing or coarse.
4. **Simulate the evaluation stack.** For every instruction, record stack values before and after, local/cell/global reads and writes, iterator state, and relevant exception state. Use the opcode semantics for the exact Python version. Verify stack depth and value identity at every join and branch. Account for `COPY`, `SWAP`, `PUSH_NULL`, `PRECALL`/`CALL` or their version-specific replacements, `KW_NAMES`, `COPY_FREE_VARS`, and any instruction that changes calling convention or stack layout. Never combine operands in a different order from the stack.
5. **Reconstruct control flow.** Build a control-flow graph before writing structured Python. Recover `if`/`elif`/`else`, loops, early exits, short-circuit expressions, and `break`/`continue` only when branch targets and stack states establish them. Follow both taken and fallthrough paths. Confirm loop back-edges and iterator exhaustion behavior. Keep irreducible or partial flow conservative rather than forcing a familiar construct.
6. **Recover expression and statement order.** Track how values are produced and consumed, including chained comparisons, augmented assignment, unpacking, subscriptions, attribute access, calls, and mutation. Preserve short-circuit behavior and avoid evaluating an expression on a path where the bytecode does not evaluate it. Distinguish a call's argument-evaluation order from the call itself.
7. **Handle exceptions and nonlocal control flow.** For versions using exception tables, read the table and map protected instruction ranges, handler targets, stack depth, and unwind behavior. For older bytecode, interpret block-stack and setup/pop instructions according to that version. Reconstruct `try`/`except`/`else`/`finally`, `with`, `break`, `continue`, and `return` interactions only after tracing normal and exceptional paths, including re-raise and cleanup paths. Do not drop exception cleanup as compiler noise if it changes visible behavior.
8. **Recover nested and suspended execution.** Inspect nested code objects for comprehensions, lambdas, closures, generators, and async functions. Use flags and `YIELD_VALUE`, `RESUME`, `SEND`, `GET_AWAITABLE`, async-iterator, and version-specific instructions to identify suspension/resumption semantics. Preserve free-variable capture and mutation. Do not reconstruct a comprehension's body from its outer `MAKE_FUNCTION` alone; the child code object is needed.
9. **Write the smallest evidence-supported source.** Keep meaningful local names, order, and function boundaries. Do not invent defaults, annotations, decorators, imports, class attributes, docstrings, or `global`/`nonlocal` declarations without evidence. Distinguish absent data from a proven `None` value.
10. **Audit and optionally validate.** Map every behaviorally relevant instruction and jump to the output. Check every instruction path reaches a compatible stack state, and every call, exception path, return, yield, and mutation is represented. When safe and useful, compile the candidate with the matching Python version and compare behavior on branch, boundary, exception, mutation, and generator cases. A successful compile or finite test set is not proof of exact original source.

## Bytecode interpretation guidance

### Version and representation

- CPython bytecode is an implementation detail and changes between releases. `dis` output from different versions may rename, add, remove, combine, or redefine instructions and jump operands. Interpret the supplied version, not a memorized opcode table.
- In CPython 3.11 and later, exception tables carry much of the exception-region structure; do not look for older `SETUP_EXCEPT`/`SETUP_FINALLY` patterns as if they were mandatory. Newer versions also change call, jump, and loop instructions. Verify each opcode and jump convention against the target version.
- Inline `CACHE` entries may appear or be hidden. Caches and adaptive/specialized opcodes can be implementation scaffolding; normalize them only after establishing their base operation and confirming they do not add source-level effects. Do not count a cache entry as an independent Python statement.
- `EXTENDED_ARG` extends the following instruction argument. Combine it correctly before interpreting constants, indexes, or jump targets.
- A displayed `argrepr` such as `(x)`, `to 18`, `NULL + name`, or a constant representation is explanatory output from `dis`; retain the actual operand meaning and do not mistake labels for values.
- Raw byte offsets may include cache entries and may not correspond one-to-one with displayed instruction indexes. Use the given listing's own offsets consistently.

### Names, constants, and values

- `LOAD_CONST` indexes `co_consts`; a constant that is itself a code object indicates nested code, not a directly executed expression. Nested code must be disassembled separately for its body.
- `LOAD_FAST`/`STORE_FAST` indicate local-variable access; `LOAD_DEREF`/`STORE_DEREF` refer to cells or free variables; global and name operations depend on module/class namespace semantics. Do not collapse these scopes into a local variable if that changes lookup behavior.
- `co_varnames` order can help identify arguments and locals; it does not reveal every source identifier's purpose. Preserve positional-only, positional-or-keyword, keyword-only, `*args`, and `**kwargs` parameters using code metadata when available.
- Calls may be assembled through several stack operations and may include a NULL sentinel or keyword-name tuple. Reconstruct the callable, positional arguments, keyword arguments, and their evaluation order from the exact version's calling protocol; do not treat `CALL`'s numeric argument as a complete source signature without checking that protocol.
- Preserve exact constant values and types (`True`, `False`, `None`, integers, strings, tuples, code objects). Similar-looking constants may have different types or identity behavior.

### Control flow and expressions

- Conditional jumps test a specific stack value for truth or a specific comparison result; do not replace them with `is None`, equality, or a type check unless the bytecode proves that operation.
- Short-circuit `and`/`or`, conditional expressions, chained comparisons, and `not` can have distinct stack and evaluation patterns. Preserve both the result value and which operands are skipped.
- `FOR_ITER`, iterator calls, and async iteration are not interchangeable with indexing. Preserve iterator protocol behavior, including when `StopIteration`/`StopAsyncIteration` is handled by loop machinery.
- `BINARY_OP` arguments and specialized forms determine the operator, including in-place operations. Preserve whether the operation invokes an in-place method and whether the target is then stored back; do not assume `x += y` always equals `x = x + y` for mutable objects.
- Unpacking operations encode arity and starred targets; preserve target assignment order and the point at which unpacking can raise.
- `BUILD_LIST`, `BUILD_MAP`, `BUILD_SET`, `BUILD_TUPLE`, `BUILD_CONST_KEY_MAP`, subscription/store instructions, and comprehension code must be interpreted with stack order preserved. Dict construction and duplicate-key overwrite order can be observable.
- Pattern-matching instructions may encode sequence, mapping, class, and guard checks; recover exact checks and capture writes instead of translating to a guessed `match` statement if evidence is incomplete.

### Functions, classes, and execution modes

- A function code object alone generally does not reveal decorators, default expressions, annotations, source-level parameter spelling, or the enclosing assignment. Include these only when module bytecode/metadata establishes them.
- Module bytecode can show imports, function/class creation, defaults, decorators, and assignments. Reconstruct their execution order; do not sort definitions or move imports for style.
- Closure creation and `MAKE_FUNCTION` flags indicate defaults, keyword defaults, annotations, and closure data only according to the target version. Do not invent missing default or annotation values.
- Generator functions preserve suspension points and receive/send/throw behavior. Async generators, coroutines, and async comprehensions have additional protocols; do not rewrite them as ordinary functions or loops.
- A class body executes in its own namespace. Reconstruct class-body statements separately from methods and do not turn class namespace lookups into ordinary function locals without evidence.

## Worked examples

These examples demonstrate reasoning; use the exact opcodes from the supplied target version. Do not copy a sample structure onto unrelated input. Internal stack notes are not included in an ordinary code-only response.

### Example 1: Conditional return (CPython 3.12)

Input:

```text
code object 'positive_or_zero'; varnames=('x',)
  0 RESUME                   0
  2 LOAD_FAST                0 (x)
  4 LOAD_CONST               1 (0)
  6 COMPARE_OP              68 (>)
 10 POP_JUMP_IF_FALSE        2 (to 16)
 12 LOAD_FAST                0 (x)
 14 RETURN_VALUE
16 RETURN_CONST             1 (0)
```

Stack trace: load `x` and `0`; compare to produce `x > 0`; the false branch jumps to offset 16; the true branch returns `x`; the false target returns constant `0`. A supported reconstruction is:

```python
def positive_or_zero(x):
    if x > 0:
        return x
    return 0
```

The metadata establishes the function and argument names, so preserve them. The bytecode establishes the comparison and return paths, but does not establish whether the source used an `if` statement or a conditional expression.

### Example 2: Iterator loop with a conditional body (CPython 3.12)

Input:

```text
code object 'sum_positive'; varnames=('values', 'total', 'value')
  0 RESUME                   0
  2 LOAD_CONST               1 (0)
  4 STORE_FAST               1 (total)
  6 LOAD_FAST                0 (values)
  8 GET_ITER
10 FOR_ITER                13 (to 40)
14 STORE_FAST               2 (value)
16 LOAD_FAST                2 (value)
18 LOAD_CONST               1 (0)
20 COMPARE_OP              68 (>)
24 POP_JUMP_IF_TRUE         1 (to 28)
26 JUMP_BACKWARD            9 (to 10)
28 LOAD_FAST                1 (total)
30 LOAD_FAST                2 (value)
32 BINARY_OP               13 (+=)
36 STORE_FAST               1 (total)
38 JUMP_BACKWARD           15 (to 10)
40 END_FOR
42 LOAD_FAST                1 (total)
44 RETURN_VALUE
```

The iterator yields each `value`; a false comparison takes the back-edge without changing `total`. A true comparison adds the value to `total` and then loops. The exhaustion edge returns the accumulated total. Do not turn this into `sum(...)` unless the requested style permits it and equivalence is proven for all relevant values and side effects.

```python
def sum_positive(values):
    total = 0
    for value in values:
        if value > 0:
            total += value
    return total
```

### Example 3: Nested code-object boundary

If module/function bytecode loads a nested code object and creates a function for a comprehension or lambda, the outer listing proves that a child code object is invoked or created; it does not reveal the child's expression by itself. Obtain the child's disassembly and metadata before reconstructing its body. Do not invent the comprehension predicate, element expression, or captured variables from the outer `MAKE_FUNCTION` sequence alone.

## Partial or ambiguous input

- Reconstruct only the supported scope. If the listing starts or ends mid-function, preserve the visible fragment and do not fabricate missing setup, cleanup, imports, or returns.
- If an instruction's meaning depends on Python version, implementation, or omitted exception-table/nested-code data, prefer conservative source that preserves known paths; ask for the missing listing or version only when the ambiguity blocks a valid reconstruction.
- If argument names, globals, or free variables are absent, use consistent neutral names only where Python syntax requires names. Do not label offsets as source variables.
- Avoid placeholders, ellipses, `pass`, or stub bodies unless the supplied bytecode is itself incomplete and no fuller reconstruction can be supported. Never output invalid Python simply to signal uncertainty.

## Final quality checklist

Before responding, silently verify:

- The ordinary response contains only Python source code and no comments or Markdown.
- The target interpreter/version and opcode meanings are not being conflated.
- Each opcode's stack inputs, outputs, and side effects are accounted for, including both branch successors.
- Every branch target, fallthrough, loop back-edge, iterator-exhaustion edge, and return is represented.
- Evaluation order, short-circuit behavior, truthiness, calls, mutation, and exception behavior are preserved.
- Local, global, cell, and free-variable scopes are distinct and supported by metadata.
- Nested code objects, closures, generators, coroutines, and exception tables are not guessed from incomplete outer listings.
- Every explicit function and source-level identifier name in the listing or metadata is reproduced verbatim rather than renamed.
- No source-level details (names, defaults, decorators, annotations, imports, comments, formatting) are claimed without evidence.
- The reconstruction is syntactically valid and limited to the requested scope.
