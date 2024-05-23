[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ListMemberParameters

# Type alias: ListMemberParameters

> **ListMemberParameters**: `object`

## Type declaration

### cursor?

> `optional` **cursor**: `string`

Return the records starting from this cursor

You are not expected to provide this manually, but to follow the url
provided in _links.next.href or _links.prev.href in the response which
contains a cursor value.

### order?

> `optional` **order**: `"asc"` \| `"desc"`

Return the records in ascending or descending order

### pageSize?

> `optional` **pageSize**: `number`

Return this number of members

## Source

[conversations/lib/types/parameters/listMemberParameters.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/parameters/listMemberParameters.ts#L1)
