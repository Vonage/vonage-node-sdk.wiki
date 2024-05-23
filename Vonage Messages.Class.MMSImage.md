[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MMSImage

# Class: MMSImage

Represents an image message for the MMS channel.

## Extends

- [`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md)

## Implements

- [`MessageParamsImage`](Vonage%20Messages.Type.MessageParamsImage.md)

## Constructors

### new MMSImage()

> **new MMSImage**(`params`): [`MMSImage`](Vonage%20Messages.Class.MMSImage.md)

Send an MMS image message.

#### Parameters

• **params**: [`MessageParamsImage`](Vonage%20Messages.Type.MessageParamsImage.md)

The parameters for creating the image message.

#### Returns

[`MMSImage`](Vonage%20Messages.Class.MMSImage.md)

#### Overrides

[`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractImageMessage.md#constructors)

#### Example

```ts
import { MMSImage } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MMSImage({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 image: {
   url: 'https://example.com/image.jpg',
   caption: 'This is an example image',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/MMS/MMSImage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/MMS/MMSImage.ts#L36)

## Properties

### channel

> **channel**: `"mms"`

#### Source

[messages/lib/classes/MMS/MMSImage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/MMS/MMSImage.ts#L13)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessageParamsImage.clientRef`

#### Inherited from

[`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractImageMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessageParamsImage.from`

#### Inherited from

[`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md).[`from`](Vonage%20Messages.Class.AbstractImageMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### image

> **image**: [`MessageImageType`](Vonage%20Messages.Type.MessageImageType.md)

#### Implementation of

`MessageParamsImage.image`

#### Inherited from

[`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md).[`image`](Vonage%20Messages.Class.AbstractImageMessage.md#image)

#### Source

[messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

***

### messageType

> **messageType**: `"image"`

#### Inherited from

[`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md).[`messageType`](Vonage%20Messages.Class.AbstractImageMessage.md#messagetype)

#### Source

[messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`MessageParamsImage.to`

#### Inherited from

[`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md).[`to`](Vonage%20Messages.Class.AbstractImageMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`MessageParamsImage.webhookUrl`

#### Inherited from

[`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md).[`webhookUrl`](Vonage%20Messages.Class.AbstractImageMessage.md#webhookurl)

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

`MessageParamsImage.webhookVersion`

#### Inherited from

[`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractImageMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
