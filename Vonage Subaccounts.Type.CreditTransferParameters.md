[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / CreditTransferParameters

# Type alias: CreditTransferParameters

> **CreditTransferParameters**: `object`

Type definition for parameters used to perform a credit transfer between accounts.

## Type declaration

### amount

> **amount**: `string`

The amount of credit to transfer.

### from

> **from**: `string`

The account ID from which the credit is transferred.

### reference?

> `optional` **reference**: `string`

(Optional) A reference for the credit transfer.

### to

> **to**: `string`

The account ID to which the credit is transferred.

## Source

[subaccounts/lib/types/parameters/creditTransferParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/parameters/creditTransferParameters.ts#L4)
