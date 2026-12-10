---
id: framework.functions.protocols.sections.collection.helpers
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [framework]
keywords: [framework, reference]
summary: "Reference page for Protocols: Collection helpers."
---

<!-- Verified-against: QaaS.Framework\QaaS.Framework.Protocols\Protocols\Factories\TransactorFactory.cs -->
<!-- Verified-against: QaaS.Framework\QaaS.Framework.Protocols\Protocols\TemporalProtocol.cs -->

# Protocols: Collection helpers

> TL;DR — This page mirrors the `Collection helpers` section from [Protocols](../protocols.md) as a focused reference.

## When to use {: #when-to-use}

Use this page when you need the focused member list, signatures, and source notes for this section without scanning the full parent reference.

## C# (CAC) usage {: #c-cac-usage}

### `CreateTransactor` {: #createtransactor}

??? info "Source file, signature, and docstring"
    **Member**
    `TransactorFactory.CreateTransactor(ITransactorConfig type, ILogger logger, TimeSpan timeOut)`
    
    **Kind** `function`
    
    **Declaring Type** `TransactorFactory`
    
    **Source File** `QaaS.Framework.Protocols/Protocols/Factories/TransactorFactory.cs`
    
    **Signature**
    ```csharp
    public static ITransactor CreateTransactor(ITransactorConfig type, ILogger logger, TimeSpan timeOut)
    ```
    
    **Docstring**
    
    Creates a transactor instance based on the provided configuration type.

## Edge cases {: #edge-cases}

- This page is generated from the parent reference section; edit the source XML docs or generator when content needs to change.
- If a linked source member is renamed, regenerate the reference docs before changing prose by hand.

## See also {: #see-also}

- [Protocols](../protocols.md)
