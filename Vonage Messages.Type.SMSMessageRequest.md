[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / SMSMessageRequest

# Type alias: SMSMessageRequest

> **SMSMessageRequest**: `object`

Represents a request for sending a text message via the SMS (Short Message Service) channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### channel

> **channel**: `"sms"`

The channel through which the message will be sent, which is 'sms' for SMS.

### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

### from

> **from**: `string`

The sender's phone number or identifier.

### message\_type

> **message\_type**: `"text"`

The type of the message, which is 'text' for a text message.

### sms?

> `optional` **sms**: `object`

### sms.content\_id?

> `optional` **content\_id**: `string`

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

### sms.encoding\_type?

> `optional` **encoding\_type**: `"unicode"` \| `"text"` \| `"auto"`

The encoding type to use for the message. If set to either text or
unicode the specified type will be used. If set to auto (the default),
the Messages API will automatically set the type based on the content
of text; i.e. if unicode characters are detected in text, then the
message will be encoded as unicode, and otherwise as text.

#### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

### sms.entity\_id?

> `optional` **entity\_id**: `string`

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

#### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

### text

> **text**: `string`

The text content of the message.

### to

> **to**: `string`

The recipient's phone number.

## Source

[messages/lib/types/Requests/SMSMessageRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/SMSMessageRequest.ts#L11)
