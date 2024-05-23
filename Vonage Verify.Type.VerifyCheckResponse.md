[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / VerifyCheckResponse

# Type alias: VerifyCheckResponse

> **VerifyCheckResponse**: `object`

Represents the response object for the Verify Check API.

## Type declaration

### currency?

> `optional` **currency**: `string`

The currency of the price.

### event\_id?

> `optional` **event\_id**: `string`

The unique identifier for the verification event.

### price?

> `optional` **price**: `string`

The price of the verification check.

### request\_id

> **request\_id**: `string`

The unique identifier for the verification request.

### status

> **status**: [`CheckStatus`](Vonage%20Verify.Enumeration.CheckStatus.md)

The status of the verification check.

## Source

[verify/lib/types/Response/VerifyCheckResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/Response/VerifyCheckResponse.ts#L6)
