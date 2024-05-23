[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / BroadcastUpdateConfig

# Type alias: BroadcastUpdateConfig

> **BroadcastUpdateConfig**: `object`

Interface representing the configuration for updating a broadcast.

## Type declaration

### addStream?

> `optional` **addStream**: `string`

The ID of a stream to add to the broadcast.

### broadcastId

> **broadcastId**: `string`

The ID of the broadcast to update.

### hasAudio?

> `optional` **hasAudio**: `boolean`

Whether to include audio in the broadcast.

### hasVideo?

> `optional` **hasVideo**: `boolean`

Whether to include video in the broadcast.

### removeStream?

> `optional` **removeStream**: `string`

The ID of a stream to remove from the broadcast.

## Source

[video/lib/types/BroadcastUpdateConfig.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/BroadcastUpdateConfig.ts#L4)
