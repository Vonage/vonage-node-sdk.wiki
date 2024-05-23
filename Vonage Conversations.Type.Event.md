[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / Event

# Type alias: Event

> **Event**: `object`

## Type declaration

### body

> **body**: [`AnyMessageBody`](Vonage%20Conversations.Type.AnyMessageBody.md)

Data of the event.

### from

> **from**: `string`

Member ID of the event.

### fromMember?

> `optional` **fromMember**: `object`

Sender Memeber

### fromMember.id

> **id**: `string`

Member ID

### fromUser?

> `optional` **fromUser**: [`EventUser`](Vonage%20Conversations.Type.EventUser.md)

Sender User

### id

> **id**: `number`

The ID of the message.

### timestamp?

> `optional` **timestamp**: `string`

Timestamp of the event.

### type

> **type**: [`EventType`](Vonage%20Conversations.Enumeration.EventType.md)

Message type

## Source

[conversations/lib/types/event.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/event.ts#L5)
