[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / CreditTransferResponse

# Type alias: CreditTransferResponse

> **CreditTransferResponse**: `object` & `Omit`\<[`CreditTransfer`](Vonage%20Subaccounts.Type.CreditTransfer.md), `"creditTransferId"` \| `"createdAt"`\>

Type definition for the response representing a credit transfer, which
includes properties such as `credit_transfer_id` and `created_at`. This type
combines properties from the credit transfer response with the properties of
a `CreditTransfer` (excluding specific properties).

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### created\_at

> **created\_at**: `string`

The date and time when the credit transfer was executed.

### credit\_transfer\_id

> **credit\_transfer\_id**: `string`

The unique identifier for the credit transfer.

## Source

[subaccounts/lib/types/responses/creditTransferResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/types/responses/creditTransferResponse.ts#L13)
