[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityVoiceResponse

# Type alias: CapabilityVoiceResponse

> **CapabilityVoiceResponse**: `object` & `Omit`\<[`CapabilityVoice`](Vonage%20JWT.Type.CapabilityVoice.md), `"webhooks"` \| `"paymentEnabled"` \| `"signedCallbacks"` \| `"conversationsTTL"`\>

Represents the response for voice-related capabilities configuration.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### conversations\_ttl

> **conversations\_ttl**: `number`

The length of time named conversations will remain active for after creation, in hours.
  0 means infinite. Maximum value is 744 (i.e., 31 days).

### payment\_enabled

> **payment\_enabled**: `boolean`

Indicates whether payment is enabled.

### signed\_callbacks

> **signed\_callbacks**: `boolean`

Whether to use signed webhooks for voice events.
  Refer to [the Webhooks documentation](https://developer.vonage.com/en/getting-started/concepts/webhooks#decoding-signed-webhooks) for more information.

### webhooks

> **webhooks**: `object`

Webhook configuration for voice events.

### webhooks.answer\_url

> **answer\_url**: [`AnswerUrlResponse`](Vonage%20JWT.Type.AnswerUrlResponse.md)

Webhook for voice call answer events.

### webhooks.event\_url

> **event\_url**: [`EventUrlResponse`](Vonage%20JWT.Type.EventUrlResponse.md)

Webhook for events related to voice calls.

### webhooks.fallback\_answer\_url

> **fallback\_answer\_url**: [`FallbackAnswerUrlResponse`](Vonage%20JWT.Type.FallbackAnswerUrlResponse.md)

Webhook for fallback voice call answer events.

## Source

[applications/lib/types/Response/CapabilityVoiceResponse.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/CapabilityVoiceResponse.ts#L71)
