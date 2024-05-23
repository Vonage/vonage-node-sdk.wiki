[**Vonage Number Insights V2**](Vonage%20Number%20Insights%20V2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Number Insights V2](Vonage%20Number%20Insights%20V2/README.md) / FraudCheckRequest

# Type alias: FraudCheckRequest

> **FraudCheckRequest**: `object`

Represents a fraud check request.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### insights

> **insights**: [`Insight`](Vonage%20Number%20Insights%20V2.Enumeration.Insight.md)[]

The insight(s) you need, at least one of: 'fraud_score' and 'sim_swap'.

### phone

> **phone**: `string`

A single phone number that you need insight about in the E.164 format.
Don't use a leading + or 00 when entering a phone number, start with the country code, e.g., 447700900000.

### type

> **type**: `"phone"`

The type of lookup used in the request. Currently always 'phone'.

## Source

[number-insight-v2/lib/types/requests/fraudCheckRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insight-v2/lib/types/requests/fraudCheckRequest.ts#L10)
