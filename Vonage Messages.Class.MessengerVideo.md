[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MessengerVideo

# Class: MessengerVideo

Represents a video message for the Messenger channel.

## Extends

- [`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md)

## Implements

- [`MessengerVideoParams`](Vonage%20Messages.Type.MessengerVideoParams.md)

## Constructors

### new MessengerVideo()

> **new MessengerVideo**(`params`): [`MessengerVideo`](Vonage%20Messages.Class.MessengerVideo.md)

Send a video message using the Facebook Messenger channel.

#### Parameters

• **params**: [`MessengerVideoParams`](Vonage%20Messages.Type.MessengerVideoParams.md)

The parameters for creating a Messenger video message.

#### Returns

[`MessengerVideo`](Vonage%20Messages.Class.MessengerVideo.md)

#### Overrides

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractVideoMessage.md#constructors)

#### Example

```ts
import { MessagengerVideo } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MessagengerVideo({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 video: {
   url: 'https://example.com/video.mp4',
   caption: 'This is a video',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/Messenger/MessengerVideo.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L44)

## Properties

### channel

> **channel**: `"messenger"`

The channel for this message (always 'messenger').

#### Source

[messages/lib/classes/Messenger/MessengerVideo.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L16)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessengerVideoParams.clientRef`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractVideoMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessengerVideoParams.from`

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

### messenger

> **messenger**: [`MessengerType`](Vonage%20Messages.Type.MessengerType.md)

The messenger information for this message.

#### Implementation of

`MessengerVideoParams.messenger`

#### Source

[messages/lib/classes/Messenger/MessengerVideo.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Messenger/MessengerVideo.ts#L21)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`MessengerVideoParams.to`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`to`](Vonage%20Messages.Class.AbstractVideoMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### video

> **video**: [`MessageVideoType`](Vonage%20Messages.Type.MessageVideoType.md)

The video content of the message.

#### Implementation of

`MessengerVideoParams.video`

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

`MessengerVideoParams.webhookUrl`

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

`MessengerVideoParams.webhookVersion`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractVideoMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
