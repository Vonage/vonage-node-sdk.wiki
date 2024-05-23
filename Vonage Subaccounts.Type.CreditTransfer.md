[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / CreditTransfer

# Type alias: CreditTransfer

> **CreditTransfer**: `object`

Type definition representing a credit transfer, which includes properties such as `creditTransferId`, `amount`,
`from`, `to`, `reference`, and `createdAt`.

## Type declaration

### amount

> **amount**: `number`

The amount of the credit transfer.

### createdAt

> **createdAt**: `string`

The date and time when the credit transfer was executed.

### creditTransferId

> **creditTransferId**: `string`

The unique identifier for the credit transfer.

### from

> **from**: `string`

The source account from which the credit is transferred.

### reference

> **reference**: `string`

A reference for the credit transfer.

### to

> **to**: `string`

The destination account to which the credit is transferred.

## Source

[subaccounts/lib/types/creditTransfer.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/creditTransfer.ts#L5)
