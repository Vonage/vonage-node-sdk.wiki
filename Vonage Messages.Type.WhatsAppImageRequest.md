[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppImageRequest

# Type alias: WhatsAppImageRequest

> **WhatsAppImageRequest**: `object`

Represents a request for sending an image message via the WhatsApp channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

### from

> **from**: `string`

The sender's identifier.

### image

> **image**: `object`

The image content of the message, including the URL of the image and an optional caption.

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

## Source

[messages/lib/types/Requests/WhatsAppImageRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/WhatsAppImageRequest.ts#L11)
