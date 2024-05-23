[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MessengerAudio

# Class: MessengerAudio

Represents an audio message for the Messenger channel.

## Extends

- [`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md)

## Implements

- [`MessengerAudioParams`](Vonage%20Messages.Type.MessengerAudioParams.md)

## Constructors

### new MessengerAudio()

> **new MessengerAudio**(`params`): [`MessengerAudio`](Vonage%20Messages.Class.MessengerAudio.md)

Sends an audio message to the Facebook Messenger channel.

#### Parameters

• **params**: [`MessengerAudioParams`](Vonage%20Messages.Type.MessengerAudioParams.md)

The parameters for creating a Messenger audio message.

#### Returns

[`MessengerAudio`](Vonage%20Messages.Class.MessengerAudio.md)

#### Overrides

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractAudioMessage.md#constructors)

#### Example

```ts
import { MessengerAudio } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MessengerAudio({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 audio: {
   url: 'https://example.com/audio.mp3',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/Messenger/MessengerAudio.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L43)

## Properties

### audio

> **audio**: [`MessageAudioType`](Vonage%20Messages.Type.MessageAudioType.md)

#### Implementation of

`MessengerAudioParams.audio`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`audio`](Vonage%20Messages.Class.AbstractAudioMessage.md#audio)

#### Source

[messages/lib/classes/AbstractAudioMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractAudioMessage.ts#L13)

***

### channel

> **channel**: `"messenger"`

The channel for this message (always 'messenger').

#### Source

[messages/lib/classes/Messenger/MessengerAudio.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L16)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessengerAudioParams.clientRef`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractAudioMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessengerAudioParams.from`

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

### messenger

> **messenger**: [`MessengerType`](Vonage%20Messages.Type.MessengerType.md)

The messenger information for this message.

#### Implementation of

`MessengerAudioParams.messenger`

#### Source

[messages/lib/classes/Messenger/MessengerAudio.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Messenger/MessengerAudio.ts#L21)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`MessengerAudioParams.to`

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

`MessengerAudioParams.webhookUrl`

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

`MessengerAudioParams.webhookVersion`

#### Inherited from

[`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractAudioMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
