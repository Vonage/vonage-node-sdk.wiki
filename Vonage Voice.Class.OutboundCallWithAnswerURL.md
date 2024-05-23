[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / OutboundCallWithAnswerURL

# Class: ~~OutboundCallWithAnswerURL~~

Represents an outbound call with an answer URL.

## Deprecated

This class is deprecated. Please update to use the CallWithAnswerURL type

## Extends

- `OutboundCall`

## Constructors

### new OutboundCallWithAnswerURL()

> **new OutboundCallWithAnswerURL**(`answerUrl`, `to`, `from`?): [`OutboundCallWithAnswerURL`](Vonage%20Voice.Class.OutboundCallWithAnswerURL.md)

Creates a new outbound call with an answer URL.

#### Parameters

• **answerUrl**: `string`

The answer URL for the call.

• **to**: [`CallEndpoint`](Vonage%20Voice.Type.CallEndpoint.md)

The call endpoint to which the outbound call will be made.

• **from?**: [`PhoneEndpoint`](Vonage%20Voice.Type.PhoneEndpoint.md)

The phone endpoint object representing the caller's information.

#### Returns

[`OutboundCallWithAnswerURL`](Vonage%20Voice.Class.OutboundCallWithAnswerURL.md)

#### Overrides

`OutboundCall.constructor`

#### Source

[voice/lib/classes/OutboundCallWithAnswerURL.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCallWithAnswerURL.ts#L38)

## Properties

### ~~answerUrl~~

> **answerUrl**: `string`[]

The list of answer URLs.

#### Deprecated

Use `answer_url` instead.

#### Source

[voice/lib/classes/OutboundCallWithAnswerURL.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCallWithAnswerURL.ts#L29)

***

### ~~answer\_url~~

> **answer\_url**: `string`[]

The list of answer URLs.

#### Source

[voice/lib/classes/OutboundCallWithAnswerURL.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCallWithAnswerURL.ts#L22)

***

### ~~eventMethod?~~

> `optional` **eventMethod**: [`HttpMethod`](Vonage%20Voice.Enumeration.HttpMethod.md)

The HTTP method to use for event notifications (optional).

#### Inherited from

`OutboundCall.eventMethod`

#### Source

[voice/lib/classes/OutboundCall.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCall.ts#L39)

***

### ~~eventUrl?~~

> `optional` **eventUrl**: `string`[]

The list of event URLs (optional).

#### Inherited from

`OutboundCall.eventUrl`

#### Source

[voice/lib/classes/OutboundCall.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCall.ts#L34)

***

### ~~from?~~

> `optional` **from**: [`PhoneEndpoint`](Vonage%20Voice.Type.PhoneEndpoint.md)

The phone endpoint object representing the caller's information.

#### Inherited from

`OutboundCall.from`

#### Source

[voice/lib/classes/OutboundCall.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCall.ts#L24)

***

### ~~lengthTimer?~~

> `optional` **lengthTimer**: `number`

The length timer for the call (optional).

#### Inherited from

`OutboundCall.lengthTimer`

#### Source

[voice/lib/classes/OutboundCall.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCall.ts#L49)

***

### ~~machineDetection?~~

> `optional` **machineDetection**: [`MachineDetectionBehavior`](Vonage%20Voice.Enumeration.MachineDetectionBehavior.md)

The machine detection behavior (optional).

#### Inherited from

`OutboundCall.machineDetection`

#### Source

[voice/lib/classes/OutboundCall.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCall.ts#L44)

***

### ~~randomFromNumber?~~

> `optional` **randomFromNumber**: `boolean`

Indicates whether to use a random from number (optional).

#### Inherited from

`OutboundCall.randomFromNumber`

#### Source

[voice/lib/classes/OutboundCall.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCall.ts#L29)

***

### ~~ringingTimer?~~

> `optional` **ringingTimer**: `number`

The ringing timer for the call (optional).

#### Inherited from

`OutboundCall.ringingTimer`

#### Source

[voice/lib/classes/OutboundCall.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCall.ts#L54)

***

### ~~to~~

> **to**: [`CallEndpoint`](Vonage%20Voice.Type.CallEndpoint.md)[]

The list of call endpoints to which the outbound call will be made.

#### Inherited from

`OutboundCall.to`

#### Source

[voice/lib/classes/OutboundCall.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/OutboundCall.ts#L19)
