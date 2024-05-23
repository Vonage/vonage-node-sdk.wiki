[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / AbstractVideoMessage

# Class: `abstract` AbstractVideoMessage

An abstract base class for video message objects.

## Extends

- [`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md)

## Extended by

- [`MMSVideo`](Vonage%20Messages.Class.MMSVideo.md)
- [`MessengerVideo`](Vonage%20Messages.Class.MessengerVideo.md)
- [`ViberVideo`](Vonage%20Messages.Class.ViberVideo.md)
- [`WhatsAppVideo`](Vonage%20Messages.Class.WhatsAppVideo.md)

## Implements

- [`MessageParamsVideo`](Vonage%20Messages.Type.MessageParamsVideo.md)

## Constructors

### new AbstractVideoMessage()

> **new AbstractVideoMessage**(`params`): [`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md)

Constructs a new `AbstractVideoMessage` instance for video messages.

#### Parameters

• **params**: [`MessageParamsVideo`](Vonage%20Messages.Type.MessageParamsVideo.md)

The parameters for creating a video message.

#### Returns

[`AbstractVideoMessage`](Vonage%20Messages.Class.AbstractVideoMessage.md)

#### Overrides

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractMessage.md#constructors)

#### Source

[messages/lib/classes/AbstractVideoMessage.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractVideoMessage.ts#L27)

## Properties

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`MessageParamsVideo.clientRef`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`MessageParamsVideo.from`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`from`](Vonage%20Messages.Class.AbstractMessage.md#from)

#### Source

[messages/lib/classes/AbstractMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L15)

***

### messageType

> **messageType**: `"video"`

The type of message, which is 'video' for video messages.

#### Source

[messages/lib/classes/AbstractVideoMessage.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractVideoMessage.ts#L15)

***

### to

> **to**: `string`

The recipient of the message.

#### Implementation of

`MessageParamsVideo.to`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`to`](Vonage%20Messages.Class.AbstractMessage.md#to)

#### Source

[messages/lib/classes/AbstractMessage.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L10)

***

### video

> **video**: [`MessageVideoType`](Vonage%20Messages.Type.MessageVideoType.md)

The video content of the message.

#### Implementation of

`MessageParamsVideo.video`

#### Source

[messages/lib/classes/AbstractVideoMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractVideoMessage.ts#L20)

***

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

#### Implementation of

`MessageParamsVideo.webhookUrl`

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

`MessageParamsVideo.webhookVersion`

#### Inherited from

[`AbstractMessage`](Vonage%20Messages.Class.AbstractMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
