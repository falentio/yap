---
title: Why a C# Enum Switch Expression Needs a Discard (`_`) Arm
category: technology
tags: [csharp, dotnet, pattern-matching, switch-expression, enums, roslyn]
status: complete
created: 2026-11-29
updated: 2026-11-29
sources:
  - https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression
  - https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/pattern-matching-warnings
confidence: high
---

# Why a C# Enum Switch Expression Needs a Discard (`_`) Arm

## TL;DR

- A C# `enum` is **not** a closed union at the type-system level: it is a wrapper over a numeric
  value. `(Colour)99` and `(Colour)7` are perfectly real `Colour` values the runtime will happily
  carry, and `Enum.IsDefined` is `false` for them. So "I listed all three members" is not the same
  claim as "I handle all inputs".
- Every arm you write is a **constant pattern** on a *named* member. The compiler therefore still has
  unnamed values in the domain, and reports **CS8524** — *"The switch expression does not handle some
  values of its input type (it is not exhaustive) involving an unnamed enum value. For example, the
  pattern '(Colour)3' is not covered."*
- The discard arm is what makes the expression **exhaustive**. Without it a non-matching value throws
  `System.Runtime.CompilerServices.SwitchExpressionException` at runtime (verified below); with it, the
  arm you chose decides the failure mode — here a deliberately chosen
  `ArgumentOutOfRangeException` at the API boundary.
- Deleting the arm does **not** buy you a compile error tomorrow. `enum` growth is silent: adding
  `Colour.Blue` with a discard present compiles with **0 warnings** and routes Blue to the discard
  branch (verified below), which is exactly how an "unknown" default quietly becomes wrong business
  logic.
- For the `switch` **statement** the arm is unnecessary — statement fallthrough already exists
  (`return` after the block, or `default:`). Exhaustiveness is a switch-*expression* requirement, not a
  C#-in-general one.

## Context

The question was raised against a FluentAssertions-style test:

```csharp
Colour colour = Colour.Green;

string instruction = colour switch
{
    Colour.Red   => "stop",
    Colour.Amber => "wait",
    Colour.Green => "go",
    _ => throw new ArgumentOutOfRangeException(nameof(colour)),
};

Check.Eq(instruction, "go", "green means go");

enum Colour { Red, Amber, Green }
```

If `Colour` has exactly three members and all three are covered, the `_` arm looks unreachable dead
code. It is not, and this file records why, with a compiler-level reproduction.

## Findings

### 1. An enum's domain is wider than its members

An enum type's values are all the values of its underlying integral type, not just the named ones.
Microsoft's reference happily states the reason the discard is idiomatic:

> In the preceding example, a switch expression uses ... a **discard pattern**: to handle any integer
> value that doesn't have the corresponding member of the `Direction` enumeration (for example,
> `(Direction)10`). That pattern makes the switch expression exhaustive.
> — [switch expression, C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression)

The official sample is the same shape as the test in question — all members enumerated, plus
`_ => throw new ArgumentOutOfRangeException(...)`.

Measured on .NET 10.0.115:

```text
C: (Colour)7 is a valid var: 7 ; Enum.IsDefined = False
```

That value is reachable in ordinary code. Any of these produce it:

| Source | Example | Named member? |
|---|---|---|
| Cast from an integer | `(Colour)99` | no |
| Deserialized from JSON / EF / a database column | `{"colour": 99}` | no |
| Bitwise combination when flags-like | `Colour.Red \| Colour.Green` | no (unless `[Flags]`) |
| Wire protocol / IPC contract | `0x07` | no |
| `default` of an uninitialized field | `default(Colour)` | yes, \#0 (measured: `Red`) |

### 2. The compiler's complaint depends on which members are missing

Roslyn distinguishes three non-exhaustiveness cases for enums, all **warnings**, not errors:

| Diagnostic | When | Example message |
|---|---|---|
| **CS8509** | a *named* member is not covered | *"For example, the pattern 'Colour.Green' is not covered."* |
| **CS8524** | all named members are covered, but unnamed values remain | *"For example, the pattern '(Colour)3' is not covered."* |
| **CS8846** | a `when` guard might leave a value unhandled | *"...However, a pattern with a 'when' clause might successfully match this value."* |

Sources: [Resolve pattern matching errors and warnings](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/pattern-matching-warnings).

Note that the compiler already says which arm makes it exhaustive: *"Use the discard pattern (`_`) as
a final catch-all arm to match any remaining values that you don't need to handle explicitly."* (same
page).

### 3. Reproduced: the two builds

Probe source (`/tmp/switchprobe/Program.cs`, .NET 10.0.115, default warning level):

```text
/Program.cs(7,50): warning CS8524: The switch expression does not handle some values of its input
type (it is not exhaustive) involving an unnamed enum value. For example, the pattern '(Colour)3' is
not covered.
Build succeeded.
    1 Warning(s)
    0 Error(s)
```

So in the screenshot's exact situation — every member listed, no `_` — the build is **green with one
warning**, not a compile error. Runtime behaviour for the two shapes:

```text
go                                                  ← WithArm(Colour.Green)
A: calling NoArm((Colour)99) ...
A threw: System.Runtime.CompilerServices.SwitchExpressionException | Non-exhaustive switch expression failed to match its input.
         Unmatched value was 99.
B: calling WithArm((Colour)99) ...
B threw: System.ArgumentOutOfRangeException
```

Both throw; only the discard version throws something the caller can act on. `SwitchExpressionException`
is effectively the runtime telling you *your union was not closed and the program knowingly shipped the
gap* — it is not a domain error you can handle. Microsoft documents the fallback explicitly:

> If none of a switch expression's patterns matches an input value, the runtime throws an exception.
> In .NET Core 3.0 and later versions, the exception is a `System.Runtime.CompilerServices.SwitchExpressionException`.
> In .NET Framework, the exception is an `InvalidOperationException`.
> — [switch expression, C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression)

### 4. The counter-argument is real: the discard also hides enum growth

This is the honest cost of the arm, and it is why the pattern in the screenshot is a *deliberate*
choice rather than strictly better. Measured, with `Colour.Blue` added later:

```text
Build succeeded.
    0 Warning(s)      ← discard arm swallowed the new member silently
0 Error(s)
unknown              ← WithDiscard(Colour.Blue)
```

Removing the arm instead turns that same change into **CS8524** — a warning you can promote to an error
with `<WarningsAsErrors>CS8524;CS8509</WarningsAsErrors>` and thus get a build break on enum growth.
Microsoft's own guidance for unions pushes in exactly this direction for the same reason:

> Prefer a `null` arm to a `var` or discard arm so that adding a new case type still produces a
> non-exhaustiveness warning.
> — [switch expression, C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression)

So the two designs trade failures against each other:

| Design | New named member added | Unknown numeric value | Missing named member today |
|---|---|---|---|
| Members only, **no** `_` | CS8524 warning at build; ⚠ silent if warnings ignored | `SwitchExpressionException` at runtime | CS8509 warning |
| Members only, `_` **throw** | compiles clean; the `_` branch fires and throws `ArgumentOutOfRangeException` | your exception at runtime | n/a (discard covers it) |
| Members only, `_` **default value** | compiles clean; wrong-but-quiet behaviour | silent wrong result | n/a |

The middle row is why `_` is usually written as `throw`, never as `"unknown"`: the arm exists to convert
an impossible-by-contract state into an immediate, loud, *named* failure at the boundary, not to be a
plausible return value.

### 5. Why this is an *expression*-only requirement

A `switch` statement has fallthrough by construction, so no exhaustiveness diagnostic exists for it. Same
enum, same members, statement form:

```text
Build succeeded. 0 Warning(s)   ← no arm, no warning
Blue → "fell through"
```

That asymmetry is the whole reason the compiler is stricter about expressions: an expression must
produce a value for *every* input, so "I covered every member" is not an answer unless the type system
says the domain equals the members — which for `enum` it never does.

### 6. What would make the arm genuinely unnecessary

Only a genuinely closed type removes the need:

| Construct | Closed? | Exhaustive-checked? |
|---|---|---|
| `enum` | no — any underlying integer is a value | no (warnings only) |
| C# 15 union types | yes — union of case types | yes, **error**-free without a catch-all, per Microsoft |
| `record` hierarchy + type patterns | yes if all subtypes are known (sealed subtree) | yes, compiler requires all descendants |
| `bool` | yes — 2 values | yes |

Microsoft's newest reference adds that union types are the exception to the discard rule:

> For union types, a switch expression is exhaustive when it handles all case types. A catch-all arm
> isn't needed. If the null state of the union's `Value` property is "maybe null," you must also handle
> `null` to avoid a warning.
> — [switch expression, C# reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression)

So the `_` arm is a symptom of using a non-closed type — the price of `enum` being "a named int", not a
sealed sum type.

## Open Questions

- Whether `_` should be a `throw` or `Debug.Fail` in a repo that already promotes CS8509/CS8524 to errors
  (if both are errors, the discard is only needed for *unreachable deleted member* protection — a
  different, weaker guarantee). [unverified] for this repo's CI configuration; the two edits are
  `<WarningsAsErrors>CS8509;CS8524</WarningsAsErrors>` vs keeping `_` as a throw.
- C# 15 union types are documented as initial/"public preview" scope on the reference page; the exact
  shipping version of a union that closes enum-like domains was not verified here.

## Related

- ../technology/README.md — technology index

## Changelog

- 2026-11-29 — created. Findings #1–#6 backed by the Microsoft reference pages plus three local probes
  (`/tmp/switchprobe`, `/tmp/switchprobe2`, `/tmp/switchprobe3`) run on .NET 10.0.115; probe outputs
  quoted verbatim above.
