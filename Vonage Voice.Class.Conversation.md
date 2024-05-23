[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / Conversation

# Class: Conversation

Represents a Conversation action in the Nexmo Call Control Object (NCCO) for managing audio conferences.

## Implements

- [`ConversationAction`](Vonage%20Voice.Type.ConversationAction.md)
- `Serializable`

## Constructors

### new Conversation()

> **new Conversation**(`name`, `musicOnHoldUrl`?, `startOnEnter`?, `endOnExit`?, `record`?, `canSpeak`?, `canHear`?, `mute`?): [`Conversation`](Vonage%20Voice.Class.Conversation.md)

Create a new Conversation instance.

#### Parameters

• **name**: `string`

The name of the conversation.

• **musicOnHoldUrl?**: `string`

An array of music on hold URLs.

• **startOnEnter?**: `boolean`

Set to true to start the conversation on participant enter.

• **endOnExit?**: `boolean`

Set to true to end the conversation on last participant exit.

• **record?**: `boolean`

Set to true to record the conversation.

• **canSpeak?**: `string`[]

An array of participant IDs who can speak in the conversation.

• **canHear?**: `string`[]

An array of participant IDs who can hear in the conversation.

• **mute?**: `boolean`

Set to true to mute all participants in the conversation.

#### Returns

[`Conversation`](Vonage%20Voice.Class.Conversation.md)

#### Source

[voice/lib/classes/NCCO/Conversation.ts:82](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L82)

## Properties

### action

> **action**: [`CONVERSATION`](Vonage%20Voice.Enumeration.NCCOActions.md#conversation) = `NCCOActions.CONVERSATION`

The action type, which is always 'conversation'.

#### Implementation of

`ConversationAction.action`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L12)

***

### canHear?

> `optional` **canHear**: `string`[]

An array of participant IDs (e.g., phone numbers) who can hear in the conversation.

#### Param

An array of participant IDs who can hear in the conversation.

#### Implementation of

`ConversationAction.canHear`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L61)

***

### canSpeak?

> `optional` **canSpeak**: `string`[]

An array of participant IDs (e.g., phone numbers) who can speak in the conversation.

#### Param

An array of participant IDs who can speak in the conversation.

#### Implementation of

`ConversationAction.canSpeak`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L54)

***

### endOnExit?

> `optional` **endOnExit**: `boolean`

Set to true to end the conversation when the last participant exits.

#### Param

Set to true to end the conversation on last participant exit.

#### Implementation of

`ConversationAction.endOnExit`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L40)

***

### musicOnHoldUrl?

> `optional` **musicOnHoldUrl**: `string`[]

An array of URLs for music to be played while participants are on hold.

#### Param

An array of music on hold URLs.

#### Implementation of

`ConversationAction.musicOnHoldUrl`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L26)

***

### mute?

> `optional` **mute**: `boolean`

Set to true to mute all participants in the conversation.

#### Param

Set to true to mute all participants in the conversation.

#### Implementation of

`ConversationAction.mute`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L68)

***

### name

> **name**: `string`

The name of the conversation.

#### Param

The name of the conversation.

#### Implementation of

`ConversationAction.name`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L19)

***

### record?

> `optional` **record**: `boolean`

Set to true to record the conversation.

#### Param

Set to true to record the conversation.

#### Implementation of

`ConversationAction.record`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L47)

***

### startOnEnter?

> `optional` **startOnEnter**: `boolean`

Set to true to start the conversation when a participant enters.

#### Param

Set to true to start the conversation on participant enter.

#### Implementation of

`ConversationAction.startOnEnter`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L33)

## Methods

### serializeToNCCO()

> **serializeToNCCO**(): `ConversationAction`

Serialize the Conversation action to a Nexmo Call Control Object (NCCO) format.

#### Returns

`ConversationAction`

- The serialized Conversation action.

#### Implementation of

`Serializable.serializeToNCCO`

#### Source

[voice/lib/classes/NCCO/Conversation.ts:122](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/classes/NCCO/Conversation.ts#L122)
