[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CallDetail

# Type alias: CallDetail

> **CallDetail**: [`CommonCallFields`](Vonage%20Voice.Type.CommonCallFields.md) & [`BasicCallDetail`](Vonage%20Voice.Type.BasicCallDetail.md) & `object`

Represents detailed information about a call, including common call fields, call direction, rate, price, start time,
end time, and network information.

## Type declaration

### direction

> **direction**: [`CallDirection`](Vonage%20Voice.Enumeration.CallDirection.md)

The direction of the call, indicating whether it is inbound or outbound.

### endTime

> **endTime**: `string`

The end time of the call in a string format.

### network

> **network**: `string`

The network information related to the call.

### price

> **price**: `string`

The price of the call in a string format.

### rate

> **rate**: `string`

The rate associated with the call in a string format.

### startTime

> **startTime**: `string`

The start time of the call in a string format.

## Source

[voice/lib/types/CallDetail.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/CallDetail.ts#L9)
