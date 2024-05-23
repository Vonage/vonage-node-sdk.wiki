[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / RoamingDataResponse

# Type alias: RoamingDataResponse

> **RoamingDataResponse**: `object`

Type representing information about the roaming status of a phone number.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### roaming\_country\_code

> **roaming\_country\_code**: `string`

### roaming\_network\_code

> **roaming\_network\_code**: `string`

### roaming\_network\_name

> **roaming\_network\_name**: `string`

### status

> **status**: `string`

## Source

[number-insights/lib/types/Responses/RoamingDataResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insights/lib/types/Responses/RoamingDataResponse.ts#L8)
