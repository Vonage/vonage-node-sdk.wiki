[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / Message

# Type alias: Message

> **Message**: [`SMSMessageResponse`](Vonage%20SMS.Type.SMSMessageResponse.md) & `object`

Type representing an SMS message.

Extends the structure of an SMS message response and includes additional optional properties.

## Type declaration

### accountRef?

> `optional` **accountRef**: `string`

An optional string used to identify separate accounts using the SMS endpoint for billing purposes (optional).

### clientRef?

> `optional` **clientRef**: `string`

Your client reference for the message (optional).

### messageId?

> `optional` **messageId**: `string`

The unique ID of the SMS message (optional).

### messagePrice?

> `optional` **messagePrice**: `string`

The estimated cost of the SMS message (optional).

### remainingBalance?

> `optional` **remainingBalance**: `string`

Your estimated remaining balance after sending the SMS (optional).

## Source

[packages/sms/lib/types/Message.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/types/Message.ts#L8)
