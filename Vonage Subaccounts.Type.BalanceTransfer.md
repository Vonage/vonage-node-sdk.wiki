[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / BalanceTransfer

# Type alias: BalanceTransfer

> **BalanceTransfer**: `object`

Type definition representing a balance transfer, which includes properties
such as `balanceTransferId`, `amount`, `from`, `to`, `reference`, and `createdAt`.

## Type declaration

### amount

> **amount**: `number`

The amount of the balance transfer.

### balanceTransferId

> **balanceTransferId**: `string`

The unique identifier for the balance transfer.

### createdAt

> **createdAt**: `string`

The date and time when the balance transfer was executed.

### from

> **from**: `string`

The source account from which the balance is transferred.

### reference

> **reference**: `string`

A reference for the balance transfer.

### to

> **to**: `string`

The destination account to which the balance is transferred.

## Source

[subaccounts/lib/types/balanceTransfer.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/balanceTransfer.ts#L5)
