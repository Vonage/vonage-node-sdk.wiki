[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessagePlayDTMFBody

# Type alias: MessagePlayDTMFBody

> **MessagePlayDTMFBody**: `object`

## Type declaration

### channel

> **channel**: `object`

Channel information.

### channel.from

> **from**: `object`

Channel message was sent from.

### channel.from.from

> **from**: `object`

From Channel information.

### channel.from.from.type

> **type**: [`Channels`](Vonage%20Messages.Enumeration.Channels.md)

Channel type.

### channel.from.to

> **to**: `object`

To Channel information.

### channel.from.to.type

> **type**: `string`

Channel type.

### channel.from.to.user

> **user**: `string`

User ID.

### channel.from.type

> **type**: [`Channels`](Vonage%20Messages.Enumeration.Channels.md)

Channel type.

### channel.headers

> **headers**: `Record`\<`string`, `string`\>

Message headers

### channel.id

> **id**: `string`

Mmessage Id

### channel.to

> **to**: `object`

Channel message was sent to.

### channel.to.from

> **from**: `object`

From Channel information.

### channel.to.from.type

> **type**: [`Channels`](Vonage%20Messages.Enumeration.Channels.md)

Channel type.

### channel.to.to

> **to**: `object`

To Channel information.

### channel.to.to.type

> **type**: `string`

Channel type.

### channel.to.to.user

> **user**: `string`

User ID.

### channel.to.type

> **type**: [`Channels`](Vonage%20Messages.Enumeration.Channels.md)

Channel type.

### channel.type

> **type**: `"app"` \| `"phone"` \| `"sip"` \| `"websocket"` \| `"vcp"` \| `"websocket"`

Message type

### digits

> **digits**: `string`

The digits to play.

### dtmfSeq?

> `optional` **dtmfSeq**: `number`

The sequence number of the DTMF event.

### duration

> **duration**: `number`

The duration of the DTMF event.

### method

> **method**: `"in"`

The method used to send the DTMF event.

## Source

[conversations/lib/types/messagePlayDTMFBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messagePlayDTMFBody.ts#L3)
