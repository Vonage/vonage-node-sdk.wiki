[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / ViberVideoRequest

# Type alias: ViberVideoRequest

> **ViberVideoRequest**: `object`

Represents a request for sending a video message via the Viber Service channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### channel

> **channel**: `"viber_service"`

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

### from

> **from**: `string`

The sender's identifier.

### message\_type

> **message\_type**: `"video"`

The type of the message, which is 'video' for a video message.

### to

> **to**: `string`

The recipient's identifier.

### viber\_service

> **viber\_service**: [`ViberService`](Vonage%20Messages.Type.ViberService.md)

The Viber service configuration.

### video

> **video**: `object`

The video content of the message, including its URL and optional caption and thumbnail URL.

### video.caption?

> `optional` **caption**: `string`

An optional caption for the video.

### video.thumb\_url?

> `optional` **thumb\_url**: `string`

An optional URL for the video's thumbnail.

### video.url

> **url**: `string`

The URL of the video.

## Source

[messages/lib/types/Requests/ViberVideoRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/ViberVideoRequest.ts#L13)
