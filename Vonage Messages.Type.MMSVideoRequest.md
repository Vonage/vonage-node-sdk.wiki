[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MMSVideoRequest

# Type alias: MMSVideoRequest

> **MMSVideoRequest**: `object`

Represents a request for sending a video message via the MMS (Multimedia Messaging Service) channel.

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

### message\_type

> **message\_type**: `"video"`

The type of the message, which is 'video' for a video message.

### to

> **to**: `string`

The recipient's phone number or identifier.

### video

> **video**: `object`

The video content of the message, including the URL of the video file and an optional caption.

### video.caption?

> `optional` **caption**: `string`

An optional caption for the video.

### video.url

> **url**: `string`

The URL of the video file to be sent in the message.

## Source

[messages/lib/types/Requests/MMSVideoRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/MMSVideoRequest.ts#L11)
