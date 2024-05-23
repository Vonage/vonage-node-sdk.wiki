[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppCustom

# Class: WhatsAppCustom

Represents a custom message for WhatsApp.

## Extends

- [`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md)

## Implements

- [`WhatsAppCustomParams`](Vonage%20Messages.Type.WhatsAppCustomParams.md)

## Constructors

### new WhatsAppCustom()

> **new WhatsAppCustom**(`params`): [`WhatsAppCustom`](Vonage%20Messages.Class.WhatsAppCustom.md)

Sends a custom message to a WhatsApp user.

#### Parameters

• **params**: [`WhatsAppCustomParams`](Vonage%20Messages.Type.WhatsAppCustomParams.md)

The parameters for creating a WhatsApp custom message.

#### Returns

[`WhatsAppCustom`](Vonage%20Messages.Class.WhatsAppCustom.md)

#### Overrides

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractMessage.md#constructors)

#### Example

```ts
import { WhatsAppCustom } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new WhatsAppCustom({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 custom: {
   type: 'template',
   template: {
     namespace: 'your-namespace',
     name: 'your-template-name',
   },
 }
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L47)

## Properties

### channel

> **channel**: `"whatsapp"`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L17)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`WhatsAppCustomParams.clientRef`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### context?

> `optional` **context**: [`WhatsAppContext`](Vonage%20Messages.Type.WhatsAppContext.md)

#### Implementation of

`WhatsAppCustomParams.context`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L21)

***

### custom

> **custom**: [`WhatsAppCustomType`](Vonage%20Messages.Type.WhatsAppCustomType.md)

#### Implementation of

`WhatsAppCustomParams.custom`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L19)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`WhatsAppCustomParams.from`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`from`](Vonage%20Messages.Class.AbstractMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### messageType

> **messageType**: `"custom"`

#### Source

[messages/lib/classes/WhatsApp/WhatsAppCustom.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/WhatsApp/WhatsAppCustom.ts#L18)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`WhatsAppCustomParams.to`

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

`WhatsAppCustomParams.webhookUrl`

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

`WhatsAppCustomParams.webhookVersion`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
