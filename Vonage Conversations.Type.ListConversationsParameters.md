[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ListConversationsParameters

# Type alias: ListConversationsParameters

> **ListConversationsParameters**: `object`

Represents the query parameters for listing conversations.

## Type declaration

### byUser?

> `optional` **byUser**: `string`

Return the records that were created by this user.

### cursor?

> `optional` **cursor**: `string`

The cursor to start returning results from.
You are not expected to provide this manually but to follow the URL
provided in _links.next.href or _links.prev.href in the response which contains a cursor value.

#### Remarks

When using the generator from the client, this is handled for you.

### dateEnd?

> `optional` **dateEnd**: `string`

Return the records that occurred before this point in time.

### dateStart?

> `optional` **dateStart**: `string`

Return the records that occurred after this point in time.

### includeCustomData?

> `optional` **includeCustomData**: `boolean`

Include custom data for the conversation

### order?

> `optional` **order**: `"asc"` \| `"desc"`

Return the records in ascending or descending order.
Must be one of: 'asc', 'desc'.

### pageSize?

> `optional` **pageSize**: `number`

Return this amount of records in the response.

## Source

[conversations/lib/types/parameters/listConversationsParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/parameters/listConversationsParameters.ts#L4)
