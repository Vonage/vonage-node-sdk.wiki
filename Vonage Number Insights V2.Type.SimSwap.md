[**Vonage Number Insights V2**](Vonage%20Number%20Insights%20V2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Number Insights V2](Vonage%20Number%20Insights%20V2/README.md) / SimSwap

# Type alias: SimSwap

> **SimSwap**: `object`

Represents the result of the sim_swap insight operation.

## Type declaration

### reason?

> `optional` **reason**: `string`

The reason for a sim swap error response. Returned only if the sim swap check fails.

### status

> **status**: [`Status`](Vonage%20Number%20Insights%20V2.Enumeration.Status.md)

The status of the sim_swap call. Must be one of the values from the 'Status' enum.

### swapped?

> `optional` **swapped**: `boolean`

true if the sim was swapped in the last 7 days, false otherwise.
Returned only if the sim swap check succeeds.

## Source

[number-insight-v2/lib/types/simSwap.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/number-insight-v2/lib/types/simSwap.ts#L6)
