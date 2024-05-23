[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CarrierInfoResponse

# Type alias: CarrierInfoResponse

> **CarrierInfoResponse**: `object`

Type representing carrier information.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### country

> **country**: `string`

The country in which the carrier operates.

### name

> **name**: `string`

The full name of the carrier.

### network\_code

> **network\_code**: `string`

The network code associated with the carrier.

### network\_type

> **network\_type**: [`NetworkType`](Vonage%20JWT.Enumeration.NetworkType.md)

The type of network associated with the carrier.

## Source

[number-insights/lib/types/Responses/CarrierInforResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insights/lib/types/Responses/CarrierInforResponse.ts#L10)
