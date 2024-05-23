[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / ViberImageRequest

# Type alias: ViberImageRequest

> **ViberImageRequest**: `object`

Represents a request for sending an image message via the Viber Service channel.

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

### image

> **image**: `object`

The image content to be sent, including the URL and optional caption.

### image.caption?

> `optional` **caption**: `string`

An optional caption for the image.

### image.url

> **url**: `string`

The URL of the image to be sent.

### message\_type

> **message\_type**: `"image"`

The type of the message, which is 'image' for an image message.

### to

> **to**: `string`

The recipient's identifier.

### viber\_service

> **viber\_service**: [`ViberService`](Vonage%20Messages.Type.ViberService.md)

The Viber service configuration.

## Source

[messages/lib/types/Requests/ViberImageRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/ViberImageRequest.ts#L13)
