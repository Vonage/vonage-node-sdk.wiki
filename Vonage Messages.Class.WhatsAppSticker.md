[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppSticker

# Class: WhatsAppSticker

Represents a sticker message for WhatsApp.

## Extends

- [`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md)

## Implements

- [`WhatsAppStickerParams`](Vonage%20Messages.Type.WhatsAppStickerParams.md)

## Constructors

### new WhatsAppSticker()

> **new WhatsAppSticker**(`params`): [`WhatsAppSticker`](Vonage%20Messages.Class.WhatsAppSticker.md)

Send a sticker message to a WhatsApp user.

#### Parameters

• **params**: [`WhatsAppStickerParams`](Vonage%20Messages.Type.WhatsAppStickerParams.md)

The parameters for creating a WhatsApp sticker message.

#### Returns

[`WhatsAppSticker`](Vonage%20Messages.Class.WhatsAppSticker.md)

#### Overrides

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractMessage.md#constructors)

#### Examples

Send a sticker message with a sticker ID:
```ts
import { WhatsAppSticker } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppSticker({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 sticker: {
   id: '0-0',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

Send a sticker message with a sticker URL:
```ts
import { WhatsAppSticker } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppSticker({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 sticker: {
   url: 'https://example.com/sticker.png',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L62)

## Properties

### channel

> **channel**: `"whatsapp"`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L18)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`WhatsAppStickerParams.clientRef`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### context?

> `optional` **context**: [`WhatsAppContext`](Vonage%20Messages.Type.WhatsAppContext.md)

#### Implementation of

`WhatsAppStickerParams.context`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L22)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`WhatsAppStickerParams.from`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`from`](Vonage%20Messages.Class.AbstractMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### messageType

> **messageType**: `"sticker"`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L19)

***

### sticker

> **sticker**: [`WhatsAppStickerIdType`](Vonage%20Messages.Type.WhatsAppStickerIdType.md) \| [`WhatsAppStickerUrlType`](Vonage%20Messages.Type.WhatsAppStickerUrlType.md)

#### Implementation of

`WhatsAppStickerParams.sticker`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppSticker.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppSticker.ts#L20)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`WhatsAppStickerParams.to`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`to`](Vonage%20Messages.Class.AbstractMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`WhatsAppStickerParams.webhookUrl`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`webhookUrl`](Vonage%20Messages.Class.AbstractMessage.md#webhookurl)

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

`WhatsAppStickerParams.webhookVersion`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
