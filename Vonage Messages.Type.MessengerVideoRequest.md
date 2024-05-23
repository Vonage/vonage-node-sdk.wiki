[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MessengerVideoRequest

# Type alias: MessengerVideoRequest

> **MessengerVideoRequest**: `object`

Represents a request for sending a video message via the Messenger channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### channel

> **channel**: `"messenger"`

The channel through which the message will be sent, which is 'messenger' for Messenger.

### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

### from

> **from**: `string`

The sender's phone number or identifier.

### message\_type

> **message\_type**: `"video"`

The type of the message, which is 'video' for a video message.

### messenger

> **messenger**: [`MessengerType`](Vonage%20Messages.Type.MessengerType.md)

Additional information specific to the Messenger channel.

### to

> **to**: `string`

The recipient's phone number or identifier.

### video

> **video**: `object`

The video content of the message.

### video.url

> **url**: `string`

The URL of the video to be sent in the message.

## Source

[messages/lib/types/Requests/MessengerVideoRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/MessengerVideoRequest.ts#L13)
