[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / VerifySearch

# Type alias: VerifySearch

> **VerifySearch**: `Omit`\<[`VerifySearchResponse`](Vonage%20Verify.Type.VerifySearchResponse.md), `"checks"`\> & `object`

Represents the response for a Verify search operation.

## Type declaration

### accountId

> **accountId**: `string`

The Vonage account ID associated with the request.

### checks

> **checks**: [`VerifySearchCheck`](Vonage%20Verify.Type.VerifySearchCheck.md)[]

The list of verification checks made for this verification and
their outcomes.

### dateFinalized

> **dateFinalized**: `string`

The date and time the verification request was completed in the
format 'YYYY-MM-DD HH:MM:SS'.

### dateSubmitted

> **dateSubmitted**: `string`

The date and time the verification request was submitted in the
format 'YYYY-MM-DD HH:MM:SS'.

### estimatedPriceMessagesSent

> **estimatedPriceMessagesSent**: `string`

The estimated cost of messages sent during the verification process.

### firstEventDate?

> `optional` **firstEventDate**: `string`

(Optional) The time the first verification attempt was made in the
format 'YYYY-MM-DD HH:MM:SS'.

### lastEventDate?

> `optional` **lastEventDate**: `string`

(Optional) The time the last verification attempt was made in the
format 'YYYY-MM-DD HH:MM:SS'.

### requestId

> **requestId**: `string`

The unique identifier for the Verify request.

### senderId

> **senderId**: `string`

The sender ID provided in the Verify request.

## Source

[verify/lib/types/VerifySearch.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerifySearch.ts#L7)
