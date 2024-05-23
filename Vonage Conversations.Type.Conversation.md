[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / Conversation

# Type alias: Conversation

> **Conversation**: `object`

Represents a conversation

## Type declaration

### callback?

> `optional` **callback**: [`ConversationCallback`](Vonage%20Conversations.Type.ConversationCallback.md)

Callback information (optional).

#### Remarks

This is not set when fetching a converstion from the API.

### displayName?

> `optional` **displayName**: `string`

The public-facing name of the conversation.

### id?

> `optional` `readonly` **id**: `string`

The unique identifier for this conversation.

### imageUrl?

> `optional` **imageUrl**: `string`

An image URL associated with the conversation.

### name?

> `optional` **name**: `string`

Your internal conversation name. Must be unique.

### numbers?

> `optional` **numbers**: [`AnyChannel`](Vonage%20Conversations.Type.AnyChannel.md)[]

Communication channels (optional).

#### Remarks

This is not set when fetching a converstion from the API.

### properties?

> `optional` **properties**: `object`

The conversation's properties

### properties.customData

> **customData**: `Record`\<`string`, `unknown`\>

Custom key-value pairs to be included with the conversation.

### properties.customSortKey

> **customSortKey**: `string`

The conversation's custom sort key.

### properties.ttl?

> `optional` **ttl**: `number`

The conversation's time to leave.

After how many seconds the conversation is deleted.

### properties.type

> **type**: `string`

The conversation's type.

### sequenceNumber?

> `optional` `readonly` **sequenceNumber**: `number`

The last Event ID in this conversation.

This ID can be used to retrieve a specific event.

### state?

> `optional` **state**: [`ConversationState`](Vonage%20Conversations.Enumeration.ConversationState.md)

The conversation's state.

### status?

> `optional` `readonly` **status**: [`ConversationState`](Vonage%20Conversations.Enumeration.ConversationState.md)

The conversation's status.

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

[conversations/lib/types/conversation.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/conversation.ts#L8)
