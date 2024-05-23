[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CallDetailResponse

# Type alias: CallDetailResponse

> **CallDetailResponse**: `object` & `Omit`\<[`CallDetail`](Vonage%20Voice.Type.CallDetail.md), `"conversationUUID"` \| `"startTime"` \| `"endTime"` \| `"to"` \| `"from"`\> & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents the response for retrieving call details.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### conversation\_uuid

> **conversation\_uuid**: `string`

The UUID of the conversation associated with the call.

### end\_time

> **end\_time**: `string`

The end time of the call.

### start\_time

> **start\_time**: `string`

The start time of the call.

### to

> **to**: [`CallEndpointResponse`](Vonage%20Voice.Type.CallEndpointResponse.md)

Information about the recipient (callee) of the call.

## Source

[voice/lib/types/Responses/CallDetailResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Responses/CallDetailResponse.ts#L12)
