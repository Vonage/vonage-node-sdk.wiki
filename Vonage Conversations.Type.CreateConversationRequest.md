[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / CreateConversationRequest

# Type alias: CreateConversationRequest

> **CreateConversationRequest**: `object`

Type representing a request to create a conversation.

## Type declaration

### callback?

> `optional` **callback**: [`ConversationCallbackRequest`](Vonage%20Conversations.Type.ConversationCallbackRequest.md)

Callback information (optional).

### display\_name

> **display\_name**: `string`

The public-facing name of the conversation.

### image\_url

> **image\_url**: `string`

An image URL associated with the conversation.

### name

> **name**: `string`

Your internal conversation name.

### numbers?

> `optional` **numbers**: ([`PhoneNumberChannel`](Vonage%20Conversations.Type.PhoneNumberChannel.md) \| [`SipChannel`](Vonage%20Conversations.Type.SipChannel.md) \| [`AppChannel`](Vonage%20Conversations.Type.AppChannel.md) \| [`WebSocketChannel`](Vonage%20Conversations.Type.WebSocketChannel.md) \| [`VbcChannel`](Vonage%20Conversations.Type.VbcChannel.md))[]

Communication channels (optional).

### properties?

> `optional` **properties**: `object`

Conversation properties (optional).

### properties.custom\_data?

> `optional` **custom\_data**: `Record`\<`string`, `unknown`\>

Custom data as key-value pairs (optional).

### properties.custom\_sort\_key?

> `optional` **custom\_sort\_key**: `string`

Custom sort key (optional).

### properties.ttl?

> `optional` **ttl**: `number`

Time to leave in seconds for an empty conversation (optional).

### properties.type?

> `optional` **type**: `string`

Custom conversation type (optional).

## Source

[conversations/lib/types/requests/createConversationRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/requests/createConversationRequest.ts#L11)
