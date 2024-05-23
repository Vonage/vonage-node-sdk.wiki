[**Vonage Verify v2**](Vonage%20Verify%20v2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify v2](Vonage%20Verify%20v2/README.md) / WhatsAppWorkflow

# Type alias: WhatsAppWorkflow

> **WhatsAppWorkflow**: `object`

Represents a workflow for sending a verification code via WhatsApp.

## Type declaration

### channel

> **channel**: [`WHATSAPP`](Vonage%20Verify%20v2.Enumeration.Channels.md#whatsapp)

The communication channel for sending the verification code.

### from?

> `optional` **from**: `string`

(Optional) The sender's phone number or identifier for the WhatsApp
message.

### to

> **to**: `string`

The recipient's phone number where the verification code will be sent,
typically in the E.164 format.

## Source

[verify2/lib/types/whatsAppWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify2/lib/types/whatsAppWorkflow.ts#L6)
