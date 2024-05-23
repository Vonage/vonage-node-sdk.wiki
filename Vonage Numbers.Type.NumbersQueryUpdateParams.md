[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersQueryUpdateParams

# Type alias: NumbersQueryUpdateParams

> **NumbersQueryUpdateParams**: `object`

Represents parameters for updating phone number settings.

## Type declaration

### app\_id?

> `optional` **app\_id**: `string`

An Application ID.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

### country

> **country**: [`Country`](Vonage%20Numbers.Type.Country.md)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

### ~~messagesCallbackType?~~

> `optional` **messagesCallbackType**: [`MessagesCallbackTypeEnum`](Vonage%20Numbers.Enumeration.MessagesCallbackTypeEnum.md)

The messages callback type.

#### Deprecated

### ~~messagesCallbackValue?~~

> `optional` **messagesCallbackValue**: `string`

The messages callback value.

#### Deprecated

### moHttpUrl?

> `optional` **moHttpUrl**: `string`

The HTTP URL for handling MO (Mobile Originated) messages.

### moSmppSysType?

> `optional` **moSmppSysType**: `string`

The SMPP system type for MO (Mobile Originated) messages.

### msisdn

> **msisdn**: `string`

The phone number.
Example: "447700900000".

### voiceCallbackType?

> `optional` **voiceCallbackType**: [`VoiceCallbackTypeEnum`](Vonage%20Numbers.Enumeration.VoiceCallbackTypeEnum.md)

The voice callback type.

### voiceCallbackValue?

> `optional` **voiceCallbackValue**: `string`

The voice callback value.

### voiceStatusCallback?

> `optional` **voiceStatusCallback**: `string`

The voice status callback URL.

## Source

[numbers/lib/types/NumbersQueryUpdateParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersQueryUpdateParams.ts#L7)
