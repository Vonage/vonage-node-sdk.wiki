[**Vonage Media**](Vonage%20Media/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Media](Vonage%20Media/README.md) / MediaParameters

# Type alias: MediaParameters

> **MediaParameters**: `object`

Represents parameters for querying media items.

## Type declaration

### endTime?

> `optional` **endTime**: `string`

Retrieve results created on or before this timestamp.

### order?

> `optional` **order**: `"ascending"` \| `"descending"`

The order of search results. Must be one of 'ascending' or 'descending'.

### pageIndex?

> `optional` **pageIndex**: `number`

Which page to retrieve in pagination.

### pageSize?

> `optional` **pageSize**: `number`

How many items at most per page.

### startTime?

> `optional` **startTime**: `string`

Retrieve results created on or after this timestamp.

## Source

[lib/types/mediaParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/media/lib/types/mediaParameters.ts#L4)
