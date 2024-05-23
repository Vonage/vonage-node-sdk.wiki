[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / BroadcastConfig

# Type alias: BroadcastConfig

> **BroadcastConfig**: `object`

Interface representing configuration options for a live streaming broadcast.

## Type declaration

### hasAudio?

> `optional` **hasAudio**: `boolean`

Whether the broadcast has audio.

### hasVideo?

> `optional` **hasVideo**: `boolean`

Whether the broadcast has video.

### layout?

> `optional` **layout**: [`LayoutType`](Vonage%20Video.Enumeration.LayoutType.md)

The layout type for the broadcast.

### maxBitrate?

> `optional` **maxBitrate**: `number`

The maximum bitrate for the stream.

### maxDuration?

> `optional` **maxDuration**: `number`

The maximum duration for the broadcast, in seconds. The broadcast will
automatically stop when the maximum duration is reached.

### multiBroadcastTag?

> `optional` **multiBroadcastTag**: `string`

The unique tag for simultaneous broadcasts (if one was set).

### outputs

> **outputs**: [`BroadcastOutputs`](Vonage%20Video.Type.BroadcastOutputs.md)

Configuration options for different types of broadcast streams (HLS and RTMP).

### resolution?

> `optional` **resolution**: [`Resolution`](Vonage%20Video.Enumeration.Resolution.md)

The resolution of the broadcast.

### streamMode?

> `optional` **streamMode**: [`StreamMode`](Vonage%20Video.Enumeration.StreamMode.md)

The stream mode for the broadcast.

## Source

[video/lib/types/BroadcastConfig.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/BroadcastConfig.ts#L37)
