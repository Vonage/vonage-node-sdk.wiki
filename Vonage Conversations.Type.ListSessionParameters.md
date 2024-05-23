[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ListSessionParameters

# Type alias: ListSessionParameters

> **ListSessionParameters**: `object`

## Type declaration

### cursor?

> `optional` **cursor**: `string`

The cursor to start returning results from.

You are not expected to provide this manually but to follow the URL
provided in _links.next.href or _links.prev.href in the response which contains a cursor value.

#### Remarks

When using the generator from the client, this is handled for you.

### order?

> `optional` **order**: `"asc"` \| `"desc"`

Return the records in ascending or descending order.

### pageSize?

> `optional` **pageSize**: `number`

Return the records per page

## Source

[conversations/lib/types/parameters/listSessionParameters.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/parameters/listSessionParameters.ts#L1)
