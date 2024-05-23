[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / VerifyCheck

# Type alias: VerifyCheck

> **VerifyCheck**: [`VerifyRequestResponse`](Vonage%20Verify.Type.VerifyRequestResponse.md) & `object`

Represents a Verify Check response.

## Type declaration

### errorText?

> `optional` **errorText**: `string`

The error message, if any, associated with the Verify Check.

### estimatedPriceMessagesSent?

> `optional` **estimatedPriceMessagesSent**: `string`

The estimated price for the messages sent during the Verify Check.

### eventId?

> `optional` **eventId**: `string`

The unique identifier for the Verify event.

### requestId

> **requestId**: `string`

The unique identifier for the Verify request.

## Source

[verify/lib/types/VerifyCheck.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerifyCheck.ts#L6)
