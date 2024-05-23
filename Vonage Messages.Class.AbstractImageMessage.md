[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / AbstractImageMessage

# Class: `abstract` AbstractImageMessage

An abstract base class for image messages.

## Extends

- [`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md)

## Extended by

- [`MMSImage`](Vonage%20Messages.Class.MMSImage.md)
- [`MessengerImage`](Vonage%20Messages.Class.MessengerImage.md)
- [`ViberImage`](Vonage%20Messages.Class.ViberImage.md)
- [`WhatsAppImage`](Vonage%20Messages.Class.WhatsAppImage.md)

## Implements

- [`MessageParamsImage`](Vonage%20Messages.Type.MessageParamsImage.md)

## Constructors

### new AbstractImageMessage()

> **new AbstractImageMessage**(`params`): [`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md)

Constructs a new `AbstractImageMessage` instance.

#### Parameters

• **params**: [`MessageParamsImage`](Vonage%20Messages.Type.MessageParamsImage.md)

The parameters for creating an image message.

#### Returns

[`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md)

#### Overrides

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractMessage.md#constructors)

#### Source

[messages/lib/classes/AbstractImageMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractImageMessage.ts#L20)

## Properties

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessageParamsImage.clientRef`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessageParamsImage.from`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`from`](Vonage%20Messages.Class.AbstractMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### image

> **image**: [`MessageImageType`](Vonage%20Messages.Type.MessageImageType.md)

#### Implementation of

`MessageParamsImage.image`

#### Source

[messages/lib/classes/AbstractImageMessage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractImageMessage.ts#L13)

***

### messageType

> **messageType**: `"image"`

#### Source

[messages/lib/classes/AbstractImageMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractImageMessage.ts#L12)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`MessageParamsImage.to`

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

`MessageParamsImage.webhookUrl`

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

`MessageParamsImage.webhookVersion`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
