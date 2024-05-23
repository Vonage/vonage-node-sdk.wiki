[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ListEventParameters

# Type alias: ListEventParameters

> **ListEventParameters**: `object`

List Event Parameters

## Type declaration

### cursor?

> `optional` **cursor**: `string`

The cursor to start returning results from.
You are not expected to provide this manually, but to follow the URL provided
in _links.next.href or _links.prev.href in the response which contains a cursor value.

### endId?

> `optional` **endId**: `string`

The ID to end returning events at.

### eventType?

> `optional` **eventType**: `string`

The type of event to search for. Does not currently support custom events.

### excludeDeletedEvents?

> `optional` **excludeDeletedEvents**: `boolean`

Exclude deleted events.

### order?

> `optional` **order**: `"asc"` \| `"desc"`

Return the records in ascending or descending order.
Must be one of: 'asc', 'desc'.

### pageSize?

> `optional` **pageSize**: `number`

Return this amount of records in the response.

### startId?

> `optional` **startId**: `string`

The ID to start returning events at.

## Source

[conversations/lib/types/parameters/listEventParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/parameters/listEventParameters.ts#L4)
