[**Vonage Number Insights V2**](Vonage%20Number%20Insights%20V2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Number Insights V2](Vonage%20Number%20Insights%20V2/README.md) / PhoneInfo

# Type alias: PhoneInfo

> **PhoneInfo**: `object`

Represents information about a phone number.

## Type declaration

### carrier?

> `optional` **carrier**: `string`

The name of the network carrier (optional).
Included if insights included 'fraud_score'.

### phone

> **phone**: `string`

The phone number.

### type?

> `optional` **type**: `string`

Type of phone (optional). Examples include Mobile, Landline, VOIP, PrePaid, Personal, Toll-Free.
Included if insights included 'fraud_score'.

## Source

[number-insight-v2/lib/types/phoneInfo.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insight-v2/lib/types/phoneInfo.ts#L4)
