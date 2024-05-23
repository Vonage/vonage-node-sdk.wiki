[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersQueryParams

# Type alias: NumbersQueryParams

> **NumbersQueryParams**: `object`

Represents parameters for querying phone numbers.

## Type declaration

### country

> **country**: [`Country`](Vonage%20Numbers.Type.Country.md)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

### msisdn

> **msisdn**: `string`

The phone number.
Example: "447700900000".

### target\_api\_key?

> `optional` **target\_api\_key**: `string`

An optional target API key.

## Source

[numbers/lib/types/NumbersQueryParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersQueryParams.ts#L6)
