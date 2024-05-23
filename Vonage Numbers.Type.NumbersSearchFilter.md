[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersSearchFilter

# Type alias: NumbersSearchFilter

> **NumbersSearchFilter**: `object`

Represents filters for searching phone numbers.

## Type declaration

### country

> **country**: [`Country`](Vonage%20Numbers.Type.Country.md)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

### features?

> `optional` **features**: [`Feature`](Vonage%20Numbers.Enumeration.Feature.md)[]

The capabilities or features of the number.

### index?

> `optional` **index**: `number`

The starting index for paginated results.

### pattern?

> `optional` **pattern**: `string`

A pattern to filter numbers.

### searchPattern?

> `optional` **searchPattern**: [`SearchPattern`](Vonage%20Numbers.Enumeration.SearchPattern.md)

The search pattern type.
Example: 0 for "START_WITH".

### size?

> `optional` **size**: `number`

The maximum number of results to return.

### type?

> `optional` **type**: [`LineType`](Vonage%20Numbers.Enumeration.LineType.md)

The type of the phone number.

## Source

[numbers/lib/types/NumbersSearchFilter.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersSearchFilter.ts#L7)
