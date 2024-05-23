[**Vonage Number Insights V2**](Vonage%20Number%20Insights%20V2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Number Insights V2](Vonage%20Number%20Insights%20V2/README.md) / FraudCheckResponse

# Type alias: FraudCheckResponse

> **FraudCheckResponse**: `object` & `Omit`\<[`FraudCheck`](Vonage%20Number%20Insights%20V2.Type.FraudCheck.md), `"requestId"` \| `"fraudScore"` \| `"simSwap"`\>

Represents the response from a fraud check request.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### fraud\_score

> **fraud\_score**: [`FraudScoreResponse`](Vonage%20Number%20Insights%20V2.Type.FraudScoreResponse.md)

The response data for the 'fraud_score' insight operation.

### request\_id

> **request\_id**: `string`

Unique UUID for this request for reference.

### sim\_swap

> **sim\_swap**: [`SimSwap`](Vonage%20Number%20Insights%20V2.Type.SimSwap.md)

The response data for the 'sim_swap' insight operation.

## Source

[number-insight-v2/lib/types/responses/fraudCheckResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insight-v2/lib/types/responses/fraudCheckResponse.ts#L12)
