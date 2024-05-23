[**Vonage Number Insights V2**](Vonage%20Number%20Insights%20V2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Number Insights V2](Vonage%20Number%20Insights%20V2/README.md) / FraudScore

# Type alias: FraudScore

> **FraudScore**: `object`

Represents the result of the fraud_score insight operation.

## Type declaration

### label

> **label**: [`Label`](Vonage%20Number%20Insights%20V2.Enumeration.Label.md)

Mapping of risk score to a verbose description.
Must be one of the values from the 'Label' enum.

### riskRecommendation

> **riskRecommendation**: [`RiskRecommendation`](Vonage%20Number%20Insights%20V2.Enumeration.RiskRecommendation.md)

Recommended action based on the riskScore.
Must be one of the values from the 'RiskRecommendation' enum.

### riskScore

> **riskScore**: `string`

Score derived from evaluating fraud-related data associated with the phone number.

### status

> **status**: [`Status`](Vonage%20Number%20Insights%20V2.Enumeration.Status.md)

The status of the fraud_score call.
Must be one of the values from the 'Status' enum.

## Source

[number-insight-v2/lib/types/fraudScore.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insight-v2/lib/types/fraudScore.ts#L6)
