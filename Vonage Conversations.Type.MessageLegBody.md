[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageLegBody

# Type alias: MessageLegBody

> **MessageLegBody**: `object`

## Type declaration

### direction

> **direction**: [`CallDirection`](Vonage%20Voice.Enumeration.CallDirection.md)

Call direction of the message leg

### legId

> **legId**: `string`

Id of the message leg

### state

> **state**: [`LegState`](Vonage%20Conversations.Type.LegState.md)

State of the message leg

### status

> **status**: [`CallStatus`](Vonage%20Voice.Enumeration.CallStatus.md)

Call status of the message leg

### statusHistory

> **statusHistory**: `object`

Last status of the leg

### statusHistory.conversationId?

> `optional` **conversationId**: `string`

Conversation Id

### statusHistory.knockerId?

> `optional` **knockerId**: `string`

Id of the knocker

### statusHistory.memberId?

> `optional` **memberId**: `string`

Member Id

### statusHistory.state

> **state**: [`LegState`](Vonage%20Conversations.Type.LegState.md)

Last state of the leg

### statusHistory.status

> **status**: [`CallStatus`](Vonage%20Voice.Enumeration.CallStatus.md)

Call status of the leg

### type

> **type**: [`Channels`](Vonage%20Messages.Enumeration.Channels.md)

Channel type of the message leg

## Source

[conversations/lib/types/messageLegBody.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageLegBody.ts#L23)
