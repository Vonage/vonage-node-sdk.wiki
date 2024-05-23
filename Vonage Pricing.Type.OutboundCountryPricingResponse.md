[**Vonage Pricing**](Vonage%20Pricing/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Pricing](Vonage%20Pricing/README.md) / OutboundCountryPricingResponse

# Type alias: OutboundCountryPricingResponse

> **OutboundCountryPricingResponse**: `object`

Type representing the response for pricing information of a specific country.

## Type declaration

### countryCode

> **countryCode**: `string`

Two-letter country code.

### countryDisplayName

> **countryDisplayName**: `string`

Readable country name.

### countryName

> **countryName**: `string`

Readable country name.

### currency

> **currency**: `string`

The currency that your account is being billed in.

### defaultPrice

> **defaultPrice**: `string`

The default price for services in this country.

### dialingPrefix

> **dialingPrefix**: `string`

The dialing prefix for this country.

### networks

> **networks**: [`Network`](Vonage%20Pricing.Type.Network.md)[]

An array of network objects representing different networks in this country.

## Source

[pricing/lib/types/Response/OutboundCountryPricingResponse.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/pricing/lib/types/Response/OutboundCountryPricingResponse.ts#L5)
