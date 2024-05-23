[**Vonage Verify v2**](Vonage%20Verify%20v2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify v2](Vonage%20Verify%20v2/README.md) / VerificationRequestParams

# Type alias: VerificationRequestParams

> **VerificationRequestParams**: `object`

Represents parameters for creating a verification request for sending
verification codes via different communication channels.

## Type declaration

### brand

> **brand**: `string`

The brand associated with the verification request.

### channelTimeout?

> `optional` **channelTimeout**: `number`

(Optional) The timeout duration for the verification channel in seconds.

### clientRef?

> `optional` **clientRef**: `string`

(Optional) The client reference associated with the verification request.

### code?

> `optional` **code**: `string`

(Optional) The verification code to be sent.

### codeLength?

> `optional` **codeLength**: `4` \| `5` \| `6` \| `7` \| `8` \| `9` \| `10`

(Optional) The length of the verification code, if not provided,
defaults to 4 digits.

### fraudCheck?

> `optional` **fraudCheck**: `boolean`

(Optional) Indicates whether fraud checking is enabled for the
verification request.

### locale?

> `optional` **locale**: [`VerifyLocale`](Vonage%20Verify%20v2.Enumeration.VerifyLocale.md) \| `string`

(Optional) The locale for the verification request.

### workflow

> **workflow**: ([`EmailWorkflow`](Vonage%20Verify%20v2.Type.EmailWorkflow.md) \| [`SMSWorkflow`](Vonage%20Verify%20v2.Type.SMSWorkflow.md) \| [`SilentAuthWorkflow`](Vonage%20Verify%20v2.Type.SilentAuthWorkflow.md) \| [`VoiceWorkflow`](Vonage%20Verify%20v2.Type.VoiceWorkflow.md) \| [`WhatsAppInteractiveWorkflow`](Vonage%20Verify%20v2.Type.WhatsAppInteractiveWorkflow.md) \| [`WhatsAppWorkflow`](Vonage%20Verify%20v2.Type.WhatsAppWorkflow.md))[]

An array of workflow configurations for sending verification codes via
different channels. Each element in the array corresponds to a specific
channel workflow.

## Source

[verify2/lib/types/verifcationRequestParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify2/lib/types/verifcationRequestParams.ts#L13)
