[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / SMSRequestBody

# Type alias: SMSRequestBody

> **SMSRequestBody**: `object`

Interface representing the request body for sending an SMS.

Describes the structure of the request body used when sending an SMS message.

## Type declaration

### body?

> `optional` **body**: `string`

Hex-encoded binary data (optional).

### callback?

> **callback?**: `string`

The webhook endpoint for the delivery receipt (optional).

### client-ref?

> `optional` **client-ref**: `string`

Your own reference for the message (optional).

### client\_ref?

> **client\_ref?**: `string`

Your own reference for the message (optional).

### content-id?

> `optional` **content-id**: `string`

A string parameter for regulatory requirements (optional).

### entity-id?

> `optional` **entity-id**: `string`

A string parameter for regulatory requirements (optional).

### from

> **from**: `string`

The Alphanumeric senderID (if supported for the destination) or virtual number (specified in E.164 format) that
the SMS is being sent from.

### message-class?

> `optional` **message-class**: [`MessageClassEnum`](Vonage%20SMS.Enumeration.MessageClassEnum.md)

The Data Coding Scheme value of the message (optional).

### message\_class?

> **message\_class?**: `number`

The Data Coding Scheme value of the message (optional).

### protocol-id?

> `optional` **protocol-id**: `number`

The value of the protocol identifier to use (optional).

### status-report-req?

> `optional` **status-report-req**: `boolean`

Boolean indicating if a Delivery Receipt is requested (optional).

### text?

> `optional` **text**: `string`

The body of the message being sent (optional).

### to

> **to**: `string`

The recipient's phone number in E.164 format.

### ttl?

> **ttl?**: `number`

The duration in milliseconds for delivery attempts (optional).

### type?

> **type?**: [`TypeEnum`](Vonage%20SMS.Enumeration.TypeEnum.md)

The format of the message body (optional).

### udh?

> **udh?**: `string`

Custom Hex-encoded User Data Header (optional).

## Source

[packages/sms/lib/types/Requests/SMSRequestBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/types/Requests/SMSRequestBody.ts#L8)
