[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / SMSParams

# Type alias: SMSParams

> **SMSParams**: `object`

Type representing parameters for sending an SMS.

Describes the structure of parameters that can be used when sending an SMS, including sender, recipient,
message content, and additional options.

## Type declaration

### accountRef?

> `optional` **accountRef**: `string`

An optional string used to identify separate accounts using the SMS endpoint for billing purposes (optional).

### body?

> `optional` **body**: `string`

The binary body of the message (optional).

### callback?

> `optional` **callback**: `string`

The webhook callback URL for receiving delivery receipts (optional).

### clientRef?

> `optional` **clientRef**: `string`

Your client reference for the message (optional).

### contentId?

> `optional` **contentId**: `string`

An optional content ID for regulatory requirements (optional).

### entityId?

> `optional` **entityId**: `string`

An optional entity ID for regulatory requirements (optional).

### from

> **from**: `string`

The sender's phone number or name.

### messageClass?

> `optional` **messageClass**: [`MessageClassEnum`](Vonage%20SMS.Enumeration.MessageClassEnum.md)

The message class (optional).

### protocolId?

> `optional` **protocolId**: `number`

The protocol identifier for binary messages (optional).

### statusReportReq?

> `optional` **statusReportReq**: `boolean`

Indicates if a delivery receipt is requested (optional).

### text?

> `optional` **text**: `string`

The text content of the SMS message (optional).

### title?

> `optional` **title**: `string`

The title of the message (optional).

### to

> **to**: `string`

The recipient's phone number in E.164 format.

### ttl?

> `optional` **ttl**: `number`

The time-to-live (TTL) duration in milliseconds for delivery attempts (optional).

### type?

> `optional` **type**: [`TypeEnum`](Vonage%20SMS.Enumeration.TypeEnum.md)

The format of the message body (optional).

### udh?

> `optional` **udh**: `string`

The User Data Header (UDH) for binary messages (optional).

### url?

> `optional` **url**: `string`

The URL for WAP Push messages (optional).

### validity?

> `optional` **validity**: `string`

The validity period of the message (optional).

## Source

[packages/sms/lib/types/SMSParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/types/SMSParams.ts#L9)
