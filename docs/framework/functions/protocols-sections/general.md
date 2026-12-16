---
id: framework.functions.protocols.sections.general
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [framework]
keywords: [framework, reference]
summary: "Reference page for Protocols: General."
---

<!-- Verified-against: QaaS.Framework\QaaS.Framework.Protocols\Protocols\Factories\TransactorFactory.cs -->
<!-- Verified-against: QaaS.Framework\QaaS.Framework.Protocols\Protocols\TemporalProtocol.cs -->

# Protocols: General

> TL;DR — This page mirrors the `General` section from [Protocols](../protocols.md) as a focused reference.

## When to use {: #when-to-use}

Use this page when you need the focused member list, signatures, and source notes for this section without scanning the full parent reference.

## C# (CAC) usage {: #c-cac-usage}

### `Transact` {: #transact}

??? info "Source file, signature, and docstring"
    **Member**
    `TemporalProtocol.Transact(Data<object> dataToSend)`
    
    **Kind** `function`
    
    **Declaring Type** `TemporalProtocol`
    
    **Source File** `QaaS.Framework.Protocols/Protocols/TemporalProtocol.cs`
    
    **Signature**
    ```csharp
    public Tuple<DetailedData<object>, DetailedData<object>?> Transact(Data<object> dataToSend)
    ```
    
    **Docstring**
    
    Passes a TemporalActivityArguments pair as two arguments. Other bodies, including arrays and null, supply one argument.

## Edge cases {: #edge-cases}

- This page is generated from the parent reference section; edit the source XML docs or generator when content needs to change.
- If a linked source member is renamed, regenerate the reference docs before changing prose by hand.

## See also {: #see-also}

- [Protocols](../protocols.md)
