[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageSIPStatusBody

# Type alias: MessageSIPStatusBody

> **MessageSIPStatusBody**: `object` & [`MessageSIPBody`](Vonage%20Conversations.Type.MessageSIPBody.md)

SIP and RTC message body with status

## Remarks

This is the same body for RTC and SIP

## Type declaration

### direction

> **direction**: [`CallDirection`](Vonage%20Voice.Enumeration.CallDirection.md)

Direction of the call

### duration

> **duration**: `string`

Call duration

### endTime

> **endTime**: `string`

Time of the end of the call

### from

> **from**: `string`

Phone number of the caller

### networkCode

> **networkCode**: `string`

Network code of the caller

### price

> **price**: `string`

Price for the call

### rate

> **rate**: `string`

Rate per minute

### requestTime

> **requestTime**: `string`

Time of the request

### startTime

> **startTime**: `string`

Time of the start of the call

### state

> **state**: `object`

State of the call

### state.status

> **status**: [`CallStatus`](Vonage%20Voice.Enumeration.CallStatus.md)

Status of the call

### status

> **status**: [`CallStatus`](Vonage%20Voice.Enumeration.CallStatus.md)

Status of the call

### to

> **to**: `string`

Phone number

## Source

[conversations/lib/types/messageSIPStatusBody.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageSIPStatusBody.ts#L9)
