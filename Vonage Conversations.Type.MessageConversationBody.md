[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageConversationBody

# Type alias: MessageConversationBody

> **MessageConversationBody**: `object`

## Type declaration

### displayName?

> `optional` **displayName**: `string`

The conversation display name.

### id

> **id**: `string`

The conversation id.

### imageUrl?

> `optional` **imageUrl**: `string`

The image for the conversation.

### name

> **name**: `string`

The conversation name.

### state

> **state**: [`ConversationState`](Vonage%20Conversations.Enumeration.ConversationState.md)

The conversation state.

### timestamp?

> `optional` `readonly` **timestamp**: `object`

Timestamps for when the conversation was created, updated, and destroyed.

### timestamp.created?

> `optional` `readonly` **created**: `string`

The time the conversation was created.

### timestamp.destroyed?

> `optional` `readonly` **destroyed**: `string`

The time the conversation was destroyed (if applicable).

### timestamp.updated?

> `optional` `readonly` **updated**: `string`

The time the conversation was last updated.

## Source

[conversations/lib/types/messageConversationBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageConversationBody.ts#L3)
