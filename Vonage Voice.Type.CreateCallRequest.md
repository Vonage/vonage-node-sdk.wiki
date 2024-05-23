[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CreateCallRequest

# Type alias: CreateCallRequest

> **CreateCallRequest**: `object` & `Omit`\<[`OutboundCall`](Vonage%20Voice.Type.OutboundCall.md), `"randomFromNumber"` \| `"eventUrl"` \| `"machineDetection"` \| `"advancedMachineDetection"` \| `"lengthTimer"` \| `"ringingTimer"`\>

Represents the request payload for creating a call, including various call settings.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### advanced\_machine\_detection

> **advanced\_machine\_detection**: `object` & `Omit`\<[`AdvancedMachineDetection`](Vonage%20Voice.Type.AdvancedMachineDetection.md), `"beepTimeout"`\>

Advanced machine detection settings, including beep timeout.

#### Type declaration

##### beep\_timeout?

> `optional` **beep\_timeout**: `number`

The beep timeout setting for advanced machine detection.

### event\_url?

> `optional` **event\_url**: `string`[]

An array of URLs for event callbacks during the call's lifecycle.

### length\_timer?

> `optional` **length\_timer**: `number`

The length timer setting for the call.

### machine\_detection?

> `optional` **machine\_detection**: [`MachineDetection`](Vonage%20Voice.Enumeration.MachineDetection.md)

The type of machine detection to use for the call.

### random\_from\_number?

> `optional` **random\_from\_number**: `boolean`

Specifies whether to use a random caller number for the call.

### ringing\_timer?

> `optional` **ringing\_timer**: `number`

The ringing timer setting for the call.

## Source

[voice/lib/types/Requests/CreateCallRequest.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Requests/CreateCallRequest.ts#L12)
