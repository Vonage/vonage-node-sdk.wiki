[**Vonage Redact**](Vonage%20Redact/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Redact](Vonage%20Redact/README.md) / TransactionRequest

# Interface: TransactionRequest

Represents a request to redact a specific message.

## Properties

### id

> **id**: `string`

The transaction ID to redact.

#### Source

[redact/lib/interfaces/request/transactionRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/redact/lib/interfaces/request/transactionRequest.ts#L10)

***

### product

> **product**: [`ProductType`](Vonage%20Redact.Enumeration.ProductType.md)

Product name that the ID provided relates to.
Must be one of: sms, voice, number-insight, verify, verify-sdk, messages.

#### Source

[redact/lib/interfaces/request/transactionRequest.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/redact/lib/interfaces/request/transactionRequest.ts#L16)

***

### type

> **type**: [`Type`](Vonage%20Redact.Enumeration.Type.md)

Required if redacting SMS data. Must be one of: inbound, outbound.

#### Source

[redact/lib/interfaces/request/transactionRequest.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/redact/lib/interfaces/request/transactionRequest.ts#L21)
