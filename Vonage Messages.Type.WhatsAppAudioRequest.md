[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppAudioRequest

# Type alias: WhatsAppAudioRequest

> **WhatsAppAudioRequest**: `object`

Represents a request for sending an audio message via the WhatsApp channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### audio

> **audio**: `object`

The audio content of the message, including its URL.

### audio.url

> **url**: `string`

The URL of the audio.

### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

### from

> **from**: `string`

The sender's identifier.

### message\_type

> **message\_type**: `"audio"`

The type of the message, which is 'audio' for an audio message.

### to

> **to**: `string`

The recipient's identifier.

## Source

[messages/lib/types/Requests/WhatsAppAudioRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/WhatsAppAudioRequest.ts#L11)
