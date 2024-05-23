[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / CallbackUrlsResponse

# Type alias: CallbackUrlsResponse

> **CallbackUrlsResponse**: `object`

Represents callback URLs for events related to a meeting room.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### recordings\_callback\_url

> **recordings\_callback\_url**: `string`

Callback URL for recordings events, overrides application-level recordings callback URL.

### rooms\_callback\_url

> **rooms\_callback\_url**: `string`

Callback URL for rooms events, overrides application-level rooms callback URL.

### sessions\_callback\_url

> **sessions\_callback\_url**: `string`

Callback URL for sessions events, overrides application-level sessions callback URL.

## Source

[meetings/lib/types/response/meetingRoomResponse.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/response/meetingRoomResponse.ts#L45)
