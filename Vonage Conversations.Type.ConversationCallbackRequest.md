[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ConversationCallbackRequest

# Type alias: ConversationCallbackRequest

> **ConversationCallbackRequest**: `object`

Type representing a callback object in a conversation request.

## Type declaration

### event\_mask?

> `optional` **event\_mask**: `string`

The event mask for the callback.

### method

> **method**: `"POST"` \| `"GET"`

The callback method.

### params?

> `optional` **params**: `object`

Callback parameters.

### params.application\_id

> **application\_id**: `string`

The application ID for the callback.

### params.ncco\_url

> **ncco\_url**: `string`

The NCCO URL for the callback.

### url?

> `optional` **url**: `string`

The callback URL.

## Source

[conversations/lib/types/requests/conversationCallbackRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/requests/conversationCallbackRequest.ts#L4)
