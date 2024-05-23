[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersQuerySearchFilter

# Type alias: NumbersQuerySearchFilter

> **NumbersQuerySearchFilter**: `object`

Represents filters for searching phone numbers.

## Type declaration

### country?

> `optional` **country**: [`Country`](Vonage%20Numbers.Type.Country.md)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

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

[numbers/lib/types/NumbersQuerySearchFilter.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersQuerySearchFilter.ts#L6)
