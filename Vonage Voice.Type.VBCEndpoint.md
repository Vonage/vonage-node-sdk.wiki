[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / VBCEndpoint

# Type alias: VBCEndpoint

> **VBCEndpoint**: `object`

Represents a Vonage Business Cloud (VBC) endpoint, which can be used as a call destination.

## Type declaration

### extension?

> `optional` **extension**: `string`

An optional extension associated with the VBC endpoint. If provided, the call will be directed to this extension.

### type

> **type**: `"vbc"`

Specifies the type of endpoint, which is 'vbc' for Vonage Business Cloud.

## Source

[voice/lib/types/Endpoint/VBCEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Endpoint/VBCEndpoint.ts#L4)
