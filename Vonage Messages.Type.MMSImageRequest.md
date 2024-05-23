[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MMSImageRequest

# Type alias: MMSImageRequest

> **MMSImageRequest**: `object`

Represents a request for sending an image message via the MMS (Multimedia Messaging Service) channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### channel

> **channel**: `"mms"`

The channel through which the message will be sent, which is 'mms' for MMS.

### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

### from

> **from**: `string`

The sender's phone number or identifier.

### image

> **image**: `object`

The image content of the message, including the URL of the image and an optional caption.

### image.caption?

> `optional` **caption**: `string`

An optional caption or description for the image message.

### image.url

> **url**: `string`

The URL of the image file to be sent in the message.

### message\_type

> **message\_type**: `"image"`

The type of the message, which is 'image' for an image message.

### to

> **to**: `string`

The recipient's phone number or identifier.

## Source

[messages/lib/types/Requests/MMSImageRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/MMSImageRequest.ts#L11)
