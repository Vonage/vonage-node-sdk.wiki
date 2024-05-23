[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / BalanceTransferResponse

# Type alias: BalanceTransferResponse

> **BalanceTransferResponse**: `object` & `Omit`\<[`BalanceTransfer`](Vonage%20Subaccounts.Type.BalanceTransfer.md), `"balanceTransferId"` \| `"createdAt"`\>

Type definition for the response representing a balance transfer, which includes properties such as
`balance_transfer_id` and `created_at`. This type combines properties from the balance transfer response with the
properties of a `BalanceTransfer` (excluding specific properties).

## Remarks

Vonage API's will return information using `snake_case`. This represents the pure response before the client will
transform the keys into `camelCase`.

## Type declaration

### balance\_transfer\_id

> **balance\_transfer\_id**: `string`

The unique identifier for the balance transfer.

### created\_at

> **created\_at**: `string`

The date and time when the balance transfer was executed.

## Source

[subaccounts/lib/types/responses/balanceTransferResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/responses/balanceTransferResponse.ts#L12)
