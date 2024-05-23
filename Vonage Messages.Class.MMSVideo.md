[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MMSVideo

# Class: MMSVideo

Represents a video message for the MMS channel.

## Extends

- [`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md)

## Implements

- [`MessageParamsVideo`](Vonage%20Messages.Type.MessageParamsVideo.md)

## Constructors

### new MMSVideo()

> **new MMSVideo**(`params`): [`MMSVideo`](Vonage%20Messages.Class.MMSVideo.md)

Send an MMS video message.

#### Parameters

• **params**: [`MessageParamsVideo`](Vonage%20Messages.Type.MessageParamsVideo.md)

The parameters for creating the video message.

#### Returns

[`MMSVideo`](Vonage%20Messages.Class.MMSVideo.md)

#### Overrides

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractVideoMessage.md#constructors)

#### Example

```ts
import { MMSVideo } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MMSVideo({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 video: {
   url: 'https://example.com/video.mp4',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/MMS/MMSVideo.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/MMS/MMSVideo.ts#L35)

## Properties

### channel

> **channel**: `"mms"`

#### Source

[messages/lib/classes/MMS/MMSVideo.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/MMS/MMSVideo.ts#L13)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessageParamsVideo.clientRef`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractVideoMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessageParamsVideo.from`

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

`MessageParamsVideo.to`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`to`](Vonage%20Messages.Class.AbstractVideoMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### video

> **video**: [`MessageVideoType`](Vonage%20Messages.Type.MessageVideoType.md)

The video content of the message.

#### Implementation of

`MessageParamsVideo.video`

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

`MessageParamsVideo.webhookUrl`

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

`MessageParamsVideo.webhookVersion`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractVideoMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
