[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ConversationCallback

# Type alias: ConversationCallback

> **ConversationCallback**: `object`

Type representing a callback object in a conversation request.

## Type declaration

### eventMask?

> `optional` **eventMask**: `string`

The event mask for the callback.

### method?

> `optional` **method**: `"POST"` \| `"GET"`

The callback method.

### params?

> `optional` **params**: `object`

Callback parameters.

### params.applicationId?

> `optional` **applicationId**: `string`

The application ID for the callback.

### params.nccoUrl?

> `optional` **nccoUrl**: `string`

The NCCO URL for the callback.

### url?

> `optional` **url**: `string`

The callback URL.

## Source

[conversations/lib/types/conversationCallback.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/conversationCallback.ts#L5)
