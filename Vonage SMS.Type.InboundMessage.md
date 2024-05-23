[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / InboundMessage

# Type alias: InboundMessage

> **InboundMessage**: `object`

Interface representing an inbound SMS message.

Describes the structure of an inbound SMS message, including its properties and details.

## Type declaration

### api-key

> **api-key**: `string`

The Vonage API Key of the receiving account.

### concat

> **concat**: `string`

Indicates whether this is a concatenated message.

### concat-part

> **concat-part**: `string`

The number of this part in the concatenated message.

### concat-ref

> **concat-ref**: `string`

The transaction reference for concatenated messages.

### concat-total

> **concat-total**: `string`

The total number of parts in this concatenated message.

### data

> **data**: `string`

The content of this message, if the type is binary.

### keyword

> **keyword**: `string`

The first word in the message body, converted to uppercase.

### message-timestamp

> **message-timestamp**: `string`

The time when Vonage started to push this Inbound SMS to your webhook endpoint.

### messageId

> **messageId**: `string`

The unique ID of the inbound message.

### msisdn

> **msisdn**: `string`

The phone number that this inbound message was sent from in E.164 format.

### nonce

> **nonce**: `string`

A random string that forms part of the signed set of parameters for validation.

### text

> **text**: `string`

The message body for this inbound message.

### timestamp

> **timestamp**: `string`

A Unix timestamp representation of 'message-timestamp'.

### to

> **to**: `string`

The phone number the message was sent to (virtual number) in E.164 format.

### type

> **type**: [`TypeEnum`](Vonage%20SMS.Enumeration.TypeEnum.md) \| `string`

The format of the message body.

### udh

> **udh**: `string`

The hex encoded User Data Header, if the type is binary.

## Source

[packages/sms/lib/types/InboundMessage.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/types/InboundMessage.ts#L8)
