[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / EventCallbackUrl

# Type alias: EventCallbackUrl

> **EventCallbackUrl**: `object` & [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

Vonage numbers that are linked to Vonage applications will use the answer_url
to retrieve an NCCO, and the event url to send call status information to you

## Link

https://developer.vonage.com/en/getting-started/concepts/webhooks?lang=voice

## Type declaration

### connectTimeout?

> `optional` **connectTimeout**: `number`

Connection timeout in milliseconds.

### socketTimeout?

> `optional` **socketTimeout**: `number`

Socket timeout in milliseconds.

## Source

[applications/lib/types/CapabilityVoice.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/CapabilityVoice.ts#L26)
