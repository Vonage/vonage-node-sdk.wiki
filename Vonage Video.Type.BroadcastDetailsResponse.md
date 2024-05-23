[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / BroadcastDetailsResponse

# Type alias: BroadcastDetailsResponse

> **BroadcastDetailsResponse**: `object`

Represents the response containing details about a live streaming broadcast.

## Type declaration

### applicationId

> **applicationId**: `string`

The Vonage Application UUID.

### broadcastUrls

> **broadcastUrls**: `object`

An object containing details about the HLS and RTMP broadcasts.

### broadcastUrls.hls?

> `optional` **hls**: `string`

The URL for the HLS broadcast.

### broadcastUrls.rtmp

> **rtmp**: [`RTMPStream`](Vonage%20Video.Type.RTMPStream.md)[]

An array of RTMP streams.

### createdAt

> **createdAt**: `number`

The time the broadcast started, expressed in milliseconds since the Unix epoch (January 1, 1970, 00:00:00 UTC).

### hasAudio

> **hasAudio**: `boolean`

Indicates whether the broadcast has audio.

### hasVideo

> **hasVideo**: `boolean`

Indicates whether the broadcast has video.

### id

> **id**: `string`

The unique ID for the broadcast.

### maxBitrate?

> `optional` **maxBitrate**: `number`

The maximum bitrate for the stream.

### maxDuration?

> `optional` **maxDuration**: `number`

The maximum duration for the broadcast (if one was set), in seconds.

### multiBroadcasTag?

> `optional` **multiBroadcasTag**: `string`

The unique tag for simultaneous broadcasts (if one was set).

### resolution?

> `optional` **resolution**: [`Resolution`](Vonage%20Video.Enumeration.Resolution.md)

The resolution of the broadcast, if set.

### sessionId

> **sessionId**: `string`

The Vonage Video session ID associated with the broadcast.

### settings?

> `optional` **settings**: `object`

An object containing settings for HLS.

### settings.hls?

> `optional` **hls**: [`HlsSettings`](Vonage%20Video.Type.HlsSettings.md)

HLS settings.

### streamMode

> **streamMode**: [`StreamMode`](Vonage%20Video.Enumeration.StreamMode.md)

The stream mode for the broadcast.

### updatedAt

> **updatedAt**: `number`

The timestamp when the broadcast was last updated, expressed in milliseconds since the Unix epoch.

## Source

[video/lib/types/Response/BroadcastDetailsResponse.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/Response/BroadcastDetailsResponse.ts#L17)
