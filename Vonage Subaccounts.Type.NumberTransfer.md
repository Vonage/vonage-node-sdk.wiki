[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / NumberTransfer

# Type alias: NumberTransfer

> **NumberTransfer**: `object`

Type definition representing a number transfer, which includes properties such as `number`, `country`, `from`, and
`to`.

## Type declaration

### country

> **country**: `string`

The two-character country code in ISO 3166-1 alpha-2 format.

### from

> **from**: `string`

The source account from which the number is transferred.

### number

> **number**: `string`

The number being transferred.

### to

> **to**: `string`

The destination account to which the number is transferred.

## Source

[subaccounts/lib/types/numberTransfer.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/numberTransfer.ts#L5)
