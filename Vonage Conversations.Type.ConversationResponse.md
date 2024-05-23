[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ConversationResponse

# Type alias: ConversationResponse

> **ConversationResponse**: `object` & `Omit`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md), `"sequenceNumber"` \| `"displayName"` \| `"imageUrl"` \| `"properties"`\> & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents a conversation as it is returned from the API.

## Type declaration

### display\_name?

> `optional` **display\_name**: `string`

The public-facing name of the conversation.

### image\_url?

> `optional` **image\_url**: `string`

An image URL associated with the conversation.

### properties?

> `optional` **properties**: `object`

The conversation's properties

### properties.custom\_data

> **custom\_data**: `Record`\<`string`, `unknown`\>

Custom key-value pairs to be included with the conversation.

### properties.custom\_sort\_key

> **custom\_sort\_key**: `string`

The conversation's custom sort key.

### properties.ttl?

> `optional` **ttl**: `number`

The conversation's time to leave.

After how many seconds the conversation is deleted.

### properties.type

> **type**: `string`

The conversation's type.

### sequence\_number

> **sequence\_number**: `number`

The last Event ID in this conversation. This ID can be used to retrieve a specific event.

## Source

[conversations/lib/types/responses/conversationResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/responses/conversationResponse.ts#L7)
