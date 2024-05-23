[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / Record

# Class: Record

Represents a Record action in an NCCO.

## Implements

- `RecordAction`

## Constructors

### new Record()

> **new Record**(`format`?, `split`?, `channels`?, `endOnSilence`?, `endOnKey`?, `timeout`?, `beepStart`?, `eventUrl`?, `eventMethod`?): [`Record`](Vonage%20Voice.Class.Record.md)

Creates a new Record action.

#### Parameters

• **format?**: [`RecordingFormat`](Vonage%20Voice.Enumeration.RecordingFormat.md)

The recording format (e.g., "mp3", "wav").

• **split?**: `string`

The split type for recording (should be "conversation").

• **channels?**: `number`

The number of audio channels (1 to 32).

• **endOnSilence?**: `number`

The duration of silence (in seconds) to end the recording (3 to 10 seconds).

• **endOnKey?**: `string`

The DTMF key that ends the recording (e.g., "0", "*", "#").

• **timeout?**: `number`

The maximum recording duration in seconds (3 to 7200 seconds).

• **beepStart?**: `boolean`

Whether to play a beep before recording starts.

• **eventUrl?**: `string`

The URL where recording events will be sent.

• **eventMethod?**: `string`

The HTTP method for sending recording events (e.g., "POST").

#### Returns

[`Record`](Vonage%20Voice.Class.Record.md)

#### Source

[voice/lib/classes/NCCO/Record.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L72)

## Properties

### action

> **action**: [`RECORD`](Vonage%20Voice.Enumeration.NCCOActions.md#record) = `NCCOActions.RECORD`

The action type for the Record action.

#### Implementation of

`RecordAction.action`

#### Source

[voice/lib/classes/NCCO/Record.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L12)

***

### beepStart?

> `optional` **beepStart**: `boolean`

Whether to play a beep before recording starts.

#### Implementation of

`RecordAction.beepStart`

#### Source

[voice/lib/classes/NCCO/Record.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L47)

***

### eventMethod?

> `optional` **eventMethod**: `string`

The HTTP method for sending recording events (e.g., "POST").

#### Implementation of

`RecordAction.eventMethod`

#### Source

[voice/lib/classes/NCCO/Record.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L57)

***

### eventUrl?

> `optional` **eventUrl**: `string`[]

The URL where recording events will be sent.

#### Implementation of

`RecordAction.eventUrl`

#### Source

[voice/lib/classes/NCCO/Record.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L52)

***

### format?

> `optional` **format**: [`RecordingFormat`](Vonage%20Voice.Enumeration.RecordingFormat.md)

The recording format (e.g., "mp3", "wav").

#### Implementation of

`RecordAction.format`

#### Source

[voice/lib/classes/NCCO/Record.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L17)

***

### wrappedChannels?

> `protected` `optional` **wrappedChannels**: `number`

The number of audio channels (1 to 32).

#### Source

[voice/lib/classes/NCCO/Record.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L27)

***

### wrappedEndOnKey?

> `protected` `optional` **wrappedEndOnKey**: `string`

The DTMF key that ends the recording (e.g., "0", "*", "#").

#### Source

[voice/lib/classes/NCCO/Record.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L37)

***

### wrappedEndOnSilence?

> `protected` `optional` **wrappedEndOnSilence**: `number`

The duration of silence (in seconds) to end the recording (3 to 10 seconds).

#### Source

[voice/lib/classes/NCCO/Record.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L32)

***

### wrappedSplit?

> `protected` `optional` **wrappedSplit**: `string`

The split type for recording (always "conversation").

#### Source

[voice/lib/classes/NCCO/Record.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L22)

***

### wrappedTimeOut?

> `protected` `optional` **wrappedTimeOut**: `number`

The maximum recording duration in seconds (3 to 7200 seconds).

#### Source

[voice/lib/classes/NCCO/Record.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L42)

## Accessors

### channels

> `get` **channels**(): `undefined` \| `number`

Getter for the number of audio channels.

> `set` **channels**(`channels`): `void`

Setter for the number of audio channels.

#### Throws

- If the channel value is invalid or split is not set to "conversation."

#### Parameters

• **channels**: `number`

The number of audio channels (1 to 32).

#### Returns

`undefined` \| `number`

- The current number of audio channels.

#### Source

[voice/lib/classes/NCCO/Record.ts:117](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L117)

***

### endOnKey

> `get` **endOnKey**(): `undefined` \| `string`

Getter for the character that signals the end of recording.

> `set` **endOnKey**(`character`): `void`

Setter for the DTMF key that ends the recording.

#### Throws

- If the character is not a valid DTMF key.

#### Parameters

• **character**: `string`

The DTMF key that ends the recording (e.g., "0", "*", "#").

#### Returns

`undefined` \| `string`

- The character that signals the end of recording.

#### Source

[voice/lib/classes/NCCO/Record.ts:146](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L146)

***

### endOnSilence

> `get` **endOnSilence**(): `undefined` \| `number`

Getter for the duration of silence (in seconds) that signals the end of recording.

> `set` **endOnSilence**(`numSeconds`): `void`

Setter for the duration of silence to end the recording.

#### Throws

- If the duration value is out of the valid range.

#### Parameters

• **numSeconds**: `number`

The duration of silence in seconds (3 to 10 seconds).

#### Returns

`undefined` \| `number`

- The duration of silence (in seconds) that signals the end of recording.

#### Source

[voice/lib/classes/NCCO/Record.ts:170](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L170)

***

### split

> `get` **split**(): `"conversation"`

Getter for the recording split type.

> `set` **split**(`splitType`): `void`

Setter for the recording split type.

#### Throws

- Throws an error if the splitType is not 'conversation'.

#### Parameters

• **splitType**: `string`

The recording split type. Must be set to 'conversation'.

#### Returns

`"conversation"`

- The recording split type, which is always 'conversation'.

#### Source

[voice/lib/classes/NCCO/Record.ts:195](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L195)

***

### timeout

> `get` **timeout**(): `undefined` \| `number`

Getter for the recording timeout duration in seconds.

> `set` **timeout**(`seconds`): `void`

Setter for the recording timeout.

#### Throws

- If the timeout value is out of the valid range.

#### Parameters

• **seconds**: `number`

The maximum recording duration in seconds (3 to 7200 seconds).

#### Returns

`undefined` \| `number`

- The recording timeout duration in seconds.

#### Source

[voice/lib/classes/NCCO/Record.ts:218](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L218)

## Methods

### serializeToNCCO()

> **serializeToNCCO**(): `RecordAction`

Serializes the Record action to NCCO format.

#### Returns

`RecordAction`

- The serialized Record action.

#### Source

[voice/lib/classes/NCCO/Record.ts:243](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Record.ts#L243)
