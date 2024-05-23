[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / SMSExtraParams

# Type alias: SMSExtraParams

> **SMSExtraParams**: `object`

## Type declaration

### contentId?

> `optional` **contentId**: `string`

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

### encodingType?

> `optional` **encodingType**: `"unicode"` \| `"text"` \| `"auto"`

The encoding type to use for the message. If set to either text or
unicode the specified type will be used. If set to auto (the default),
the Messages API will automatically set the type based on the content
of text; i.e. if unicode characters are detected in text, then the
message will be encoded as unicode, and otherwise as text.

#### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

### entityId?

> `optional` **entityId**: `string`

A string parameter that satisfies regulatory requirements when sending
an SMS to specific countries.

#### Link

https://api.support.vonage.com/hc/en-us/sections/200622473-Country-Specific-Features-and-Restrictions

## Source

[messages/lib/types/Channels/SMSParams.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Channels/SMSParams.ts#L18)
