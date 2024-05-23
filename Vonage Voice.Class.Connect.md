[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / Connect

# Class: Connect

Represents a Connect action in the Nexmo Call Control Object (NCCO) for making voice calls.

## Implements

- `ConnectAction`
- `Serializable`

## Constructors

### new Connect()

> **new Connect**(`endpoint`, `from`?, `randomFromNumber`?, `eventType`?, `timeout`?, `limit`?, `machineDetection`?, `eventUrl`?, `eventMethod`?, `ringbackTone`?): [`Connect`](Vonage%20Voice.Class.Connect.md)

Create a new Connect instance.

#### Parameters

• **endpoint**: [`CallEndpoint`](Vonage%20Voice.Type.CallEndpoint.md)

An array of CallEndpoint objects representing the endpoints to connect to in the call.

• **from?**: `string`

The caller's phone number to display as the caller ID.

• **randomFromNumber?**: `boolean`

Set to true to use a random phone number as the caller ID.

• **eventType?**: [`SYNCHRONOUS`](Vonage%20Voice.Enumeration.ConnectEventType.md#synchronous)

The event type for call progress events.

• **timeout?**: `number`

The timeout value in seconds.

• **limit?**: `number`

The maximum number of concurrent calls.

• **machineDetection?**: [`MachineDetection`](Vonage%20Voice.Enumeration.MachineDetection.md)

The behavior when voicemail is detected.

• **eventUrl?**: `string`

An array of event URLs.

• **eventMethod?**: `string`

The HTTP method used for event callbacks.

• **ringbackTone?**: `string`

The URL of the ringback tone audio file.

#### Returns

[`Connect`](Vonage%20Voice.Class.Connect.md)

#### Source

[voice/lib/classes/NCCO/Connect.ts:104](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L104)

## Properties

### action

> **action**: [`CONNECT`](Vonage%20Voice.Enumeration.NCCOActions.md#connect) = `NCCOActions.CONNECT`

The action type, which is always 'connect'.

#### Implementation of

`ConnectAction.action`

#### Source

[voice/lib/classes/NCCO/Connect.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L15)

***

### endpoint

> **endpoint**: [`CallEndpoint`](Vonage%20Voice.Type.CallEndpoint.md)[]

An array of CallEndpoint objects representing the endpoints to connect to in the call.

#### Param

An array of CallEndpoint objects
representing the endpoints to connect to in the call.

#### Implementation of

`ConnectAction.endpoint`

#### Source

[voice/lib/classes/NCCO/Connect.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L23)

***

### eventMethod?

> `optional` **eventMethod**: `string`

The HTTP method used to send event information to the event URL(s).

#### Param

The HTTP method used for event callbacks.

#### Implementation of

`ConnectAction.eventMethod`

#### Source

[voice/lib/classes/NCCO/Connect.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L80)

***

### eventType?

> `optional` **eventType**: [`SYNCHRONOUS`](Vonage%20Voice.Enumeration.ConnectEventType.md#synchronous)

The event type for call progress events sent to the specified event URL.

#### Param

The event type for call progress events.

#### Implementation of

`ConnectAction.eventType`

#### Source

[voice/lib/classes/NCCO/Connect.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L45)

***

### eventUrl?

> `optional` **eventUrl**: `string`[]

An array of event URLs where call progress events are sent to. Multiple URLs can be specified.

#### Param

An array of event URLs.

#### Implementation of

`ConnectAction.eventUrl`

#### Source

[voice/lib/classes/NCCO/Connect.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L73)

***

### from?

> `optional` **from**: `string`

The caller's phone number to display as the caller ID.

#### Param

The caller's phone number to display as the caller ID.

#### Implementation of

`ConnectAction.from`

#### Source

[voice/lib/classes/NCCO/Connect.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L30)

***

### limit?

> `optional` **limit**: `number`

The maximum number of concurrent calls that can be handled by your application.

#### Param

The maximum number of concurrent calls.

#### Implementation of

`ConnectAction.limit`

#### Source

[voice/lib/classes/NCCO/Connect.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L59)

***

### machineDetection?

> `optional` **machineDetection**: [`MachineDetection`](Vonage%20Voice.Enumeration.MachineDetection.md)

Configure the behavior when Vonage detects that the call is answered by voicemail.

#### Param

The behavior when voicemail is detected.

#### Implementation of

`ConnectAction.machineDetection`

#### Source

[voice/lib/classes/NCCO/Connect.ts:66](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L66)

***

### randomFromNumber?

> `optional` **randomFromNumber**: `boolean`

Set to true to use a random phone number as the caller ID from the list of
numbers assigned to the current application.

#### Param

Set to true to use a random phone number as the caller ID.

#### Implementation of

`ConnectAction.randomFromNumber`

#### Source

[voice/lib/classes/NCCO/Connect.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L38)

***

### ringbackTone?

> `optional` **ringbackTone**: `string`

The URL of a ringback tone to play to the caller while waiting for the call to be answered.

#### Param

The URL of the ringback tone audio file.

#### Implementation of

`ConnectAction.ringbackTone`

#### Source

[voice/lib/classes/NCCO/Connect.ts:87](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L87)

***

### timeout?

> `optional` **timeout**: `number`

The time in seconds that Vonage waits for the call to be answered before timing out.

#### Param

The timeout value in seconds.

#### Implementation of

`ConnectAction.timeout`

#### Source

[voice/lib/classes/NCCO/Connect.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L52)

## Methods

### serializeToNCCO()

> **serializeToNCCO**(): `ConnectAction`

Serialize the Connect action to a Nexmo Call Control Object (NCCO) format.

#### Returns

`ConnectAction`

- The serialized Connect action.

#### Implementation of

`Serializable.serializeToNCCO`

#### Source

[voice/lib/classes/NCCO/Connect.ts:152](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Connect.ts#L152)
