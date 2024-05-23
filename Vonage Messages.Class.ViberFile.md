[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / ViberFile

# Class: ViberFile

Represents a file message for the Viber Service channel.

## Extends

- [`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md)

## Implements

- [`ViberFileParams`](Vonage%20Messages.Type.ViberFileParams.md)

## Constructors

### new ViberFile()

> **new ViberFile**(`params`): [`ViberFile`](Vonage%20Messages.Class.ViberFile.md)

Send a file message using the Viber Service channel.

#### Parameters

• **params**: [`ViberFileParams`](Vonage%20Messages.Type.ViberFileParams.md)

The parameters for the ViberFile message.

#### Returns

[`ViberFile`](Vonage%20Messages.Class.ViberFile.md)

#### Overrides

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`constructor`](Vonage%20Messages.Class.AbstractFileMessage.md#constructors)

#### Example

```ts
import { ViberFile } from '@vonage/messages';

const { messageUUID } = await messagesClient.send(new ViberFile({
 to: TO_NUMBER,
 from: FROM_NUMBER,
 file: {
   url: 'https://my-host.com/my-file.pdf',
 },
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

[messages/lib/classes/Viber/ViberFile.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Viber/ViberFile.ts#L38)

## Properties

### channel

> **channel**: `"viber_service"`

#### Source

[messages/lib/classes/Viber/ViberFile.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/Viber/ViberFile.ts#L10)

***

### clientRef?

> `optional` **clientRef**: `string`

An optional client reference for the message.

#### Implementation of

`ViberFileParams.clientRef`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`clientRef`](Vonage%20Messages.Class.AbstractFileMessage.md#clientref)

#### Source

[messages/lib/classes/AbstractMessage.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L20)

***

### file

> **file**: [`MessageFileType`](Vonage%20Messages.Type.MessageFileType.md)

#### Implementation of

`ViberFileParams.file`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`file`](Vonage%20Messages.Class.AbstractFileMessage.md#file)

#### Source

[messages/lib/classes/AbstractFileMessage.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractFileMessage.ts#L12)

***

### from

> **from**: `string`

The sender of the message.

#### Implementation of

`ViberFileParams.from`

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

`ViberFileParams.to`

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

`ViberFileParams.webhookUrl`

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

`ViberFileParams.webhookVersion`

#### Inherited from

[`AbstractFileMessage`](Vonage%20Messages.Class.AbstractFileMessage.md).[`webhookVersion`](Vonage%20Messages.Class.AbstractFileMessage.md#webhookversion)

#### Source

[messages/lib/classes/AbstractMessage.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/classes/AbstractMessage.ts#L36)
