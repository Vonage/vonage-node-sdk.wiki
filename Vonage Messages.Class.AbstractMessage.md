[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / AbstractMessage

# Class: `abstract` AbstractMessage

An abstract base class for message objects.

## Extended by

- [`AbstractAudioMessage`](Vonage%20Messages.Class.AbstractAudioMessage.md)
- [`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md)
- [`AbstractImageMessage`](Vonage%20Messages.Class.AbstractImageMessage.md)
- [`AbstractTextMessage`](Vonage%20Messages.Class.AbstractTextMessage.md)
- [`AbstractVcardMessage`](Vonage%20Messages.Class.AbstractVcardMessage.md)
- [`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md)
- [`WhatsAppCustom`](Vonage%20Messages.Class.WhatsAppCustom.md)
- [`WhatsAppSticker`](Vonage%20Messages.Class.WhatsAppSticker.md)
- [`WhatsAppTemplate`](Vonage%20Messages.Class.WhatsAppTemplate.md)

## Implements

- [`MessageParams`](Vonage%20Messages.Type.MessageParams.md)

## Constructors

### new AbstractMessage()

> **new AbstractMessage**(`params`): [`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md)

Constructs a new `AbstractMessage` instance.

#### Parameters

• **params**: [`MessageParams`](Vonage%20Messages.Type.MessageParams.md)

The parameters for creating a message.

#### Returns

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md)

#### Source

[messages/lib/classes/AbstractMessage.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L43)

## Properties

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessageParams.clientRef`

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessageParams.from`

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`MessageParams.to`

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`MessageParams.webhookUrl`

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

`MessageParams.webhookVersion`

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
