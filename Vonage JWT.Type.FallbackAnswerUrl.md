[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / FallbackAnswerUrl

# Type alias: FallbackAnswerUrl

> **FallbackAnswerUrl**: `object` & [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

The fallback answer url can optionally be configured. This is used when
answer url is offline or returning an HTTP error code.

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

[applications/lib/types/CapabilityVoice.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/CapabilityVoice.ts#L45)
