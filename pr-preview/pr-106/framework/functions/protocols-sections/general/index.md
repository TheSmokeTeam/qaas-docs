# Protocols: General

> TL;DR — This page mirrors the `General` section from [Protocols](https://TheSmokeTeam.github.io/qaas-docs/framework/functions/protocols/index.md) as a focused reference.

## When to use

Use this page when you need the focused member list, signatures, and source notes for this section without scanning the full parent reference.

## C# (CAC) usage

### `Transact`

Source file, signature, and docstring

**Member** `TemporalProtocol.Transact(Data<object> dataToSend)`

**Kind** `function`

**Declaring Type** `TemporalProtocol`

**Source File** `QaaS.Framework.Protocols/Protocols/TemporalProtocol.cs`

**Signature**

```csharp
public Tuple<DetailedData<object>, DetailedData<object>?> Transact(Data<object> dataToSend)
```

**Docstring**

Passes a TemporalActivityArguments pair as two arguments. Other bodies, including arrays and null, supply one argument.

## Edge cases

- This page is generated from the parent reference section; edit the source XML docs or generator when content needs to change.
- If a linked source member is renamed, regenerate the reference docs before changing prose by hand.

## See also

- [Protocols](https://TheSmokeTeam.github.io/qaas-docs/framework/functions/protocols/index.md)
