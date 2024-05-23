[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppText

# Class: WhatsAppText

Represents a text message for WhatsApp.

## Extends

- [`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md)

## Implements

- [`WhatsAppTextParams`](Vonage%20Messages.Type.WhatsAppTextParams.md)

## Constructors

### new WhatsAppText()

> **new WhatsAppText**(`params`): [`WhatsAppText`](Vonage%20Messages.Class.WhatsAppText.md)

Send a WhatsApp text message.

#### Parameters

• **params**: [`WhatsAppTextParams`](Vonage%20Messages.Type.WhatsAppTextParams.md)

The parameters for creating a WhatsApp text message.

#### Returns

[`WhatsAppText`](Vonage%20Messages.Class.WhatsAppText.md)

#### Overrides

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractTextMessage.md#constructors)

#### Example

```ts
import { WhatsAppText } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppText({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/WhatsApp/WhatsAppText.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L34)

## Properties

### channel

> **channel**: `"whatsapp"`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppText.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L13)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`WhatsAppTextParams.clientRef`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractTextMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### context?

> `optional` **context**: [`WhatsAppContext`](Vonage%20Messages.Type.WhatsAppContext.md)

#### Implementation of

`WhatsAppTextParams.context`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppText.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppText.ts#L15)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`WhatsAppTextParams.from`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`from`](Vonage%20Messages.Class.AbstractTextMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### messageType

> **messageType**: `"text"`

The type of message, which is 'text' for text messages.

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`messageType`](Vonage%20Messages.Class.AbstractTextMessage.md#messagetype)

#### Source

[messages/lib/classes/AbstractTextMessage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractTextMessage.ts#L14)

***

### text

> **text**: `string`

The text content of the message.

#### Implementation of

`WhatsAppTextParams.text`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`text`](Vonage%20Messages.Class.AbstractTextMessage.md#text)

#### Source

[messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`WhatsAppTextParams.to`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`to`](Vonage%20Messages.Class.AbstractTextMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`WhatsAppTextParams.webhookUrl`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`webhookUrl`](Vonage%20Messages.Class.AbstractTextMessage.md#webhookurl)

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

`WhatsAppTextParams.webhookVersion`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractTextMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
