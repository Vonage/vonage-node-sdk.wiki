[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CallPageResponse

# Type alias: CallPageResponse

> **CallPageResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents the response for a page of call details, including information
about the page itself and an array of call details.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### \_embedded

> **\_embedded**: `object`

An embedded object containing an array of call details.

### \_embedded.calls

> **calls**: [`CallDetailResponse`](Vonage%20Voice.Type.CallDetailResponse.md)[]

An array of call details.

### count

> **count**: `number`

The total count of call details in the response.

### page\_size

> **page\_size**: `number`

The number of call details per page.

### record\_index

> **record\_index**: `number`

The index of the first call detail in the current page.

## Source

[voice/lib/types/Responses/CallPageResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Responses/CallPageResponse.ts#L12)
