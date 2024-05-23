[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / AvailableFeaturesResponse

# Type alias: AvailableFeaturesResponse

> **AvailableFeaturesResponse**: `object`

Represents available features in the user interface of a meeting room.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### is\_captions\_available

> **is\_captions\_available**: `boolean`

Determine if captions are available in the UI.

### is\_chat\_available

> **is\_chat\_available**: `boolean`

Determine if the chat feature is available in the UI.

### is\_locale\_switcher\_available

> **is\_locale\_switcher\_available**: `boolean`

Determine if the locale switcher is available in the UI.

### is\_recording\_available

> **is\_recording\_available**: `boolean`

Determine if the recording feature is available in the UI.

### is\_whiteboard\_available

> **is\_whiteboard\_available**: `boolean`

Determine if the whiteboard feature is available in the UI.

## Source

[meetings/lib/types/response/meetingRoomResponse.ts:69](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/response/meetingRoomResponse.ts#L69)
