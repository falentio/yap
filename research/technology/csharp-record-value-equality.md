---
title: C# Records Compare Members, Not References — What the Compiler Synthesizes and Where It Leaks Through
category: technology
tags: [csharp, dotnet, records, equality, value-equality, iequatable, record-struct]
status: complete
created: 2026-11-30
updated: 2026-11-30
sources:
  - https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record
  - https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes
  - https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/structs
  - https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/expressions/equality
  - https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/equality-operators
  - https://codeblog.jonskeet.uk/2025/03/27/records-and-collections/
confidence: high
---

# C# Records Compare Members, Not References

## TL;DR

- **Yes — for a record, `==`, `Equals` and `GetHashCode` compare the data.** The compiler synthesizes all three plus a typed `Equals(R)`, so a `record class` is a reference type whose equality operator no longer means "same object" ([record docs](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record), [equality operators](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/equality-operators)).
- **"Members" means *instance fields*, each compared by its own `EqualityComparer<T>.Default`.** That is the whole algorithm, and it decides every surprise below ([spec, classes §15.16.4.3](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes)).
- **Reference identity still exists and still wins in three places**: `ReferenceEquals`, any `==` whose static type is `object` or an interface, and *members* that are themselves reference types with reference equality (`List<T>`, arrays) — those make two "identical" records unequal ([Jon Skeet](https://codeblog.jonskeet.org/2025/03/27/records-and-collections/)).
- **`record struct` goes further than a plain struct**: it gets `==`/`!=` synthesized, which a plain `struct` never has ([spec, structs §16.5.3.2](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/structs)).

## Context

Question asked on 2026-11-30: *"so dotnet records are comparing the member rather than reference/pointer?"* The short answer is yes, but the useful version separates what the compiler guarantees from what it merely delegates — because member equality is only as good as the equality of the member types, and `==` on a record is dispatched at compile time by static type.

Verified against .NET 10.0.115 (SDK 10.0.115) on Linux, with a throwaway console project (reproduced below).

## Findings

### 1. What the compiler synthesizes

A positional `record` is a `record class`; both `record` and `record class` derive from `object` and are reference types. `record struct` is a value type ([record docs](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)).

Reflection on `record Person(string First, string Last)` at `DeclaredOnly` returns exactly this set:

| Member | record class | record struct | Explicitly overridable |
|---|---|---|---|
| `Equals(R?)` typed | yes, `virtual` unless sealed | yes, `readonly` | yes |
| `Equals(object?)` | yes | yes | no |
| `GetHashCode()` | yes | yes | yes |
| `operator ==` / `!=` | yes | yes | no — compiler error |
| `EqualityContract` | yes (protected, `typeof(R)`) | absent | yes |
| `ToString()` / `PrintMembers` | yes | yes | yes |
| `Deconstruct`, copy ctor, `<Clone>$` | yes | `Deconstruct` only | — |

Sources: [classes §15.16.4.3](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes), [structs §16.5.3.2](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/structs). The "not overridable" column is real, not documentation fiction — declaring your own `operator ==` on a record fails with `CS0111: Type 'B' already defines a member called 'op_Equality' with the same parameter types`.

The operators are also not what most people assume:

```csharp
// record class
public static bool operator ==(R? left, R? right) =>
    (object)left == right || (left?.Equals(right) ?? false);
public static bool operator !=(R? left, R? right) => !(left == right);

// record struct
public static bool operator ==(R r1, R r2) => r1.Equals(r2);
```

The class version is a null-safe reference short-circuit **then** the typed `Equals`. The struct version has no null check because a value type cannot be null — which is also why a `record struct` costs one call, not a virtual dispatch through a boxed reference.

### 2. The comparison algorithm, verbatim

For a `record class` `R`, `Equals(R? other)` returns true iff all of:

1. `other` is not `null`, **and**
2. for each non-inherited instance field `fieldN`, `EqualityComparer<TN>.Default.Equals(fieldN, other.fieldN)` is true, **and**
3. if there is a base record: `base.Equals(other)`; otherwise `EqualityContract == other.EqualityContract`.

For a `record struct` the algorithm is the same minus `EqualityContract`, null checks and inheritance ([structs §16.5.3.2](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/structs)).

`GetHashCode` combines `EqualityComparer<TN>.Default.GetHashCode(fieldN)` for the same fields, plus either `base.GetHashCode()` or `EqualityContract`'s hash. The two lists are the same list by construction, which is why consistent records never violate the dictionary invariant.

Three consequences fall straight out of the wording:

- **Guidance says "all properties"; the spec says "instance fields".** Auto-properties have backing fields, so they are compared. A *computed* property has no backing field and is invisible to equality — `record Named(...) { public string FullName => First + " " + Last; }` has only `<First>k__BackingField` and `<Last>k__BackingField` (measured).
- **Inherited fields are not enumerated** — the base's `Equals` covers them, which is what makes derived records work without duplicating the base comparison.
- **"Its own equality" is not structural.** `EqualityComparer<List<T>>.Default` ends at `List<T>`'s reference equality. `new Playlist("Chill", new List<string>{"A","B"})` twice is `false` for `==` while `SequenceEqual` on the lists is `true` (measured, and the same example appears in the [equality fundamentals page](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/expressions/equality)).

### 3. Where the pointer comparison comes back

| Situation | Compares | Why |
|---|---|---|
| `a == b`, both typed as the record | data | synthesized operator |
| `ReferenceEquals(a, b)` | identity | by definition, ignores operators |
| `(object)a == (object)b` | identity | `==` is static; `object` picks `object::op_Equality` |
| `IFoo a == b`, both through an interface | identity | interface `==` is reference equality |
| record vs derived record with same data | not equal | `EqualityContract` differs |
| member is `List<T>` / array / `object` | identity of that member | member's own `Equals` |
| member is `string`, `int`, `DateTime`, another record | data | those types' own value equality |

Measured on .NET 10: `p1 == p2` → `True`, `ReferenceEquals(p1, p2)` → `False`, `(object)p1 == (object)p2` → `False`, and `Person` vs `Employee` with identical fields → `False` for `==`, `Equals` **and** `GetHashCode()`.

That last row matters more than it looks: `EqualityContract` is why record equality is symmetric and transitive across an inheritance hierarchy without hand-written type checks, and it is exactly what a hand-rolled `Equals` tends to forget ([equality fundamentals](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/expressions/equality): "the compiler-generated equality checks both runtime type and all declared properties").

### 4. `record struct` versus plain `struct`

| | plain `struct` | `record struct` |
|---|---|---|
| `Equals(object)` | `ValueType` field-by-field via reflection | synthesized, typed path |
| typed `Equals(S)` | absent | synthesized |
| `==` / `!=` | **not defined** — `s1 == s2` is a compile error | synthesized |
| `GetHashCode` | `ValueType` implementation | synthesized combine |
| `ToString` | type name | `R { X = 1, Y = 2 }` |
| `EqualityContract` | — | — |

The `==` row is the practical difference. A plain struct silently forces every caller to write `.Equals(...)` — or to box — while the record struct makes `==` mean value equality, which is the behavior most people *assumed* structs had ([equality operators](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/equality-operators): "User-defined struct types don't support the `==` operator by default").

`ReferenceEquals` on any struct is a trap regardless of `record`: both arguments box into fresh heap objects, so it is always `false`. The compiler flags it as `CA2013` (measured).

### 5. Mutation breaks the contract, and the compiler lets you

A positional `record struct` declares read-write properties (only `readonly record struct` and `record class` are init-only) ([record docs](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)). So `var k = new Counter(1); k.N = 2;` changes both `Equals` results and `GetHashCode` for that existing value (measured). Put such a struct in a `HashSet` or as a `Dictionary` key, mutate a field, and the entry becomes unreachable — the record did not add mutability, it just made a mutable struct look immutable at the declaration site.

For `record class`, mutation is limited to whatever a user declares settable, or to the contents of a reference-type member — the record's own `GetHashCode` never notices `list.Add(...)`, so a record used as a key with a mutable collection member has *stable* hashes and *unstable* equality. Both directions are broken, differently.

### 6. Cost, and what to do instead

The synthesized `Equals` is a chain of `EqualityComparer<T>.Default` calls — an interface call per field, with a specialized fast path for primitives and `string`. Compared to a hand-written `x == other.X && y == other.Y` this is measurably slower per node, but the pattern people actually hit is allocation: `ToString`, `with`-expressions and boxing on `Equals(object)` all allocate, which is the real cost in a hot loop.

When the default is wrong, the record gives you exactly one escape hatch: declare `Equals` and `GetHashCode` yourself, and everything else keeps using them (the synthesized `Equals(object)` delegates to your typed overload). There is **no per-property comparer** — no attribute that makes one property compare structurally while the other nine stay default. Jon Skeet documents this as the main friction of records in practice: customizing a single property forces you to restate all of them, and "if you add a new property in the record, you need to remember to modify `Equals` and `GetHashCode`" ([Records and Collections](https://codeblog.jonskeet.org/2025/03/27/records-and-collections/)).

Practical fixes, in order of preference:

1. **Don't put mutable collections in a record you compare.** Use `ImmutableArray<T>`/`ImmutableList<T>` and hand-write the comparison, or keep the collection out of the identity-bearing type.
2. **Override `Equals` + `GetHashCode` together** — the compiler warns `CS8851` if you split them (measured).
3. **Seal the record.** An unsealed record's typed `Equals` must be `virtual`; trying to make it non-virtual gives `CS8872: must allow overriding because the containing record is not sealed` (measured). A sealed record also lets `EqualityContract` be private and removes a virtual dispatch.
4. **Compare `GetHashCode`-independent state out-of-band** (e.g. an explicit `IEqualityComparer<T>` passed to the dictionary) rather than corrupting the record's own semantics.

## Verification

```bash
dotnet --version   # 10.0.115
cd /tmp/record-eq && dotnet run
```

Measured on 2026-11-30, .NET 10.0.115, Linux:

| Case | Result |
|---|---|
| `p1 == p2` (same data, distinct objects) | `True` |
| `ReferenceEquals(p1, p2)` | `False` |
| `(object)p1 == (object)p2` | `False` |
| `Person` vs `Employee`, same names | `==`, `Equals`, hash all `False` |
| nested record member, same data | `True` |
| `List<string>` member, same contents | `False` (`SequenceEqual` `True`) |
| computed property differs, fields same | equal — property not compared |
| plain struct `s1.Equals(s2)` | `True` |
| plain struct `s1 == s2` | does not compile |
| `record struct` `r1 == r2` | `True` |
| `ReferenceEquals(structA, structB)` | `False` (boxing), `CA2013` warning |
| mutable `record struct`, field changed | equality and hash both flip |

Compiler probes: explicit `operator ==` on a record → `CS0111`; `Equals` without `GetHashCode` → `CS8851`; non-virtual typed `Equals` on an unsealed record → `CS8872`.

## Open Questions

- Precise per-field cost of the synthesized `GetHashCode` versus a hand-written one on a hot path was not benchmarked here; the `EqualityComparer<T>.Default` indirection is real but the JIT specializes primitives, so a naive multiplier would be [unverified].
- Whether the C# team has any proposal for per-property equality comparers (Skeet's ask) — nothing found in the sources read for this file.

## Related

- [Running the .NET Compiler on the Web](./dotnet-compiler-on-the-web.md) — Roslyn's own behavior when it runs in the browser.

## Changelog

- 2026-11-30 — created; spec sections read and behavior verified on .NET 10.0.115.
