[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersOwnedNumber

# Type alias: NumbersOwnedNumber

> **NumbersOwnedNumber**: `object`

Represents an owned phone number with its details.

## Type declaration

### country?

> `optional` **country**: [`Country`](Vonage%20Numbers.Type.Country.md)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

### features?

> `optional` **features**: [`Feature`](Vonage%20Numbers.Enumeration.Feature.md)[]

The capabilities/features of the phone number, such as SMS, VOICE, or MMS.
Example: ["SMS", "VOICE"].

### messagesCallbackType?

> `optional` **messagesCallbackType**: `string`

The type of messages callback for the number.
Example: "app".

### messagesCallbackValue?

> `optional` **messagesCallbackValue**: `string`

The value associated with the messages callback.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

### moHttpUrl?

> `optional` **moHttpUrl**: `string`

The URL of the webhook endpoint that handles inbound messages for the number.
Example: "https://example.com/webhooks/inbound-sms".

### msisdn?

> `optional` **msisdn**: `string`

The owned phone number.
Example: "447700900000".

### type?

> `optional` **type**: [`LineType`](Vonage%20Numbers.Enumeration.LineType.md)

The type of phone number.
Example: "mobile-lvn" or "landline".

### voiceCallbackType?

> `optional` **voiceCallbackType**: `string`

The type of voice callback for the number.
Example: "app" or "sip".

### voiceCallbackValue?

> `optional` **voiceCallbackValue**: `string`

The value associated with the voice callback.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

## Source

[numbers/lib/types/NumbersOwnedNumber.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersOwnedNumber.ts#L7)
