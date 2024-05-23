[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppAudio

# Class: WhatsAppAudio

Represents an audio message for WhatsApp.

## Extends

- [`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md)

## Implements

- [`WhatsAppAudioParams`](Vonage%20Messages.Type.WhatsAppAudioParams.md)

## Constructors

### new WhatsAppAudio()

> **new WhatsAppAudio**(`params`): [`WhatsAppAudio`](Vonage%20Messages.Class.WhatsAppAudio.md)

Sends an audio message to a WhatsApp user.

#### Parameters

• **params**: [`WhatsAppAudioParams`](Vonage%20Messages.Type.WhatsAppAudioParams.md)

The parameters for creating a WhatsApp audio message.

#### Returns

[`WhatsAppAudio`](Vonage%20Messages.Class.WhatsAppAudio.md)

#### Overrides

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractAudioMessage.md#constructors)

#### Example

```ts
import { WhatsAppAudio } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppAudio({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 audio: {
   url: 'https://example.com/audio.mp3',
   caption: 'This is an audio message',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/WhatsApp/WhatsAppAudio.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L37)

## Properties

### audio

> **audio**: [`MessageAudioType`](Vonage%20Messages.Type.MessageAudioType.md)

#### Implementation of

`WhatsAppAudioParams.audio`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`audio`](Vonage%20Messages.Class.AbstractAudioMessage.md#audio)

#### Source

[messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

***

### channel

> **channel**: `"whatsapp"`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppAudio.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L13)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`WhatsAppAudioParams.clientRef`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractAudioMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### context?

> `optional` **context**: [`WhatsAppContext`](Vonage%20Messages.Type.WhatsAppContext.md)

#### Implementation of

`WhatsAppAudioParams.context`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppAudio.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppAudio.ts#L15)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`WhatsAppAudioParams.from`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`from`](Vonage%20Messages.Class.AbstractAudioMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### messageType

> **messageType**: `"audio"`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`messageType`](Vonage%20Messages.Class.AbstractAudioMessage.md#messagetype)

#### Source

[messages/lib/classes/AbstractAudioMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractAudioMessage.ts#L12)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`WhatsAppAudioParams.to`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`to`](Vonage%20Messages.Class.AbstractAudioMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`WhatsAppAudioParams.webhookUrl`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`webhookUrl`](Vonage%20Messages.Class.AbstractAudioMessage.md#webhookurl)

#### Source

[messages/lib/classes/AbstractMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L27)

***

### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

#### Implementation of

`WhatsAppAudioParams.webhookVersion`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractAudioMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
