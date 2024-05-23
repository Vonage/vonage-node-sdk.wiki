[**Vonage Number Insights V2**](Vonage%20Number%20Insights%20V2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Number Insights V2](Vonage%20Number%20Insights%20V2/README.md) / FraudScoreResponse

# Type alias: FraudScoreResponse

> **FraudScoreResponse**: `object` & `Omit`\<[`FraudScore`](Vonage%20Number%20Insights%20V2.Type.FraudScore.md), `"riskRecommendation"` \| `"riskScore"`\>

Represents the response data for the 'fraud_score' insight operation.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### risk\_recommendation

> **risk\_recommendation**: [`RiskRecommendation`](Vonage%20Number%20Insights%20V2.Enumeration.RiskRecommendation.md)

Recommended action based on the risk_score.
Must be one of the values from the 'RiskRecommendation' enum.

### risk\_score

> **risk\_score**: `string`

Score derived from evaluating fraud-related data associated with the phone number.

## Source

[number-insight-v2/lib/types/responses/fraudScoreResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insight-v2/lib/types/responses/fraudScoreResponse.ts#L11)
