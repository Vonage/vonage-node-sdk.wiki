[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / Talk

# Class: Talk

Represents a Talk action in a Nexmo Call Control Object (NCCO).

This action allows the text-to-speech (TTS) synthesis of spoken words in the call.

## Implements

- `TalkAction`
- `Serializable`

## Constructors

### new Talk()

> **new Talk**(`text`, `bargeIn`?, `loop`?, `level`?, `language`?, `style`?, `premium`?): [`Talk`](Vonage%20Voice.Class.Talk.md)

Creates a new Talk action.

#### Parameters

• **text**: `string`

The text to be spoken during the call.

• **bargeIn?**: `boolean`

Indicates whether the talk action allows barge-in (optional).

• **loop?**: `number`

The number of times to loop the speech (optional).

• **level?**: `string`

The audio level at which to play the speech (optional).

• **language?**: `string`

The language for the text-to-speech synthesis (optional).

• **style?**: `string`

The speech style (optional).

• **premium?**: `boolean`

Indicates whether to use premium text-to-speech (optional).

#### Returns

[`Talk`](Vonage%20Voice.Class.Talk.md)

#### Source

[voice/lib/classes/NCCO/Talk.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L62)

## Properties

### action

> **action**: [`TALK`](Vonage%20Voice.Enumeration.NCCOActions.md#talk) = `NCCOActions.TALK`

The action type for this NCCO action.

#### Implementation of

`TalkAction.action`

#### Source

[voice/lib/classes/NCCO/Talk.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L14)

***

### bargeIn?

> `optional` **bargeIn**: `boolean`

Indicates whether the talk action allows barge-in (optional).

#### Implementation of

`TalkAction.bargeIn`

#### Source

[voice/lib/classes/NCCO/Talk.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L24)

***

### language?

> `optional` **language**: `string`

The language for the text-to-speech synthesis (optional).

#### Implementation of

`TalkAction.language`

#### Source

[voice/lib/classes/NCCO/Talk.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L39)

***

### level?

> `optional` **level**: `string`

The audio level at which to play the speech (optional).

#### Implementation of

`TalkAction.level`

#### Source

[voice/lib/classes/NCCO/Talk.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L34)

***

### loop?

> `optional` **loop**: `number`

The number of times to loop the speech (optional).

#### Implementation of

`TalkAction.loop`

#### Source

[voice/lib/classes/NCCO/Talk.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L29)

***

### premium?

> `optional` **premium**: `boolean`

Indicates whether to use premium text-to-speech (optional).

#### Implementation of

`TalkAction.premium`

#### Source

[voice/lib/classes/NCCO/Talk.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L49)

***

### style?

> `optional` **style**: `string`

The speech style (optional).

#### Implementation of

`TalkAction.style`

#### Source

[voice/lib/classes/NCCO/Talk.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L44)

***

### text

> **text**: `string`

The text to be spoken during the call.

#### Implementation of

`TalkAction.text`

#### Source

[voice/lib/classes/NCCO/Talk.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L19)

## Methods

### serializeToNCCO()

> **serializeToNCCO**(): `TalkAction`

Serializes the Talk action to a Nexmo Call Control Object (NCCO).

#### Returns

`TalkAction`

- The serialized Talk action.

#### Implementation of

`Serializable.serializeToNCCO`

#### Source

[voice/lib/classes/NCCO/Talk.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Talk.ts#L98)
