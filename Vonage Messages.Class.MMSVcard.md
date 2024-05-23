[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MMSVcard

# Class: MMSVcard

Represents a vCard message for the MMS channel.

## Extends

- [`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md)

## Implements

- [`MessageParamsVcard`](Vonage%20Messages.Type.MessageParamsVcard.md)

## Constructors

### new MMSVcard()

> **new MMSVcard**(`params`): [`MMSVcard`](Vonage%20Messages.Class.MMSVcard.md)

Send an MMS vCard message.

#### Parameters

• **params**: [`MessageParamsVcard`](Vonage%20Messages.Type.MessageParamsVcard.md)

The parameters for creating the vCard message.

#### Returns

[`MMSVcard`](Vonage%20Messages.Class.MMSVcard.md)

#### Overrides

[`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractVcardMessage.md#constructors)

#### Example

```ts
import { MMSVcard } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new MMSVcard({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 vcard: {
   url: 'https://example.com/vcard.vcf',
   caption: 'Download my contact information',
 },
 clientRef: 'my-personal-reference',
}));

console.log(`Message sent successfully with UUID ${messageUUID}`);
```

#### Source

[messages/lib/classes/MMS/MMSVcard.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/MMS/MMSVcard.ts#L36)

## Properties

### channel

> **channel**: `"mms"`

#### Source

[messages/lib/classes/MMS/MMSVcard.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/MMS/MMSVcard.ts#L13)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessageParamsVcard.clientRef`

#### Inherited from

[`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractVcardMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessageParamsVcard.from`

#### Inherited from

[`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md).[`from`](Vonage%20Messages.Class.AbstractVcardMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### messageType

> **messageType**: `"vcard"`

The type of message, which is 'vcard' for vCard messages.

#### Inherited from

[`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md).[`messageType`](Vonage%20Messages.Class.AbstractVcardMessage.md#messagetype)

#### Source

[messages/lib/classes/AbstractVcardMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractVcardMessage.ts#L15)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`MessageParamsVcard.to`

#### Inherited from

[`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md).[`to`](Vonage%20Messages.Class.AbstractVcardMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### vcard

> **vcard**: [`MessageVcardType`](Vonage%20Messages.Type.MessageVcardType.md)

The vCard (contact card) content of the message.

#### Implementation of

`MessageParamsVcard.vcard`

#### Inherited from

[`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md).[`vcard`](Vonage%20Messages.Class.AbstractVcardMessage.md#vcard)

#### Source

[messages/lib/classes/AbstractVcardMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractVcardMessage.ts#L20)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`MessageParamsVcard.webhookUrl`

#### Inherited from

[`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md).[`webhookUrl`](Vonage%20Messages.Class.AbstractVcardMessage.md#webhookurl)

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

`MessageParamsVcard.webhookVersion`

#### Inherited from

[`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractVcardMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
