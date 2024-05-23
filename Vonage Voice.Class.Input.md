[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / Input

# Class: Input

Represents an Input action in the Nexmo Call Control Object (NCCO) for gathering user input.

## Implements

- `InputAction`
- `Serializable`

## Constructors

### new Input()

> **new Input**(`dtmf`?, `speech`?, `eventUrl`?, `eventMethod`?): [`Input`](Vonage%20Voice.Class.Input.md)

Create a new Input instance.

#### Parameters

• **dtmf?**: `DTMFSettings`

DTMF input settings.

• **speech?**: `SpeechSettings`

Speech input settings.

• **eventUrl?**: `string`

URL to send events to asynchronously.

• **eventMethod?**: `string`

The HTTP method used to send events.

#### Returns

[`Input`](Vonage%20Voice.Class.Input.md)

#### Source

[voice/lib/classes/NCCO/Input.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Input.ts#L49)

## Properties

### action

> **action**: [`INPUT`](Vonage%20Voice.Enumeration.NCCOActions.md#input) = `NCCOActions.INPUT`

The action type, which is always 'input'.

#### Implementation of

`InputAction.action`

#### Source

[voice/lib/classes/NCCO/Input.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Input.ts#L14)

***

### dtmf?

> `optional` **dtmf**: `DTMFSettings`

DTMF input settings.

#### Implementation of

`InputAction.dtmf`

#### Source

[voice/lib/classes/NCCO/Input.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Input.ts#L24)

***

### eventMethod?

> `optional` **eventMethod**: `string`

The HTTP method used to send events (e.g., 'POST' or 'GET').

#### Implementation of

`InputAction.eventMethod`

#### Source

[voice/lib/classes/NCCO/Input.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Input.ts#L39)

***

### eventUrl?

> `optional` **eventUrl**: `string`[] = `[]`

An array of URLs to send events to asynchronously.

#### Implementation of

`InputAction.eventUrl`

#### Source

[voice/lib/classes/NCCO/Input.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Input.ts#L34)

***

### speech?

> `optional` **speech**: `SpeechSettings`

Speech input settings.

#### Implementation of

`InputAction.speech`

#### Source

[voice/lib/classes/NCCO/Input.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Input.ts#L29)

***

### type

> **type**: `string`[] = `[]`

An array of input types ('dtmf' and/or 'speech').

#### Implementation of

`InputAction.type`

#### Source

[voice/lib/classes/NCCO/Input.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Input.ts#L19)

## Methods

### serializeToNCCO()

> **serializeToNCCO**(): `InputAction`

Serialize the Input action to a Nexmo Call Control Object (NCCO) format.

#### Returns

`InputAction`

- The serialized Input action.

#### Implementation of

`Serializable.serializeToNCCO`

#### Source

[voice/lib/classes/NCCO/Input.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Input.ts#L85)
