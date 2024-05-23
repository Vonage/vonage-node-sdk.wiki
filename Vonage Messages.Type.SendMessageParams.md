[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / SendMessageParams

# Type alias: SendMessageParams

> **SendMessageParams**: [`AnyMessengerParams`](Vonage%20Messages.Type.AnyMessengerParams.md) \| [`AnyViberParams`](Vonage%20Messages.Type.AnyViberParams.md) \| [`AnyWhatsAppParams`](Vonage%20Messages.Type.AnyWhatsAppParams.md) \| [`AnyMMSParams`](Vonage%20Messages.Type.AnyMMSParams.md) \| [`SMSParams`](Vonage%20Messages.Type.SMSParams.md)

Represents parameters for sending various types of messages.
This union type can be used to send messages across different platforms like
Messenger, MMS, SMS, Viber, WhatsApp, etc.
Use the corresponding Type for the specific message type you want to send.

## Source

[messages/lib/types/SendMessageParams.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/SendMessageParams.ts#L15)
