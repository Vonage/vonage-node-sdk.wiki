[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / SMSMessageResponse

# Type alias: SMSMessageResponse

> **SMSMessageResponse**: `object`

Interface representing an SMS message response.

Describes the structure of a response containing information about an SMS message's status and details.

## Type declaration

### account-ref?

> `optional` **account-ref**: `string`

An optional string used to identify separate accounts using the SMS endpoint for billing purposes (optional).

### client-ref?

> `optional` **client-ref**: `string`

Your client reference for the message (optional).

### message-id

> **message-id**: `string`

The unique ID of the SMS message.

### message-price

> **message-price**: `string`

The estimated cost of the SMS message.

### network

> **network**: `string`

The estimated ID of the network of the recipient.

### remaining-balance

> **remaining-balance**: `string`

Your estimated remaining balance after sending the SMS.

### status

> **status**: [`SMSStatus`](Vonage%20SMS.Enumeration.SMSStatus.md)

The status of the SMS message.

### to

> **to**: `string`

The recipient's phone number in E.164 format.

## Source

[packages/sms/lib/types/Responses/SMSMessageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/types/Responses/SMSMessageResponse.ts#L7)
