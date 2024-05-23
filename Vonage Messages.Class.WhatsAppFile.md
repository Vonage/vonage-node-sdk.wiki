[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppFile

# Class: WhatsAppFile

Represents a file message for WhatsApp.

## Extends

- [`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md)

## Implements

- [`WhatsAppFileParams`](Vonage%20Messages.Type.WhatsAppFileParams.md)

## Constructors

### new WhatsAppFile()

> **new WhatsAppFile**(`params`): [`WhatsAppFile`](Vonage%20Messages.Class.WhatsAppFile.md)

Send a WhatsApp file message.

#### Parameters

• **params**: [`WhatsAppFileParams`](Vonage%20Messages.Type.WhatsAppFileParams.md)

The parameters for creating a WhatsApp file message.

#### Returns

[`WhatsAppFile`](Vonage%20Messages.Class.WhatsAppFile.md)

#### Overrides

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractFileMessage.md#constructors)

#### Example

```ts
import { WhatsAppFile } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppFile({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 file: {
   url: 'https://example.com/image.jpg',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/WhatsApp/WhatsAppFile.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L38)

## Properties

### channel

> **channel**: [`Channels`](Vonage%20Messages.Enumeration.Channels.md) = `Channels.WHATSAPP`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppFile.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L14)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`WhatsAppFileParams.clientRef`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractFileMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### context?

> `optional` **context**: [`WhatsAppContext`](Vonage%20Messages.Type.WhatsAppContext.md)

#### Implementation of

`WhatsAppFileParams.context`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppFile.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppFile.ts#L16)

***

### file

> **file**: [`MessageFileType`](Vonage%20Messages.Type.MessageFileType.md)

#### Implementation of

`WhatsAppFileParams.file`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`file`](Vonage%20Messages.Class.AbstractFileMessage.md#file)

#### Source

[messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`WhatsAppFileParams.from`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`from`](Vonage%20Messages.Class.AbstractFileMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### messageType

> **messageType**: `"file"`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`messageType`](Vonage%20Messages.Class.AbstractFileMessage.md#messagetype)

#### Source

[messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`WhatsAppFileParams.to`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`to`](Vonage%20Messages.Class.AbstractFileMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`WhatsAppFileParams.webhookUrl`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`webhookUrl`](Vonage%20Messages.Class.AbstractFileMessage.md#webhookurl)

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

`WhatsAppFileParams.webhookVersion`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractFileMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
