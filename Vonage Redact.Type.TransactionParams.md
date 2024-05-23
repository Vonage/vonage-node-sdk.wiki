[**Vonage Redact**](Vonage%20Redact/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Redact](Vonage%20Redact/README.md) / TransactionParams

# Type alias: TransactionParams

> **TransactionParams**: `object`

Represents parameters for a transaction redaction request.

## Type declaration

### id

> **id**: `string`

The transaction ID to redact.

### product

> **product**: [`ProductType`](Vonage%20Redact.Enumeration.ProductType.md)

Product name that the ID provided relates to.
Must be one of: sms, voice, number-insight, verify, verify-sdk, messages.

### type

> **type**: [`Type`](Vonage%20Redact.Enumeration.Type.md)

Required if redacting SMS data. Must be one of: inbound, outbound.

## Source

[redact/lib/types/transactionParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/redact/lib/types/transactionParams.ts#L6)
