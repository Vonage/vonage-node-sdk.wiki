[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersUpdateParams

# Type alias: NumbersUpdateParams

> **NumbersUpdateParams**: `object`

Represents parameters for updating phone numbers.

## Type declaration

### appId?

> `optional` **appId**: `string`

The application ID associated with the phone number.

### ~~applicationId?~~

> `optional` **applicationId**: `string`

The application ID associated with the phone number.

#### Deprecated

Please use app_id

### country

> **country**: [`Country`](Vonage%20Numbers.Type.Country.md)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

### ~~messagesCallbackType?~~

> `optional` **messagesCallbackType**: [`MessagesCallbackTypeEnum`](Vonage%20Numbers.Enumeration.MessagesCallbackTypeEnum.md)

The type of messages callback: "app".

#### Deprecated

Use voiceCallbackType instead.

### ~~messagesCallbackValue?~~

> `optional` **messagesCallbackValue**: `string`

The value for messages callback.

#### Deprecated

Use voiceCallbackValue instead.

### moHttpUrl?

> `optional` **moHttpUrl**: `string`

The URL of the webhook endpoint that handles inbound messages.

### moSmppSysType?

> `optional` **moSmppSysType**: `string`

The system type for SMPP MO messages.

### msisdn

> **msisdn**: `string`

The phone number in E.164 format.
Example: "+1234567890".

### voiceCallbackType?

> `optional` **voiceCallbackType**: [`VoiceCallbackTypeEnum`](Vonage%20Numbers.Enumeration.VoiceCallbackTypeEnum.md)

The type of voice callback: "sip", "tel", or "app".

### voiceCallbackValue?

> `optional` **voiceCallbackValue**: `string`

The value for voice callback.

### voiceStatusCallback?

> `optional` **voiceStatusCallback**: `string`

The URL of the voice status callback.

## Source

[numbers/lib/types/NumbersUpdateParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersUpdateParams.ts#L7)
