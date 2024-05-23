[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MessengerText

# Class: MessengerText

Represents a text message for the Messenger channel.

## Extends

- [`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md)

## Implements

- [`MessengerTextParams`](Vonage%20Messages.Type.MessengerTextParams.md)

## Constructors

### new MessengerText()

> **new MessengerText**(`params`): [`MessengerText`](Vonage%20Messages.Class.MessengerText.md)

Sends a text message to the Facebook Messenger channel.

#### Parameters

• **params**: [`MessengerTextParams`](Vonage%20Messages.Type.MessengerTextParams.md)

The parameters for creating a Messenger text message.

#### Returns

[`MessengerText`](Vonage%20Messages.Class.MessengerText.md)

#### Overrides

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractTextMessage.md#constructors)

#### Example

```ts
import { MessengerText } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MessengerText({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 text: 'Hello world',
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/Messenger/MessengerText.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Messenger/MessengerText.ts#L42)

## Properties

### channel

> **channel**: `"messenger"`

The channel for this message (always 'messenger').

#### Source

[messages/lib/classes/Messenger/MessengerText.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Messenger/MessengerText.ts#L16)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessengerTextParams.clientRef`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractTextMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessengerTextParams.from`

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

### messenger

> **messenger**: [`MessengerType`](Vonage%20Messages.Type.MessengerType.md)

The messenger information for this message.

#### Implementation of

`MessengerTextParams.messenger`

#### Source

[messages/lib/classes/Messenger/MessengerText.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Messenger/MessengerText.ts#L21)

***

### text

> **text**: `string`

The text content of the message.

#### Implementation of

`MessengerTextParams.text`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`text`](Vonage%20Messages.Class.AbstractTextMessage.md#text)

#### Source

[messages/lib/classes/AbstractTextMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractTextMessage.ts#L19)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`MessengerTextParams.to`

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

`MessengerTextParams.webhookUrl`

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

`MessengerTextParams.webhookVersion`

#### Inherited from

[`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractTextMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
