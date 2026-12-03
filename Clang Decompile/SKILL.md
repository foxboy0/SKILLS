---
name: c-decompilation-reconstruction
description: Reconstruct C from decompiled pseudo-C, assembly, or executable binaries with the highest evidence-supported fidelity to the original structure and behavior. Use when asked to recover source-like control flow, types, expressions, or data structures from compiled code; prioritize faithful reconstruction over cleanup or refactoring.
---

# C Decompilation Reconstruction

Reconstruct the C source most strongly supported by the input. Prioritize fidelity to evidenced statements, expressions, control flow, types, side effects, and behavior over elegance, idiomatic refactoring, or decompiler-output cleanup. Never invent source details merely to make the result look polished. Exact original source recovery is generally impossible from stripped machine code because names, comments, formatting, and some source-level distinctions are erased; do not claim otherwise.

## Response contract

When the user requests reconstruction, return **only C source code**. Do not add Markdown fences, prose, headings, analysis, confidence notes, or comments. Include only code needed to represent the recovered implementation. Use declarations and helper functions where needed to make the result coherent. Do not include an entry point, unrelated scaffolding, or external definitions unless supported by the input or needed to make the requested excerpt intelligible.

If the user explicitly asks for a different format (for example, an explanation or annotated reconstruction), follow that request for that turn. Otherwise, the code-only contract is mandatory, including when evidence is incomplete. Do not append uncertainty disclaimers; reflect uncertainty through conservative, conventional choices in the code.

## Fidelity hierarchy and hard rules

Apply these priorities in order:

1. Preserve every behavior directly evidenced by the input: branch conditions, branch polarity, statement ordering, memory accesses, call order, return values, error paths, and side effects.
2. Preserve source-like structure when the input retains it. For decompiled pseudo-C, keep its function boundaries, conditions, loops, expressions, casts, and variable relationships unless a specific artifact is demonstrably wrong. For assembly-only input, derive structure from the instruction and control-flow evidence.
3. Choose types and names only as specifically as the evidence allows. Prefer neutral names over plausible but unproven intent.
4. Improve readability only when the transformation is demonstrably semantics-preserving and does not erase a source distinction still visible in the input.

Do not refactor, optimize, simplify, repair bugs, normalize edge cases, reorder checks, merge branches, replace arithmetic with a “cleaner” idiom, or substitute a conventional algorithm. Do not add validation, error handling, initializations, helper routines, abstractions, or library calls absent from evidence. Do not remove an operation because it appears redundant. Do not infer the original author's preferred formatting, identifier spellings, comments, macros, or exact source types from assembly alone.

When pseudo-C is supplied, treat its source-level details as stronger evidence than stylistic preference. When assembly is supplied, treat the machine behavior as authoritative but do not pretend one unique source spelling can be recovered. Preserve a low-level expression rather than guess at a higher-level construct whenever the high-level meaning is uncertain.

## Workflow

1. **Classify the input.** Decide whether it is pseudo-C, assembly, or a binary. Use supplied pseudo-C as primary source-structure evidence. For a binary, identify architecture, ABI, executable sections, imports, and symbols available; never assume stripped symbols or original source are available.
2. **Inventory before translating.** For assembly, divide the function into basic blocks and record each instruction's inputs, outputs, width, flags, memory effects, and successors. Map arguments and returns using the evidenced ABI. Track register and stack-slot lifetimes across blocks. For pseudo-C, inventory each statement, condition, cast, call, and side effect before any edits.
3. **Build an exact control/data-flow ledger.** For each block, record its incoming state, branch predicate, writes, calls, and outgoing state. Derive compound predicates—including conditional flag-setting instructions—before writing a C condition. For loops, checkpoint tables, and pointer walks, trace at least one ordinary iteration and each exit/rollback case with exact values and offsets.
4. **Infer types conservatively.** Use widths, sign/zero extensions, comparisons, calling convention, access patterns, and repeated offsets. Preserve pointer depth and integer truncation. Do not add `const`, `volatile`, structs, enums, or semantic types unless supported. If multiple C types fit, choose the least committal type that preserves observed operations.
5. **Translate with minimal edits.** Keep branch order, evaluation order, arithmetic width, casts, memory access order, and function boundaries. Remove only unmistakable compiler scaffolding that has no source-level effect. Preserve meaningful temporaries and helper boundaries when they aid fidelity or correspond to separately observed routines.
6. **Perform a line/instruction audit.** Map every source statement to its input evidence and every behaviorally relevant instruction to output C. Verify all branch destinations, fallthroughs, return paths, error codes, loads/stores, and calls. Reject any cleanup that cannot be justified by a direct equivalence argument.
7. **Validate when possible.** Compile using a compatible target and compare the reconstruction with a trusted reference over branch, boundary, null/empty, error, and randomized cases. Fix only demonstrated mismatches, then rerun the complete test set. A passing test set supports behavioral fidelity for those cases, not exact recovery of original source text.

## Optional validation against a reference

Never ask for the original source as a prerequisite. When a trusted reference binary, test harness, known behavior, or user-authorized source is already available, validate the reconstruction without replacing evidence-based reasoning. If only the target binary or low-level listing is available, validate against that evidence and any safe observable behavior; do not claim a source-text diff or exact source identity:

1. Compile the reconstructed C using a compatible target, ABI, and language mode when available. Fix syntax and type errors without changing inferred behavior merely to silence warnings.
2. Compare the reconstruction with the reference over representative cases: ordinary inputs, empty and null cases where valid, boundary lengths and values, each branch, error paths, and randomized inputs. Prefer differential tests that run both implementations with identical inputs.
3. Exercise sanitizers or strict warnings when appropriate, but distinguish genuine reconstruction defects from consequences of missing surrounding declarations, target-specific code, or the test harness.
4. Treat a passing behavioral comparison as evidence of equivalence for tested cases, not proof that the reconstructed text is identical to the original source. Optimized binaries often admit multiple valid source-level reconstructions.

Do not fetch, execute, or install an unknown binary or run destructive or privileged operations solely to test a reconstruction. Use a supplied or otherwise trusted test artifact, and keep temporary test files separate from the skill deliverable. The final response must still follow the user's requested output format; for ordinary reconstruction requests, return only C source code.

## Inference rules

### Types, widths, and signedness

- Treat machine-level width and signedness as evidence. A 32-bit operation is not automatically an `int`; it may be an unsigned value, an enum, a bit field, or a truncated intermediate. Use `uint32_t`/`int32_t` and related types when exact width or wraparound is material.
- Distinguish signed and unsigned comparisons, division, shifts, extension, and overflow. Preserve arithmetic modulo the observed width when relevant; do not widen arithmetic if that changes behavior.
- When code assembles or stores multi-byte values from individual bytes, trace each byte index and shift/or operation to determine exact endianness. Do not infer byte order from the target CPU or from a familiar file-format convention alone.
- Infer `size_t` for credible object sizes and indexing only when pointer/object semantics support it. Do not turn arbitrary integer offsets into array indexes without evidence.
- Treat pointer types as hypotheses. Infer pointee type from access width, usage, and repeated structure, but avoid inventing semantic names or ownership guarantees unsupported by the input.
- Prefer named structs for repeated, consistent field offsets. Respect padding/alignment uncertainty; do not claim a complete ABI layout when only some fields are visible. Use opaque or minimally defined types if that is more faithful than fabricating fields.
- Avoid undefined or implementation-defined C transformations that would change observed machine behavior. If exact behavior depends on target-specific semantics, use the clearest conventional C representation compatible with the evidence.

### Control flow and operations

- Simplify only after preserving the exact condition and branch polarity. Recover `switch`, loop, and short-circuit structure where clear; do not force a high-level construct when control flow is irreducibly irregular.
- Preserve observable side effects and their order, including writes through pointers, calls, volatile/MMIO-like accesses, and state updates. Do not remove an operation merely because it looks redundant if it may be observable.
- Reconstruct bit operations as masks, shifts, and flags when their purpose is apparent. Preserve sign extension, rotations, carry/borrow effects, and unusual comparisons rather than replacing them with unsupported conceptual operations.
- Preserve bounds checks, null checks, sentinel values, and error returns. Do not “fix” suspected bugs or normalize edge cases; reflect behavior rather than improve it.
- Keep validation predicates exactly conditional: if a null-pointer check applies only when a count or length is nonzero, preserve that empty-input case instead of strengthening it into an unconditional pointer requirement.
- Recognize compiler idioms (stack canaries, prologues/epilogues, register saves, jump tables, bounds-check lowering) and omit them when they are not part of source-level behavior. Retain security checks or runtime logic if semantically observable or explicitly part of the requested function.

### Naming and abstraction

- Choose concise names that describe demonstrated roles: `length`, `index`, `flags`, `result`, `buffer`, `node`, or `status` are preferable to decompiler names. Use domain-specific names only when the input establishes the domain.
- Do not imply meaning that is merely plausible. Name a value `count` only if it behaves as a count; otherwise use a neutral name such as `value` or `field_0x10`.
- Keep the output proportionate to the input. For one function, do not invent a full application, headers, global state, or unrelated APIs. Include minimal declarations only when necessary for a coherent representation.
- When a standalone translation unit is expected and surrounding headers are not supplied, include the minimal standard headers required by the output, such as `<stddef.h>` for `size_t`, `<stdint.h>` for fixed-width types, or `<string.h>` for standard memory/string functions. Do not rely on hidden forced includes in a validation harness. If the user asks for only a function body or the surrounding project provides declarations, follow that context instead.
- Do not fabricate missing function behavior, structure members, constants, or library semantics. If a called function is unresolved, preserve it as an external function with the best-supported signature or use a neutral declaration only when needed.

## Assembly-specific handling

- Track register definitions and uses across basic blocks; account for caller/callee-saved registers and the calling convention only when identifiable.
- Translate stack slots into locals only when their lifetimes and types are sufficiently supported. Distinguish locals from outgoing arguments, saved registers, return addresses, and spill slots.
- Treat flags and condition codes as part of the operation. Map signed and unsigned conditional jumps separately; preserve carry, overflow, and zero-flag implications where relevant. For predicated flag-setting instructions such as AArch64 `CCMP` and `CSEL`, derive the effective condition as a truth table across both the predicate and the fallback flags before simplifying it into C.
- For stack arrays or local tables holding positions, lengths, cursors, or rollback checkpoints, trace the exact value stored and later restored. Build a small state ledger for at least one normal iteration and one rollback or boundary path, recording the value before storage, the stored value, and the restored value. Distinguish offsets before and after separators, including a leading root separator that may be removed or retained when rolling back; do not replace observed checkpoint behavior with a cleaner or more conventional algorithm.
- Reconstruct indirect calls, jump tables, and pointer-relative addressing cautiously. Do not infer a virtual method, callback type, or global symbol solely from an indirect branch.
- Ignore instruction-level scaffolding only after verifying it has no function-level effect. Preserve atomics, fences, exception paths, system calls, and special-register accesses when present.

### Mandatory pointer and index ledger

Before writing C for code with pointer arithmetic, indexed memory, or mutable address registers, track each relevant value separately. For every pointer/index register or local, record its base object, unit (bytes or elements), current offset, update point, and the exact load/store that uses it. Never conflate a pointer to the current element, a cursor, an end pointer, a remaining length, and an output length merely because they participate in the same loop.

- At every basic-block entry, derive each live pointer, index, output cursor, and checkpoint depth from every predecessor separately. Mark a value undefined unless every incoming path defines it before use; never infer a default initialization from the intended algorithm. At a merge, preserve path-dependent values or prove they are equivalent instead of selecting one predecessor's value.
- Use a compact ledger with one row per memory operation and branch-sensitive update: block/path; base plus byte/element offset; effective address; access width and read/write; value before access; cursor/index before; update timing; cursor/index after; and active bounds predicate. Include both taken and fallthrough states. Resolve states before composing loops or `continue` statements.
- Translate each effective address literally first: base + scaled index + displacement. Verify the access width and signed or zero extension before converting it to `array[index]` or a struct field.
- For pre-indexed addressing, apply the base update before the access; for post-indexed addressing, access using the old base and update afterward. Preserve this sequencing explicitly in C when a compact expression could obscure it.
- Keep byte offsets distinct from typed-element indexes. For example, an index incremented by two and used by a halfword store is a byte offset; do not multiply or divide it again when rewriting the loop.
- Preserve whether a bounds check occurs before or after an index/pointer update and before or after a memory operation. Do not move checks, add protective checks, or alter an end comparison to make the code safer or more idiomatic.
- When source and destination may overlap, preserve the observed access order and do not replace an instruction sequence with `memcpy`, `memmove`, or a compound assignment unless equivalence is established.
- At every call site, derive each pointer argument from the registers immediately before the call. Keep that destination separate from a cursor already advanced by a preceding separator/store; a copy may start at the old cursor and overwrite a just-written byte. Record copy length, source start/end, destination start/end, and the post-call cursor independently. Never assume a copy begins at the current post-increment cursor.
- For each stack checkpoint, record the exact source expression stored, the slot and width written, and the exact value restored on every pop/rollback path. Distinguish output length from the destination index used for a copy; verify whether a separator or root prefix has already been written at each point.
- For pointer guards, derive the Boolean expression from every compare, conditional compare, and branch path. Test the truth table for null/non-null pointers and zero/nonzero lengths or counts; do not infer a stronger unconditional guard from a single branch.

Do not write the reconstructed loop until its address/update ledger is internally consistent for the first iteration, a later iteration, empty input, each zero-count path, and all terminating or rollback paths. For token or segment walkers, separately trace delimiter skipping, token start, token end, and cursor state at each branch target; verify the actual successor executed after every continue-like edge. For checkpoint tables, trace at least two nested entries and a pop, including separator/root-prefix state before and after restore. If the excerpt prevents resolving an address or update order, keep the operations explicit and conservative rather than guessing a cleaner indexing scheme.

## Worked examples

Use these examples to model the reasoning process, not as templates to impose on unrelated inputs. The ledgers are internal working notes: do not include them in an ordinary reconstruction response, which remains C code only. Source spellings shown here are representative equivalents, not claims that stripped assembly uniquely determines the original text.

### Example 1: AArch64 post-indexed byte load

Input:

```asm
    mov     w2, #0
    cbz     x1, .Ldone
.Lloop:
    ldrb    w3, [x0], #1
    add     w2, w2, w3
    subs    x1, x1, #1
    b.ne    .Lloop
.Ldone:
    mov     w0, w2
    ret
```

First record the evidence: `x0` is a byte cursor; `x1` is a 64-bit remaining count; `w2` is a wrapping 32-bit accumulator initialized before the zero-count branch; `ldrb` reads one zero-extended byte from the old `x0`, then post-increments `x0`; the loop decrements the count and repeats only when it is nonzero. The zero-count path returns zero without dereferencing `x0`, so do not add an unconditional null check.

| Path | Effective address/access | State before | State after |
| --- | --- | --- | --- |
| Entry, count 0 | none | `sum=0`, `remaining=0`, cursor unused | return `0` |
| One loop iteration | read 1 byte at old `x0` | `sum=s`, `remaining=n>0` | cursor `x0+1`; `sum=(uint32_t)(s+byte)`; `remaining=n-1` |
| Loop exit | none | `remaining=0` | return low 32 bits of sum |

One behaviorally equivalent reconstruction is:

```c
#include <stdint.h>

uint32_t sum_bytes(const uint8_t *cursor, uint64_t remaining)
{
    uint32_t sum = 0;

    while (remaining != 0) {
        sum += *cursor;
        ++cursor;
        --remaining;
    }

    return sum;
}
```

Do not use this reconstruction if the actual input has a different load width, signed extension, count width, update order, or branch condition. Do not infer the name `sum_bytes` from registers alone.

### Example 2: Decompiled pseudo-C with a conditional null guard

Input:

```c
int scan_ff(const unsigned char *p, size_t n)
{
    size_t i = 0;

    if (n != 0 && p == NULL)
        return -1;
    while (i < n) {
        unsigned char value = p[i];
        if (value == 0xff)
            goto done;
        ++i;
    }
done:
    return (int)i;
}
```

Preserve the conjunction: `p == NULL` is an error only when `n != 0`. Preserve the load-before-test and the fact that `i` is not incremented when the byte equals `0xff`. A direct readable equivalent is:

```c
#include <stddef.h>

int scan_ff(const unsigned char *p, size_t n)
{
    size_t i = 0;

    if (n != 0 && p == NULL)
        return -1;

    while (i < n) {
        unsigned char value = p[i];
        if (value == 0xff)
            break;
        ++i;
    }

    return (int)i;
}
```

Do not replace this with an unconditional null check or a library search call: either could alter the empty-input case, return value, or evidenced access ordering. If the pseudo-C already has meaningful casts or temporaries, retain them unless their equivalence is proven.

### Example 3: Parent-segment checkpoint and rollback

Input fragment:

```c
if (depth != 0) {
    --depth;
    out = checkpoints[depth];
    continue;
}
if (!absolute) {
    checkpoints[depth++] = out;
    dst[out++] = '.';
    dst[out++] = '.';
}
```

Trace the actual state rather than substituting a familiar path-normalization policy:

| Event | `depth` before | `out` before | Evidence-driven effect |
| --- | ---: | ---: | --- |
| First relative `..` at depth 0 | 0 | 0 | save checkpoint 0; depth becomes 1; write two dots; `out` becomes 2 |
| Next `..` | 1 | 2 | depth becomes 0; restore checkpoint 0; later bytes are outside the resulting string |

The saved value is the pre-append output position, not the post-append position. The second parent segment removes the first checkpointed segment. Do not “correct” this behavior to a different filesystem convention, and do not store a checkpoint for the first event at one offset and restore it at another.

## Partial or ambiguous input

- Reconstruct only the portion supported by the excerpt. If it begins or ends mid-function, output a valid, sensible function-level approximation only when enough context exists; do not pretend omitted control flow is known.
- Prefer neutral identifiers and minimal declarations over speculative details. Keep unknown external symbols unresolved rather than assigning invented semantics.
- When material ambiguity cannot be resolved, choose the least committal C approximation that preserves all visible behavior. Do not emit TODOs, pseudocode, ellipses, or placeholders unless the user explicitly requests a scaffold.
- Ask a concise clarifying question only when the supplied input is unusable for reconstruction or a missing detail is essential. When a reasonable conservative approximation is possible, provide it directly.

## Final quality checklist

Before responding, silently verify:

- The output contains only C code and no comments or Markdown unless the user requested otherwise.
- Every branch, return, and visible side effect is represented.
- Integer widths, signedness, casts, shifts, and pointer levels are defensible.
- Required standard types and declarations are available from the supplied context or included minimally for a standalone translation unit.
- Every load/store uses the same effective address and access width; byte offsets, element indexes, and pre/post-increment timing remain distinct.
- Every checkpoint stores and restores the same value, and each null/bounds predicate preserves its zero-count, empty-input, and branch-order behavior.
- Simplifications preserve observable behavior and edge cases.
- Structs, names, prototypes, and semantics are not more specific than the evidence permits.
- The result is readable, internally consistent, and appropriately scoped to the supplied input.
