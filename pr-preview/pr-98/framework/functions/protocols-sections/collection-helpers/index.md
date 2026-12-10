# Protocols: Collection helpers

> TL;DR — This page mirrors the `Collection helpers` section from [Protocols](https://TheSmokeTeam.github.io/qaas-docs/framework/functions/protocols/index.md) as a focused reference.

## When to use

Use this page when you need the focused member list, signatures, and source notes for this section without scanning the full parent reference.

## C# (CAC) usage

### `CreateTransactor`

Source file, signature, and docstring

**Member** `TransactorFactory.CreateTransactor(ITransactorConfig type, ILogger logger, TimeSpan timeOut)`

**Kind** `function`

**Declaring Type** `TransactorFactory`

**Source File** `QaaS.Framework.Protocols/Protocols/Factories/TransactorFactory.cs`

**Signature**

```csharp
public static ITransactor CreateTransactor(ITransactorConfig type, ILogger logger, TimeSpan timeOut)
```

**Docstring**

Creates a transactor instance based on the provided configuration type.

## Edge cases

- This page is generated from the parent reference section; edit the source XML docs or generator when content needs to change.
- If a linked source member is renamed, regenerate the reference docs before changing prose by hand.

## See also

- [Protocols](https://TheSmokeTeam.github.io/qaas-docs/framework/functions/protocols/index.md)
