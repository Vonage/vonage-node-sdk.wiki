[**Vonage Pricing**](Vonage%20Pricing/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Pricing](Vonage%20Pricing/README.md) / Network

# Type alias: Network

> **Network**: `object`

Type representing a network within a specific country's pricing information.

## Type declaration

### currency

> **currency**: `string`

The currency used for prices for this network

### mcc

> **mcc**: `string`

The Mobile Country Code (MCC) of the operator

### mnc

> **mnc**: `string`

The Mobile Network Code (MNC) of the operator

### networkCode

> **networkCode**: `string`

The Mobile Country Code and Mobile Network Code combined to give a unique reference for the operator

### networkName

> **networkName**: `string`

The company/organizational name of the operator

### price

> **price**: `string`

The cost to send a message or make a call on this network.

### type

> **type**: `string`

The type of network

## Source

[pricing/lib/types/Network.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/pricing/lib/types/Network.ts#L4)
