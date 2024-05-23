[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / SIPEndpoint

# Type alias: SIPEndpoint

> **SIPEndpoint**: `object`

Represents a SIP (Session Initiation Protocol) endpoint, which can be used as a call destination.

## Type declaration

### headers?

> `optional` **headers**: `Record`\<`string`, `unknown`\>[]

An optional array of headers as key-value pairs. These headers can be included in the SIP request.

### type

> **type**: `"sip"`

Specifies the type of endpoint, which is 'sip' for SIP URIs.

### uri

> **uri**: `string`

The SIP URI associated with the endpoint.

## Source

[voice/lib/types/Endpoint/SIPEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Endpoint/SIPEndpoint.ts#L4)
