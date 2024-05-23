[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MMSAudioRequest

# Type alias: MMSAudioRequest

> **MMSAudioRequest**: `object`

Represents a request for sending an audio message via the MMS (Multimedia Messaging Service) channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### audio

> **audio**: `object`

The audio content of the message, including the URL of the audio and an optional caption.

### audio.caption?

> `optional` **caption**: `string`

An optional caption or description for the audio message.

### audio.url

> **url**: `string`

The URL of the audio file to be sent in the message.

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

> **message\_type**: `"audio"`

The type of the message, which is 'audio' for an audio message.

### to

> **to**: `string`

The recipient's phone number or identifier.

## Source

[messages/lib/types/Requests/MMSAudioRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/MMSAudioRequest.ts#L11)
