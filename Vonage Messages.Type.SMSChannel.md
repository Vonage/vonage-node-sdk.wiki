[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / SMSChannel

# Type alias: SMSChannel

> **SMSChannel**: `object` & [`SMSParams`](Vonage%20Messages.Type.SMSParams.md)

Represents an SMS channel message, combining the channel type with SMS-specific parameters.

This type includes the `channel` field specifying the SMS channel and combines
it with the SMS message parameters defined in `SMSParams`.

## Type declaration

### channel

> **channel**: [`SMS`](Vonage%20Messages.Enumeration.Channels.md#sms)

### sms?

> `optional` **sms**: [`SMSExtraParams`](Vonage%20Messages.Type.SMSExtraParams.md)

### ttl?

> `optional` **ttl**: `number`

The duration in seconds the delivery of an SMS will be attempted. By
default Vonage attempts delivery for 72 hours, however the maximum
effective value depends on the operator and is typically 24 - 48 hours.
We recommend this value should be kept at its default or at least 30 minutes.

## Source

[messages/lib/types/Channels/SMSParams.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Channels/SMSParams.ts#L53)
