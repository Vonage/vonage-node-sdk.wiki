[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / AdvancedResponse

# Type alias: AdvancedResponse

> **AdvancedResponse**: [`StandardResponse`](Vonage%20JWT.Type.StandardResponse.md) & `object`

Type representing an advanced response from a phone number lookup operation.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### lookup\_outcome

> **lookup\_outcome**: [`LookupOutcome`](Vonage%20JWT.Enumeration.LookupOutcome.md)

The outcome of the lookup operation, represented by a `LookupOutcome` enum value.

### lookup\_outcome\_message

> **lookup\_outcome\_message**: `string`

A message describing the outcome of the lookup operation.

### reachable

> **reachable**: [`Reachable`](Vonage%20JWT.Enumeration.Reachable.md)

The reachability status of the phone number, represented by a `Reachable` enum value.

### real\_time\_data

> **real\_time\_data**: [`RealTimeDataResponse`](Vonage%20JWT.Type.RealTimeDataResponse.md)

Real-time data related to the phone number.

### roaming

> **roaming**: [`RoamingDataResponse`](Vonage%20JWT.Type.RoamingDataResponse.md) \| `string`

Information about the roaming status of the phone number.

### valid\_number

> **valid\_number**: [`ValidNumber`](Vonage%20JWT.Enumeration.ValidNumber.md)

The validity status of the phone number, represented by a `ValidNumber` enum value.

## Source

[number-insights/lib/types/Responses/AdvancedResponse.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insights/lib/types/Responses/AdvancedResponse.ts#L18)
