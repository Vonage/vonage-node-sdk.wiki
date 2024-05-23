[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / BalanceTransferParameters

# Type alias: BalanceTransferParameters

> **BalanceTransferParameters**: `object`

Type definition for parameters used to transfer balance between accounts.

## Type declaration

### amount

> **amount**: `string`

The amount of balance to transfer.

### from

> **from**: `string`

The account ID from which the balance is transferred.

### reference?

> `optional` **reference**: `string`

(Optional) A reference for the balance transfer.

### to

> **to**: `string`

The account ID to which the balance is transferred.

## Source

[subaccounts/lib/types/parameters/balanceTransferParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/parameters/balanceTransferParameters.ts#L4)
