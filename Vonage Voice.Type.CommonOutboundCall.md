[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CommonOutboundCall

# Type alias: CommonOutboundCall

> **CommonOutboundCall**: `Omit`\<[`CommonCallFields`](Vonage%20Voice.Type.CommonCallFields.md), `"to"`\> & `object`

Represents common fields for defining an outbound call, including the caller (from) and recipient (to) endpoints,
along with additional call parameters.

## Type declaration

### advancedMachineDetection?

> `optional` **advancedMachineDetection**: [`AdvancedMachineDetection`](Vonage%20Voice.Type.AdvancedMachineDetection.md)

Advanced machine detection settings for the call.

### eventMethod?

> `optional` **eventMethod**: [`HttpMethod`](Vonage%20Voice.Enumeration.HttpMethod.md)

The HTTP method to use when sending events to the specified event URLs.

### eventUrl?

> `optional` **eventUrl**: `string`[]

An array of URLs to notify with call events.

### lengthTimer?

> `optional` **lengthTimer**: `number`

The length of time to wait for call answer, in seconds.

### machineDetection?

> `optional` **machineDetection**: [`MachineDetectionBehavior`](Vonage%20Voice.Enumeration.MachineDetectionBehavior.md)

Specifies the behavior for machine detection during the call.

### ringingTimer?

> `optional` **ringingTimer**: `number`

The length of time to wait for the call to ring before considering it unanswered, in seconds.

### to

> **to**: [`CallEndpoint`](Vonage%20Voice.Type.CallEndpoint.md)[]

An array of recipient endpoints for the call.

## Source

[voice/lib/types/CommonOutboundCall.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/CommonOutboundCall.ts#L10)
