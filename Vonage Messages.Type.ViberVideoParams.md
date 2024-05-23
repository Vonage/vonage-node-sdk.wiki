[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / ViberVideoParams

# Type alias: ViberVideoParams

> **ViberVideoParams**: `object` & [`MessageParamsVideo`](Vonage%20Messages.Type.MessageParamsVideo.md)

Represents parameters for sending a video message via Viber with action buttons.

## Type declaration

### viberService

> **viberService**: `object` & [`ViberActionParams`](Vonage%20Messages.Type.ViberActionParams.md)

The Viber service, action parameters, and video message details.

#### Type declaration

##### duration

> **duration**: `string`

The duration of the video in seconds.

##### fileSize

> **fileSize**: `string`

The file size of the video in MB.

### video

> **video**: `object`

The details of the video message to be sent.

### video.caption?

> `optional` **caption**: `string`

The caption to be displayed with the video.

### video.thumbUrl?

> `optional` **thumbUrl**: `string`

The URL of the thumbnail image to be displayed with the video.

### video.url

> **url**: `string`

The URL of the video attachment.

## Source

[messages/lib/types/Channels/Viber/ViberVideoParams.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Channels/Viber/ViberVideoParams.ts#L10)
