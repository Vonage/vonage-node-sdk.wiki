[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ConversationPageResponse

# Type alias: ConversationPageResponse

> **ConversationPageResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents the response for listing conversations retrieved from the API.

## Type declaration

### \_embedded

> **\_embedded**: `object`

Embedded data containing a list of conversations.

### \_embedded.conversations

> **conversations**: [`ConversationResponse`](Vonage%20Conversations.Type.ConversationResponse.md)[]

### page\_size

> **page\_size**: `number`

The number of records returned in this response.

## Source

[conversations/lib/types/responses/conversationPageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/responses/conversationPageResponse.ts#L7)
