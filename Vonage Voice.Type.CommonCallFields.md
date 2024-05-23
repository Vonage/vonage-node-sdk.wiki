[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CommonCallFields

# Type alias: CommonCallFields

> **CommonCallFields**: `object`

Represents common fields for defining an outbound call, including the caller (from) and recipient (to) endpoints.

## Type declaration

### from

> **from**: `Omit`\<[`PSTNEndpoint`](Vonage%20Voice.Type.PSTNEndpoint.md), `"dtmfAnswer"`\>

The caller's endpoint information, excluding DTMF answer details.

### to

> **to**: [`CallEndpoint`](Vonage%20Voice.Type.CallEndpoint.md)

The recipient's endpoint information for the call.

## Source

[voice/lib/types/CommonCallFields.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/CommonCallFields.ts#L6)
