[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MessengerAudioRequest

# Type alias: MessengerAudioRequest

> **MessengerAudioRequest**: `object`

Represents a request to send an audio message via the Messenger channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure request structure before it's transformed into `snake_case` for the API call.

## Type declaration

### audio

> **audio**: `object`

The audio content of the message, including the URL of the audio file.

### audio.url

> **url**: `string`

The URL of the audio file.

### channel

> **channel**: `"messenger"`

The channel for sending the message, which is set to 'messenger'.

### client\_ref

> **client\_ref**: `string`

A client reference string for tracking the message.

### from

> **from**: `string`

The sender of the message.

### message\_type

> **message\_type**: `"audio"`

The message type, which is set to 'audio' for an audio message.

### messenger

> **messenger**: [`MessengerType`](Vonage%20Messages.Type.MessengerType.md)

Additional details about the Messenger message type.

### to

> **to**: `string`

The recipient of the message.

## Source

[messages/lib/types/Requests/MessengerAudioRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/MessengerAudioRequest.ts#L13)
