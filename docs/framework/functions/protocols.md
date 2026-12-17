---
id: framework.functions.protocols
type: reference
status: stable
since: 2.0.0
last_verified: 2026-05-27
applies_to: [framework]
keywords: [framework, reference]
summary: "Reference page for Protocols."
---

<!-- Verified-against: QaaS.Framework\QaaS.Framework.Protocols\Protocols\Factories\TransactorFactory.cs -->
<!-- Verified-against: QaaS.Framework\QaaS.Framework.Protocols\Protocols\TemporalProtocol.cs -->

# Protocols

> TL;DR — This page lists the public Framework functions in the `Protocols` category.

## When to use {: #when-to-use}

Use this page when you need source-backed signatures, declaring types, and XML doc comments for this function category.

Each entry uses the short function name as the table-of-contents label. Expand an entry to inspect its source file, signature, and XML doc comments.

The functions on this page are grouped by responsibility so related operations stay together.

## Collection helpers {: #collection-helpers}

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

## General {: #general}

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

## See also {: #see-also}

- [Framework Functions](index.md)
