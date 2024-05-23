[**Vonage Number Insights V2**](Vonage%20Number%20Insights%20V2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Number Insights V2](Vonage%20Number%20Insights%20V2/README.md) / FraudCheck

# Type alias: FraudCheck

> **FraudCheck**: `object`

Represents the result of a fraud check request.

## Type declaration

### fraudScore?

> `optional` **fraudScore**: [`FraudScore`](Vonage%20Number%20Insights%20V2.Type.FraudScore.md)

The result of the 'fraud_score' insight operation (optional).

### phone

> **phone**: [`PhoneInfo`](Vonage%20Number%20Insights%20V2.Type.PhoneInfo.md)

An object containing information about the phone number used in the fraud check operation(s).

### requestId

> **requestId**: `string`

Unique UUID for this request for reference.

### simSwap?

> `optional` **simSwap**: [`SimSwap`](Vonage%20Number%20Insights%20V2.Type.SimSwap.md)

The result of the 'sim_swap' insight operation (optional).

### type

> **type**: `"phone"`

The type of lookup used in the request. Currently always 'phone'.

## Source

[number-insight-v2/lib/types/fraudCheck.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insight-v2/lib/types/fraudCheck.ts#L8)
