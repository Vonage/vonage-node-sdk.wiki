[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / CreditTransferListParameters

# Type alias: CreditTransferListParameters

> **CreditTransferListParameters**: `object`

Type definition for parameters used to retrieve a list of credit transfers for a primary account.

## Type declaration

### endDate?

> `optional` **endDate**: `string`

(Optional) The end date of the retrieval period. If absent, all transfers until now are returned.

### startDate

> **startDate**: `string`

The start date of the retrieval period.

### sub?

> `optional` **sub**: `string`

(Optional) Subaccount to filter by. You may send this multiple times to filter on multiple subaccounts.

## Source

[subaccounts/lib/types/parameters/creditTransferListParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/parameters/creditTransferListParameters.ts#L4)
