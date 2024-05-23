[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersOwnedFilter

# Type alias: NumbersOwnedFilter

> **NumbersOwnedFilter**: `object`

Represents filters for searching owned numbers.

## Type declaration

### applicationId?

> `optional` **applicationId**: `string`

An Application ID.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

### country?

> `optional` **country**: [`Country`](Vonage%20Numbers.Type.Country.md)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

### hasApplication?

> `optional` **hasApplication**: `boolean`

Indicates whether numbers have an associated application.

### index?

> `optional` **index**: `number`

The starting index for paginated results.

### pattern?

> `optional` **pattern**: `string`

A pattern to filter numbers.

### searchPattern?

> `optional` **searchPattern**: [`SearchPattern`](Vonage%20Numbers.Enumeration.SearchPattern.md)

The search pattern type.
Example: SearchPattern.START_WITH.

### size?

> `optional` **size**: `number`

The maximum number of results to return.

## Source

[numbers/lib/types/NumbersOwnedFilter.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersOwnedFilter.ts#L7)
