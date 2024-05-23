[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / RecordingOptionsResponse

# Type alias: RecordingOptionsResponse

> **RecordingOptionsResponse**: `object`

Represents recording options for a meeting room.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### auto\_record

> **auto\_record**: `boolean`

Indicates whether to automatically record all sessions in this room.

### record\_owner\_only

> **record\_owner\_only**: `boolean`

Indicates whether to record only the owner's screen or any shared screen during video.

## Source

[meetings/lib/types/response/meetingRoomResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/response/meetingRoomResponse.ts#L12)
