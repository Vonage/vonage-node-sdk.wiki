[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / AbstractFileMessage

# Class: `abstract` AbstractFileMessage

An abstract base class for file messages.

## Extends

- [`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md)

## Extended by

- [`MessengerFile`](Vonage%20Messages.Class.MessengerFile.md)
- [`ViberFile`](Vonage%20Messages.Class.ViberFile.md)
- [`WhatsAppFile`](Vonage%20Messages.Class.WhatsAppFile.md)

## Implements

- [`MessageParamsFile`](Vonage%20Messages.Type.MessageParamsFile.md)

## Constructors

### new AbstractFileMessage()

> `protected` **new AbstractFileMessage**(`params`): [`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md)

Constructs a new `AbstractFileMessage` instance.

#### Parameters

• **params**: [`MessageParamsFile`](Vonage%20Messages.Type.MessageParamsFile.md)

The parameters for creating a file message.

#### Returns

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md)

#### Overrides

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractMessage.md#constructors)

#### Source

[messages/lib/classes/AbstractFileMessage.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractFileMessage.ts#L19)

## Properties

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessageParamsFile.clientRef`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### file

> **file**: [`MessageFileType`](Vonage%20Messages.Type.MessageFileType.md)

#### Implementation of

`MessageParamsFile.file`

#### Source

[messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessageParamsFile.from`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`from`](Vonage%20Messages.Class.AbstractMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### messageType

> **messageType**: `"file"`

#### Source

[messages/lib/classes/AbstractFileMessage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractFileMessage.ts#L11)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`MessageParamsFile.to`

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

`MessageParamsFile.webhookUrl`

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

`MessageParamsFile.webhookVersion`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
