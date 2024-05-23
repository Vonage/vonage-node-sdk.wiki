[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / DeliveryReceipt

# Type alias: DeliveryReceipt

> **DeliveryReceipt**: `object`

Interface representing a delivery receipt for an SMS message.

Describes the structure of a delivery receipt containing information about the message's delivery status.

## Type declaration

### apiKey?

> `optional` **apiKey**: `string`

The API key that sent the SMS (optional).

### clientRef?

> `optional` **clientRef**: `string`

Your client reference for the message (optional).

### errCode?

> `optional` **errCode**: `string`

The status of the request (optional).

### messageId?

> `optional` **messageId**: `string`

The Vonage ID for this message (optional).

### messageTimestamp?

> `optional` **messageTimestamp**: `string`

The time when Vonage started to push this Delivery Receipt to your webhook endpoint (optional).

### msisdn?

> `optional` **msisdn**: `string`

The recipient's phone number in E.164 format (optional).

### networkCode?

> `optional` **networkCode**: `string`

The Mobile Country Code Mobile Network Code (MCCMNC) of the carrier (optional).

### nonce?

> `optional` **nonce**: `string`

A random string forming part of the signed set of parameters for validation (optional).

### price?

> `optional` **price**: `string`

The cost of the message (optional).

### scts?

> `optional` **scts**: `string`

When the Delivery Receipt was received from the carrier in YYMMDDHHMM format (optional).

### sig?

> `optional` **sig**: `string`

The hash of the request parameters, a timestamp, and the signature secret (optional).

### status?

> `optional` **status**: `string`

A code explaining the message's delivery status (optional).

### timestamp?

> `optional` **timestamp**: `string`

A Unix timestamp representation of 'messageTimestamp' (optional).

### to?

> `optional` **to**: `string`

The SenderID set in the 'from' field of the request (optional).

## Source

[packages/sms/lib/types/Responses/DeliveryReceipt.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/types/Responses/DeliveryReceipt.ts#L6)
