[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppVideo

# Class: WhatsAppVideo

Represents a video message for WhatsApp.

## Extends

- [`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md)

## Implements

- [`WhatsAppVideoParams`](Vonage%20Messages.Type.WhatsAppVideoParams.md)

## Constructors

### new WhatsAppVideo()

> **new WhatsAppVideo**(`params`): [`WhatsAppVideo`](Vonage%20Messages.Class.WhatsAppVideo.md)

Sends a video message to a WhatsApp user.

#### Parameters

• **params**: [`WhatsAppVideoParams`](Vonage%20Messages.Type.WhatsAppVideoParams.md)

The parameters for creating a WhatsApp video message.

#### Returns

[`WhatsAppVideo`](Vonage%20Messages.Class.WhatsAppVideo.md)

#### Overrides

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractVideoMessage.md#constructors)

#### Example

```ts
import { WhatsAppVideo } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppVideo({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 video: {
   url: 'https://example.com/video.mp4',
   caption: 'This is a video message',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/WhatsApp/WhatsAppVideo.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L38)

## Properties

### channel

> **channel**: `"whatsapp"`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppVideo.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L13)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`WhatsAppVideoParams.clientRef`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractVideoMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### context?

> `optional` **context**: [`WhatsAppContext`](Vonage%20Messages.Type.WhatsAppContext.md)

#### Implementation of

`WhatsAppVideoParams.context`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppVideo.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppVideo.ts#L15)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`WhatsAppVideoParams.from`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`from`](Vonage%20Messages.Class.AbstractVideoMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### messageType

> **messageType**: `"video"`

The type of message, which is 'video' for video messages.

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`messageType`](Vonage%20Messages.Class.AbstractVideoMessage.md#messagetype)

#### Source

[messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`WhatsAppVideoParams.to`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`to`](Vonage%20Messages.Class.AbstractVideoMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### video

> **video**: [`MessageVideoType`](Vonage%20Messages.Type.MessageVideoType.md)

The video content of the message.

#### Implementation of

`WhatsAppVideoParams.video`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`video`](Vonage%20Messages.Class.AbstractVideoMessage.md#video)

#### Source

[messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`WhatsAppVideoParams.webhookUrl`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`webhookUrl`](Vonage%20Messages.Class.AbstractVideoMessage.md#webhookurl)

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

`WhatsAppVideoParams.webhookVersion`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractVideoMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
