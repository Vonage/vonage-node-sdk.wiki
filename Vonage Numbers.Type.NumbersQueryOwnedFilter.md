[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersQueryOwnedFilter

# Type alias: NumbersQueryOwnedFilter

> **NumbersQueryOwnedFilter**: `object`

Represents filters for querying owned numbers.

## Type declaration

### application\_id?

> `optional` **application\_id**: `string`

An Application ID.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

### country?

> `optional` **country**: [`Country`](Vonage%20Numbers.Type.Country.md)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

### has\_application?

> `optional` **has\_application**: `boolean`

Indicates whether numbers have an associated application.

### index?

> `optional` **index**: `number`

The starting index for paginated results.

### pattern?

> `optional` **pattern**: `string`

A pattern to filter numbers.

### search\_pattern?

> `optional` **search\_pattern**: `number`

The search pattern type.
Example: 0 for "START_WITH".

### size?

> `optional` **size**: `number`

The maximum number of results to return.

## Source

[numbers/lib/types/NumbersQueryOwnedFilter.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersQueryOwnedFilter.ts#L6)
