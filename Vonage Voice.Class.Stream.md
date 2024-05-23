[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / Stream

# Class: Stream

Represents a Stream action in a Nexmo Call Control Object (NCCO).

This action allows streaming audio into the call.

## Implements

- [`StreamAction`](Vonage%20Voice.Type.StreamAction.md)
- `Serializable`

## Constructors

### new Stream()

> **new Stream**(`streamUrl`, `level`?, `bargeIn`?, `loop`?): [`Stream`](Vonage%20Voice.Class.Stream.md)

Creates a new Stream action.

#### Parameters

• **streamUrl**: `string`

The URL of the audio stream.

• **level?**: `number`

The audio level at which to play the stream (optional).

• **bargeIn?**: `boolean`

Indicates whether the stream should allow barge-in (optional).

• **loop?**: `number`

The number of times to loop the audio (optional).

#### Returns

[`Stream`](Vonage%20Voice.Class.Stream.md)

#### Source

[voice/lib/classes/NCCO/Stream.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Stream.ts#L44)

## Properties

### action

> **action**: [`STREAM`](Vonage%20Voice.Enumeration.NCCOActions.md#stream) = `NCCOActions.STREAM`

The action type for this NCCO action.

#### Implementation of

`StreamAction.action`

#### Source

[voice/lib/classes/NCCO/Stream.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Stream.ts#L14)

***

### bargeIn?

> `optional` **bargeIn**: `boolean`

Indicates whether the stream should allow barge-in (optional).

#### Implementation of

`StreamAction.bargeIn`

#### Source

[voice/lib/classes/NCCO/Stream.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Stream.ts#L29)

***

### level?

> `optional` **level**: `number`

The audio level at which to play the stream (optional).

#### Implementation of

`StreamAction.level`

#### Source

[voice/lib/classes/NCCO/Stream.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Stream.ts#L24)

***

### loop?

> `optional` **loop**: `number`

The number of times to loop the audio (optional).

#### Implementation of

`StreamAction.loop`

#### Source

[voice/lib/classes/NCCO/Stream.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Stream.ts#L34)

***

### streamUrl

> **streamUrl**: `string`[]

An array of stream URLs to play audio from.

#### Implementation of

`StreamAction.streamUrl`

#### Source

[voice/lib/classes/NCCO/Stream.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Stream.ts#L19)

## Methods

### serializeToNCCO()

> **serializeToNCCO**(): `StreamAction`

Serializes the Stream action to a Nexmo Call Control Object (NCCO).

#### Returns

`StreamAction`

- The serialized Stream action.

#### Implementation of

`Serializable.serializeToNCCO`

#### Source

[voice/lib/classes/NCCO/Stream.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Stream.ts#L68)
