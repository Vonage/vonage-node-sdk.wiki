[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / PSTNEndpoint

# Type alias: PSTNEndpoint

> **PSTNEndpoint**: `object`

Represents a PSTN (Public Switched Telephone Network) endpoint, which can be used as a call destination.

## Type declaration

### dtmfAnswer?

> `optional` **dtmfAnswer**: `string`

An optional DTMF (Dual-Tone Multi-Frequency) answer string. When provided,
it enables automated call answering by sending DTMF tones.

### number

> **number**: `string`

The phone number associated with the endpoint.

### type

> **type**: `"phone"`

Specifies the type of endpoint, which is 'phone' for phone numbers.

## Source

[voice/lib/types/Endpoint/PSTNEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Endpoint/PSTNEndpoint.ts#L4)
