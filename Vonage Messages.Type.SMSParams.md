[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / SMSParams

# Type alias: SMSParams

> **SMSParams**: `object` & [`MessageParamsText`](Vonage%20Messages.Type.MessageParamsText.md)

Represents the parameters for sending an SMS message.

This type is an alias for `MessageParamsText` and is used when creating an SMS message.

## Remarks

The purpose of this type is to ensure a consistent interface for SMS
message parameters, making it easier to extend or modify the type in the
future without impacting existing code that uses it.
It is based on the `MessageParamsText` type.

## Type declaration

### sms?

> `optional` **sms**: [`SMSExtraParams`](Vonage%20Messages.Type.SMSExtraParams.md)

## Source

[messages/lib/types/Channels/SMSParams.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Channels/SMSParams.ts#L16)
