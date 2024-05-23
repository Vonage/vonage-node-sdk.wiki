[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersAvailableNumber

# Type alias: NumbersAvailableNumber

> **NumbersAvailableNumber**: `object`

Represents an available phone number with its details.

## Type declaration

### cost?

> `optional` **cost**: `string`

The cost associated with the phone number.
Example: "$10.00".

### country?

> `optional` **country**: [`Country`](Vonage%20Numbers.Type.Country.md)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

### features?

> `optional` **features**: [`Feature`](Vonage%20Numbers.Enumeration.Feature.md)[]

The capabilities/features of the phone number, such as SMS, VOICE, or MMS.
Example: ["SMS", "VOICE"].

### msisdn?

> `optional` **msisdn**: `string`

An available inbound virtual phone number.
Example: "447700900000".

### type?

> `optional` **type**: [`LineType`](Vonage%20Numbers.Enumeration.LineType.md)

The type of phone number.
Example: "mobile-lvn" or "landline".

## Source

[numbers/lib/types/NumbersAvailableNumber.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersAvailableNumber.ts#L7)
