[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / ViberText

# Class: ViberText

Represents a text message for the Viber Service channel.

## Extends

- [`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md)

## Implements

- [`ViberTextParams`](Vonage%20Messages.Type.ViberTextParams.md)

## Constructors

### new ViberText()

> **new ViberText**(`params`): [`ViberText`](Vonage%20Messages.Class.ViberText.md)

Send a text message using the Viber Service channel.

#### Parameters

• **params**: [`ViberTextParams`](Vonage%20Messages.Type.ViberTextParams.md)

The parameters for the ViberText message.

#### Returns

[`ViberText`](Vonage%20Messages.Class.ViberText.md)

#### Overrides

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractTextMessage.md#constructors)

#### Example

```ts
import { ViberText } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new ViberText({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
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

[messages/lib/classes/Viber/ViberText.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Viber/ViberText.ts#L42)

## Properties

### channel

> **channel**: `"viber_service"`

#### Source

[messages/lib/classes/Viber/ViberText.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Viber/ViberText.ts#L14)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`ViberTextParams.clientRef`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractTextMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`ViberTextParams.from`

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

`ViberTextParams.text`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`text`](Vonage%20Messages.Class.AbstractTextMessage.md#text)

#### Source

[messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`ViberTextParams.to`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`to`](Vonage%20Messages.Class.AbstractTextMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### viberService

> **viberService**: [`ViberActionParams`](Vonage%20Messages.Type.ViberActionParams.md)

#### Implementation of

`ViberTextParams.viberService`

#### Source

[messages/lib/classes/Viber/ViberText.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Viber/ViberText.ts#L15)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`ViberTextParams.webhookUrl`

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

`ViberTextParams.webhookVersion`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractTextMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
