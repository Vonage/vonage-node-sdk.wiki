[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / CreditTransferResponsePage

# Type alias: CreditTransferResponsePage

> **CreditTransferResponsePage**: `object`

Type definition for the response representing a page of credit transfers,
which includes an array of `credit_transfers`.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### \_embedded

> **\_embedded**: `object`

An object containing an array of `credit_transfers`.

### \_embedded.credit\_transfers

> **credit\_transfers**: [`CreditTransferResponse`](Vonage%20Subaccounts.Type.CreditTransferResponse.md)[]

## Source

[subaccounts/lib/types/responses/creditTransferResponsePage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/responses/creditTransferResponsePage.ts#L11)
