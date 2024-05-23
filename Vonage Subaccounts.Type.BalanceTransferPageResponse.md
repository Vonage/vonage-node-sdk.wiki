[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / BalanceTransferPageResponse

# Type alias: BalanceTransferPageResponse

> **BalanceTransferPageResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Type definition for the response representing a page of balance transfers,
which includes an array of `balance_transfers` and APILinks.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### \_embedded

> **\_embedded**: `object`

An object containing an array of `balance_transfers`.

### \_embedded.balance\_transfers

> **balance\_transfers**: [`BalanceTransferResponse`](Vonage%20Subaccounts.Type.BalanceTransferResponse.md)[]

## Source

[subaccounts/lib/types/responses/balanceTransferPageResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/responses/balanceTransferPageResponse.ts#L12)
