# ADX — Contract-Driven Ada Development

> Design by Contract. AI-assisted implementation. Compiler-verified structure. Test-verified behavior.

## Principles

Write simple, robust Ada software that remains maintainable for decades, with or without AI.

Use Ada itself to express contracts. Define the public API first, hide implementation details, and let the compiler and tests help verify every change.

## Ada contracts

| Language feature | Purpose |
| --- | --- |
| Strong Typing | Valid business values and type-safe operations |
| Private and Limited Types | Encapsulation and controlled object copying |
| Abstract Tagged Limited Private | Shared object contracts and behavior |
| Pre'Class and Post'Class | Inherited behavioral contracts |
| Type Invariants | Consistent object state at defined check points |

Use interfaces for substitutable implementations, generics for reusable algorithms, and ordinary records and vectors for data. Do not introduce inheritance or abstraction where simpler Ada constructs are sufficient.

## Example

Illustrative public contract:

```ada
type Object_Type is abstract tagged limited private
  with Type_Invariant'Class => Has_Valid_State (Object_Type);

function Has_Valid_State (Item : Object_Type) return Boolean;
function Is_Current (Item : Object_Type) return Boolean is abstract;
function Get_Id (Item : Object_Type) return Id_Type;

procedure Save (Item : in out Object_Type) is abstract
  with
    Pre'Class  => Is_Current (Item),
    Post'Class => Is_Current (Item)
                  and then Get_Id (Item) /= No_Id;
```

A successful Save requires a current object and leaves it with a saved identity. The object implementation remains private. The example is a design sketch, not a mandatory base class or compiled implementation.

## Development rules

- Read the current package specifications, approved architecture and existing tests before making changes.
- Use explicit `overriding` indicators for overridden operations.
- Do not change established public contracts or business behavior without agreement.
- Prefer standard Ada facilities over custom framework mechanisms.
- Report compilation and test success only when actually verified.

## Development workflow

```text
Business requirement
        |
        v
Ada specification (.ads)
        |
        v
Implementation (.adb)
        |
        v
Compiler + Contracts + Tests
        |
        v
Review and Commit
```

1. Agree on the contract before implementing.
2. Keep public interfaces stable and changes small.
3. Implement authoritative business rules once.
4. Compile and test valid cases, failures and regressions.
5. Preserve essential validation even when assertions are disabled.
6. Report actual verification results and commit the reviewed change.

The compiler verifies structure, runtime contracts check declared conditions, and tests check business behavior. None alone guarantees correctness. Do not weaken contracts merely to make generated code compile.

## Scope

These principles apply to independent ADX projects such as IMO, NAT and WAWI. Each project retains its own approved architecture.

**Keep the contract clear, the implementation simple and the behavior verifiable.**

[Detailed design reference](https://github.com/adxflow/imo/blob/main/CONTRACT_DESIGN.md) · [Development principles](https://github.com/adxflow/imo/blob/main/DEVELOPMENT.md)
