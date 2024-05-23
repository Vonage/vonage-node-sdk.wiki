[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / VerifySearchResponse

# Type alias: VerifySearchResponse

> **VerifySearchResponse**: `object`

Represents the response for a Verify search operation.

## Type declaration

### account\_id

> **account\_id**: `string`

The account ID associated with the request.

### checks

> **checks**: [`SearchCheckInformationResponse`](Vonage%20Verify.Type.SearchCheckInformationResponse.md)[]

The list of checks made for this verification and their outcomes.

### currency

> **currency**: `string`

The currency code.

### date\_finalized

> **date\_finalized**: `string`

The date and time the verification request was completed.

### date\_submitted

> **date\_submitted**: `string`

The date and time the verification request was submitted.

### estimated\_price\_messages\_sent

> **estimated\_price\_messages\_sent**: `string`

The estimated cost of messages sent for the verification process.

### events

> **events**: [`SearchEventInformationResponse`](Vonage%20Verify.Type.SearchEventInformationResponse.md)[]

The events that have taken place to verify this number, and their
unique identifiers.

### first\_event\_date

> **first\_event\_date**: `string`

The time the first verification attempt was made.

### last\_event\_date

> **last\_event\_date**: `string`

The time the last verification attempt was made.

### number

> **number**: `string`

The phone number this verification request was used for.

### price

> **price**: `string`

The cost incurred for this verification request.

### request\_id

> **request\_id**: `string`

The unique identifier for the Verify request.

### sender\_id

> **sender\_id**: `string`

The sender ID provided in the Verify request.

### status

> **status**: [`SearchStatus`](Vonage%20Verify.Enumeration.SearchStatus.md)

The status code indicating the outcome of the search operation.

## Source

[verify/lib/types/Response/VerifySearchResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/Response/VerifySearchResponse.ts#L8)
