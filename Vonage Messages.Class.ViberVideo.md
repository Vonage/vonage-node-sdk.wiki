[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / ViberVideo

# Class: ViberVideo

Represents a video message for the Viber Service channel.

## Extends

- [`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md)

## Implements

- [`ViberVideoParams`](Vonage%20Messages.Type.ViberVideoParams.md)

## Constructors

### new ViberVideo()

> **new ViberVideo**(`params`): [`ViberVideo`](Vonage%20Messages.Class.ViberVideo.md)

Send a video message using the Viber Service channel.

#### Parameters

• **params**: [`ViberVideoParams`](Vonage%20Messages.Type.ViberVideoParams.md)

The parameters for the ViberVideo message.

#### Returns

[`ViberVideo`](Vonage%20Messages.Class.ViberVideo.md)

#### Overrides

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractVideoMessage.md#constructors)

#### Example

```ts
import { ViberVideo } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new ViberVideo({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 video: {
   url: 'https://my-host.com/my-video.mp4',
 },
 viberService: {
   action: {
     url: 'https://my-host.com/my-path',
     text: 'My button text',
   },
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/Viber/ViberVideo.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Viber/ViberVideo.ts#L43)

## Properties

### channel

> **channel**: `"viber_service"`

#### Source

[messages/lib/classes/Viber/ViberVideo.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Viber/ViberVideo.ts#L13)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`ViberVideoParams.clientRef`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractVideoMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`ViberVideoParams.from`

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

`ViberVideoParams.to`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`to`](Vonage%20Messages.Class.AbstractVideoMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### viberService

> **viberService**: `object` & `object` & [`ViberService`](Vonage%20Messages.Type.ViberService.md)

#### Type declaration

##### duration

> **duration**: `string`

The duration of the video in seconds.

##### fileSize

> **fileSize**: `string`

The file size of the video in MB.

#### Type declaration

##### action

> **action**: [`ViberAction`](Vonage%20Messages.Type.ViberAction.md)

The action associated with the Viber message.

#### Implementation of

`ViberVideoParams.viberService`

#### Source

[messages/lib/classes/Viber/ViberVideo.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Viber/ViberVideo.ts#L14)

***

### video

> **video**: [`MessageVideoType`](Vonage%20Messages.Type.MessageVideoType.md)

The video content of the message.

#### Implementation of

`ViberVideoParams.video`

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

`ViberVideoParams.webhookUrl`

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

`ViberVideoParams.webhookVersion`

#### Inherited from

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractVideoMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
