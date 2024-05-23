[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / StandardLookupOptions

# Type alias: StandardLookupOptions

> **StandardLookupOptions**: [`BasicLookupOptions`](Vonage%20JWT.Type.BasicLookupOptions.md) & `object`

Interface representing standard lookup options for a phone number lookup operation.

## Type declaration

### cname?

> `optional` **cname**: `boolean`

Indicates whether caller name (CNAME) information should be included in the lookup.
If `true`, CNAME information is included; otherwise, it's not included.

## Source

[number-insights/lib/types/StandardLookupOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insights/lib/types/StandardLookupOptions.ts#L6)
