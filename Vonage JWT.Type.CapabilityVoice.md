[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityVoice

# Type alias: CapabilityVoice

> **CapabilityVoice**: `object`

Represents the voice-related capabilities configuration for an application.

## Link

https://developer.vonage.com/en/getting-started/concepts/webhooks?lang=voice

## Type declaration

### conversationsTTL

> **conversationsTTL**: `number`

Conversation TTL

#### Remarks

The length of time named conversations will remain active for after
creation, in hours. 0 means infinite. Maximum value is 744 (i.e., 31 days).

### paymentEnabled

> **paymentEnabled**: `boolean`

Indicates whether payment is enabled.

### payments

> **payments**: `object`

Payment gateway configuration.

### payments.gateways

> **gateways**: `unknown`[]

List of payment gateways.

### region

> **region**: [`VoiceRegions`](Vonage%20JWT.Enumeration.VoiceRegions.md) \| `string`

Region to round calls

#### Remarks

Selecting a region means all inbound, programmable SIP and SIP connect
calls will be sent to the selected region unless the call is sent to a
regional endpoint. If the call is using a regional endpoint, this will
override the application setting.

### signedCallbacks

> **signedCallbacks**: `boolean`

Whether to use signed webhooks for voice events.

#### Remarks

Refer to [https://developer.vonage.com/en/getting-started/concepts/webhooks#decoding-signed-webhooks](https://developer.vonage.com/en/getting-started/concepts/webhooks#decoding-signed-webhooks) for more information.

### webhooks

> **webhooks**: `object`

Webhook configuration for voice events.

### webhooks.answerUrl

> **answerUrl**: [`AnswerCallbackUrl`](Vonage%20JWT.Type.AnswerCallbackUrl.md)

Webhook for voice call answer events.

### webhooks.eventUrl

> **eventUrl**: [`EventCallbackUrl`](Vonage%20JWT.Type.EventCallbackUrl.md)

Webhook for events related to voice calls.

### webhooks.fallbackAnswerUrl

> **fallbackAnswerUrl**: [`FallbackAnswerUrl`](Vonage%20JWT.Type.FallbackAnswerUrl.md)

Webhook for fallback voice call answer events.

## Source

[applications/lib/types/CapabilityVoice.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/CapabilityVoice.ts#L62)
