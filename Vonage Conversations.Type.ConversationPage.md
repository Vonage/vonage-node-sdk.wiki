[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ConversationPage

# Type alias: ConversationPage

> **ConversationPage**: `object`

A page of conversations.

## Type declaration

### conversations

> **conversations**: [`Conversation`](Vonage%20Conversations.Type.Conversation.md)[]

Conversations for the page.

### links?

> `optional` **links**: `Record`\<`string`, [`APILink`](Vonage%20Server%20Client.Type.APILink.md)\>

HAL links for the page.

### pageSize

> **pageSize**: `number`

How many items are in the page.

## Source

[conversations/lib/types/conversationPage.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/conversationPage.ts#L7)
