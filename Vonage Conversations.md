**Vonage Conversations** • **Docs**

***

[Documentation](../README.md) / Vonage Conversations

# Vonage Conversations SDK for Node.js

![GitHub Workflow Status (branch)](https://img.shields.io/github/actions/workflow/status/Vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/github/v/release/vonage/vonage-node-sdk?logo=npm&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/server-sdk?label=License&style=flat-square)](../../LICENSE.TXT)

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Conversations SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free][signup] at vonage.com.

For full API documentation refer to the [Vonage Conversations API specs](https://developer.vonage.com/en/api/conversation?source=conversation).

If you are updating from V2 to V3, please check the migration guide found [here](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/conversations/v2_TO_v3_MIGRATION_GUIDE.md)

* [Installation](#installation)
* [Usage](#usage)
* [Promises](#promises)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Conversations API.

### With NPM

```bash
npm install @vonage/conversations
```

### With Yarn

```bash
yarn add @vonage/conversations
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `conversations` property off of the client that you instantiate.

```js
const { Vonage } = require('@vonage/server-sdk');
const { Auth } = require('@vonage/auth');

const vonage = new Vonage(new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET,
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
}), options);

vonage.conversations.getConversation(CONVERSATION_ID)
```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk)
if you only need to use the Conversations API. All you need to do
is `require('@vonage/conversations')`, and use the returned object to create your own
client.

```js
const { Auth } = require('@vonage/auth');
const { Conversations } = require('@vonage/conversations');

const conversationsClient = new Conversations(new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET,
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
}), options);

conversationsClient.getConversation(CONVERSATION_ID)
```

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to
wait for a response.

```js
const resp = await conversationsClient.getConversation(CONVERSATION_ID)

conversationsClient.getConversation(CONVERSATION_ID)
  .then(resp => console.log(resp))
  .catch(err => console.error(err));
```

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk

[license]: ../../LICENSE.txt

## Enumerations

### ChannelType

Enum representing the type of communication channel.

#### Enumeration Members

##### APP

> **APP**: `"app"`

Represents an app channel.

###### Source

[conversations/lib/enums/channelType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/channelType.ts#L18)

##### PHONE

> **PHONE**: `"phone"`

Represents a phone channel.

###### Source

[conversations/lib/enums/channelType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/channelType.ts#L8)

##### SIP

> **SIP**: `"sip"`

Represents a SIP channel.

###### Source

[conversations/lib/enums/channelType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/channelType.ts#L13)

##### VBC

> **VBC**: `"vbc"`

Represents a VBC (Voice Business Cloud) channel.

###### Source

[conversations/lib/enums/channelType.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/channelType.ts#L28)

##### WEBSOCKET

> **WEBSOCKET**: `"websocket"`

Represents a WebSocket channel.

###### Source

[conversations/lib/enums/channelType.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/channelType.ts#L23)

***

### ConversationState

Conversation state

#### Enumeration Members

##### ACTIVE

> **ACTIVE**: `"ACTIVE"`

Conversation is still active

###### Source

[conversations/lib/enums/conversationState.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/conversationState.ts#L8)

##### DELETED

> **DELETED**: `"DELETED"`

Conversation is deleted

###### Source

[conversations/lib/enums/conversationState.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/conversationState.ts#L18)

##### INACTIVE

> **INACTIVE**: `"INACTIVE"`

Conversation is inactive

###### Source

[conversations/lib/enums/conversationState.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/conversationState.ts#L13)

***

### EventMessageType

#### Enumeration Members

##### AUDIO

> **AUDIO**: `"audio"`

###### Source

[conversations/lib/enums/eventMessageType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L4)

##### CUSTOM

> **CUSTOM**: `"custom"`

###### Source

[conversations/lib/enums/eventMessageType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L8)

##### FILE

> **FILE**: `"file"`

###### Source

[conversations/lib/enums/eventMessageType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L6)

##### IMAGE

> **IMAGE**: `"image"`

###### Source

[conversations/lib/enums/eventMessageType.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L3)

##### LOCATION

> **LOCATION**: `"location"`

###### Source

[conversations/lib/enums/eventMessageType.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L10)

##### RANDOM

> **RANDOM**: `"random"`

###### Source

[conversations/lib/enums/eventMessageType.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L11)

##### TEMPLATE

> **TEMPLATE**: `"template"`

###### Source

[conversations/lib/enums/eventMessageType.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L7)

##### TEXT

> **TEXT**: `"text"`

###### Source

[conversations/lib/enums/eventMessageType.ts:2](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L2)

##### VCARD

> **VCARD**: `"vcard"`

###### Source

[conversations/lib/enums/eventMessageType.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L9)

##### VIDEO

> **VIDEO**: `"video"`

###### Source

[conversations/lib/enums/eventMessageType.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventMessageType.ts#L5)

***

### EventType

Enum representing various types of events and their descriptions.

#### Enumeration Members

##### AUDIO\_DTMF

> **AUDIO\_DTMF**: `"audio:dtmf"`

Audio: Play DTMF audio

###### Source

[conversations/lib/enums/eventsTypes.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L28)

##### AUDIO\_EAR\_MUFF\_OFF

> **AUDIO\_EAR\_MUFF\_OFF**: `"audio:earmuff:off"`

Audio: Earmuff audio

###### Source

[conversations/lib/enums/eventsTypes.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L58)

##### AUDIO\_EAR\_MUFF\_ON

> **AUDIO\_EAR\_MUFF\_ON**: `"audio:earmuff:on"`

Audio: Earmuff audio

###### Source

[conversations/lib/enums/eventsTypes.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L53)

##### AUDIO\_MUTE\_OFF

> **AUDIO\_MUTE\_OFF**: `"audio:mute:off"`

Audio: Unmute audio

###### Source

[conversations/lib/enums/eventsTypes.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L48)

##### AUDIO\_MUTE\_ON

> **AUDIO\_MUTE\_ON**: `"audio:mute:on"`

Audio: Mute audio

###### Source

[conversations/lib/enums/eventsTypes.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L43)

##### AUDIO\_PLAY

> **AUDIO\_PLAY**: `"audio:play"`

Audio: Play audio

###### Source

[conversations/lib/enums/eventsTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L8)

##### AUDIO\_PLAY\_STOP

> **AUDIO\_PLAY\_STOP**: `"audio:play:stop"`

Audio: Stop currently playing audio

###### Source

[conversations/lib/enums/eventsTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L13)

##### AUDIO\_RECORD

> **AUDIO\_RECORD**: `"audio:record"`

Audio: Record the audio in the conversation

###### Source

[conversations/lib/enums/eventsTypes.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L33)

##### AUDIO\_RECORD\_STOP

> **AUDIO\_RECORD\_STOP**: `"audio:record:stop"`

Audio: Stop current recording of audio

###### Source

[conversations/lib/enums/eventsTypes.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L38)

##### AUDIO\_SAY

> **AUDIO\_SAY**: `"audio:say"`

Audio: Use TTS to speak the given text

###### Source

[conversations/lib/enums/eventsTypes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L18)

##### AUDIO\_SAY\_STOP

> **AUDIO\_SAY\_STOP**: `"audio:say:stop"`

Audio: Stop currently playing TTS

###### Source

[conversations/lib/enums/eventsTypes.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L23)

##### AUDIO\_SPEAKING\_OFF

> **AUDIO\_SPEAKING\_OFF**: `"audio:speaking:off"`

Audio: Speaking on

###### Source

[conversations/lib/enums/eventsTypes.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L68)

##### AUDIO\_SPEAKING\_ON

> **AUDIO\_SPEAKING\_ON**: `"audio:speaking:on"`

Audio: Speaking on

###### Source

[conversations/lib/enums/eventsTypes.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L63)

##### CUSTOM

> **CUSTOM**: `"custom"`

Custom: Custom event

###### Source

[conversations/lib/enums/eventsTypes.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L73)

##### EPHEMERAL

> **EPHEMERAL**: `"ephemeral"`

Ephemeral: Ephemeral

###### Source

[conversations/lib/enums/eventsTypes.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L78)

##### MESSAGE

> **MESSAGE**: `"message"`

Message: Message (Text, Image, Audio, Video, File, Template, Custom, VCard, Location, Random)

###### Source

[conversations/lib/enums/eventsTypes.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L83)

##### MESSAGE\_DELIVERED

> **MESSAGE\_DELIVERED**: `"message:delivered"`

Message: Message delivered

###### Source

[conversations/lib/enums/eventsTypes.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L108)

##### MESSAGE\_REJECTED

> **MESSAGE\_REJECTED**: `"message:rejected"`

Message: Message rejected

###### Source

[conversations/lib/enums/eventsTypes.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L93)

##### MESSAGE\_SEEN

> **MESSAGE\_SEEN**: `"message:seen"`

Message: Message seen

###### Source

[conversations/lib/enums/eventsTypes.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L103)

##### MESSAGE\_SUBMITTED

> **MESSAGE\_SUBMITTED**: `"message:submitted"`

Message: Message submitted

###### Source

[conversations/lib/enums/eventsTypes.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L88)

##### MESSAGE\_UNDELIVERABLE

> **MESSAGE\_UNDELIVERABLE**: `"message:undeliverable"`

Message: Message undeliverable

###### Source

[conversations/lib/enums/eventsTypes.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/eventsTypes.ts#L98)

***

### LegStatus

The status of a leg

#### Enumeration Members

##### ANSWERED

> **ANSWERED**: `"answered"`

The leg is answered

###### Source

[conversations/lib/enums/legStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/legStatus.ts#L18)

##### RINGING

> **RINGING**: `"ringing"`

The leg is ringing

###### Source

[conversations/lib/enums/legStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/legStatus.ts#L13)

##### STARTED

> **STARTED**: `"started"`

The leg is started

###### Source

[conversations/lib/enums/legStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/legStatus.ts#L8)

***

### MemberState

Enum representing the state of a member.

#### Enumeration Members

##### INVITED

> **INVITED**: `"INVITED"`

The member has been invited to join the conversation.

###### Source

[conversations/lib/enums/memberState.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/memberState.ts#L8)

##### JOINED

> **JOINED**: `"JOINED"`

The member has joined the conversation.

###### Source

[conversations/lib/enums/memberState.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/memberState.ts#L13)

##### LEFT

> **LEFT**: `"LEFT"`

The member has left the conversation.

###### Source

[conversations/lib/enums/memberState.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/memberState.ts#L18)

##### UNKNOWN

> **UNKNOWN**: `"UNKNOWN"`

The state of the member is unknown or undefined.

###### Source

[conversations/lib/enums/memberState.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/memberState.ts#L23)

***

### ReasonCode

Enum representing various reasons

#### Enumeration Members

##### ADDRESS\_INCOMPLETE

> **ADDRESS\_INCOMPLETE**: `"address_incomplete"`

Address incomplete.

###### Source

[conversations/lib/enums/reasonMessages.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L83)

##### BAD\_EXTENSION

> **BAD\_EXTENSION**: `"bad_extension"`

Bad extension.

###### Source

[conversations/lib/enums/reasonMessages.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L48)

##### BAD\_GATEWAY

> **BAD\_GATEWAY**: `"bad_gateway"`

Bad gateway.

###### Source

[conversations/lib/enums/reasonMessages.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L78)

##### BANNED\_CALL\_ENDED

> **BANNED\_CALL\_ENDED**: `"banned_call_ended"`

Call ended due to being banned.

###### Source

[conversations/lib/enums/reasonMessages.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L118)

##### BUSY

> **BUSY**: `"busy"`

The recipient is currently busy.

###### Source

[conversations/lib/enums/reasonMessages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L13)

##### BUSY\_HERE

> **BUSY\_HERE**: `"busy_here"`

Recipient is busy here.

###### Source

[conversations/lib/enums/reasonMessages.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L53)

##### CANCELLED

> **CANCELLED**: `"cancelled"`

The request was cancelled.

###### Source

[conversations/lib/enums/reasonMessages.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L23)

##### FAILED

> **FAILED**: `"failed"`

General failure.

###### Source

[conversations/lib/enums/reasonMessages.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L8)

##### FLOW\_FAILED

> **FLOW\_FAILED**: `"flow_failed"`

Flow execution failed.

###### Source

[conversations/lib/enums/reasonMessages.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L123)

##### FORBIDDEN

> **FORBIDDEN**: `"forbidden"`

Forbidden access.

###### Source

[conversations/lib/enums/reasonMessages.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L68)

##### GONE

> **GONE**: `"gone"`

Resource has gone away.

###### Source

[conversations/lib/enums/reasonMessages.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L73)

##### NOT\_FOUND

> **NOT\_FOUND**: `"not_found"`

Resource not found.

###### Source

[conversations/lib/enums/reasonMessages.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L38)

##### NOT\_IMPLEMENTED

> **NOT\_IMPLEMENTED**: `"not_implemented"`

Not implemented.

###### Source

[conversations/lib/enums/reasonMessages.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L93)

##### OK

> **OK**: `"ok"`

Operation was successful.

###### Source

[conversations/lib/enums/reasonMessages.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L33)

##### PAYMENT\_REQUIRED

> **PAYMENT\_REQUIRED**: `"payment_required"`

Payment is required.

###### Source

[conversations/lib/enums/reasonMessages.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L113)

##### REJECTED

> **REJECTED**: `"rejected"`

The request was rejected.

###### Source

[conversations/lib/enums/reasonMessages.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L28)

##### REQUEST\_TERMINATED

> **REQUEST\_TERMINATED**: `"request_terminated"`

Request terminated.

###### Source

[conversations/lib/enums/reasonMessages.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L43)

##### REQUEST\_TIMEOUT

> **REQUEST\_TIMEOUT**: `"request_timeout"`

Request timeout.

###### Source

[conversations/lib/enums/reasonMessages.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L58)

##### SERVER\_INTERNAL\_ERROR

> **SERVER\_INTERNAL\_ERROR**: `"server_internal_error"`

Internal server error.

###### Source

[conversations/lib/enums/reasonMessages.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L88)

##### SERVER\_TIMEOUT

> **SERVER\_TIMEOUT**: `"server_timeout"`

Server timeout.

###### Source

[conversations/lib/enums/reasonMessages.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L98)

##### SERVICE\_UNAVAILABLE

> **SERVICE\_UNAVAILABLE**: `"service_unavailable"`

Service is unavailable.

###### Source

[conversations/lib/enums/reasonMessages.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L108)

##### TEMPORARILY\_UNAVAILABLE

> **TEMPORARILY\_UNAVAILABLE**: `"temporarily_unavailable"`

Temporarily unavailable.

###### Source

[conversations/lib/enums/reasonMessages.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L63)

##### TIMEOUT

> **TIMEOUT**: `"timeout"`

Operation timed out.

###### Source

[conversations/lib/enums/reasonMessages.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L18)

##### VERSION\_NOT\_SUPPORTED

> **VERSION\_NOT\_SUPPORTED**: `"version_not_supported"`

Version not supported.

###### Source

[conversations/lib/enums/reasonMessages.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/enums/reasonMessages.ts#L103)

## Classes

### Conversations

A client for talking to the Vonage Conversation API.

#### Examples

Create a standalone Conversation client

```ts
import { Conversations } from '@vonage/conversation';

const conversationClient = new Conversations({
  applicationId: VONAGE_APPLICATION_ID,
  privateKey: VONAGE_APPLICATION_PRIVATE_KEY_PATH,
});
```

Create an Conversation client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  applicationId: VONAGE_APPLICATION_ID,
  privateKey: VONAGE_APPLICATION_PRIVATE_KEY_PATH,
});

const conversationClient = vonage.conversations
```

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Conversations()

> **new Conversations**(`credentials`, `options`?): [`Conversations`](README.md#conversations)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Conversations`](README.md#conversations)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`constructor`](../Vonage%20Server%20Client/README.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Properties

##### auth

> `protected` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`auth`](../Vonage%20Server%20Client/README.md#auth)

###### Source

server-client/dist/client.d.ts:19

##### authType

> **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[conversations/lib/conversations.ts:171](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L171)

##### config

> `protected` **config**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`config`](../Vonage%20Server%20Client/README.md#config)

###### Source

server-client/dist/client.d.ts:23

##### transformers

> `static` **transformers**: `__module`

Static property containing utility transformers.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`transformers`](../Vonage%20Server%20Client/README.md#transformers)

###### Source

server-client/dist/client.d.ts:11

#### Methods

##### addAuthenticationToRequest()

> **addAuthenticationToRequest**(`request`): `Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client/README.md#addauthenticationtorequest)

###### Source

server-client/dist/client.d.ts:37

##### createConversation()

> **createConversation**(`conversation`): `Promise`\<[`Conversation`](README.md#conversation)\>

Creates a new conversation with the provided details.

###### Parameters

• **conversation**: [`Conversation`](README.md#conversation)

The conversation details to be created.

###### Returns

`Promise`\<[`Conversation`](README.md#conversation)\>

- A promise resolving to the created conversation.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#createConversation](https://developer.vonage.com/en/api/conversation#createConversation)

###### Example

Create a new conversation

```ts
const conversation = await conversationClient.createConversation({
  name: 'My Conversation',
});

console.log(conversation.id);
```

###### Source

[conversations/lib/conversations.ts:270](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L270)

##### createEvent()

> **createEvent**(`conversationId`, `event`): `Promise`\<[`Event`](README.md#event)\>

Creates a new event with the provided details.

###### Parameters

• **conversationId**: `string`

The conversation id to create the event in.

• **event**: [`Event`](README.md#event)

The event details to be created.

###### Returns

`Promise`\<[`Event`](README.md#event)\>

- A promise resolving to the created event.

###### See

API Specification [https://developer.vonage.com/en/api/event#createEvent](https://developer.vonage.com/en/api/event#createEvent)

###### Example

Create a new event

```ts
const event = await eventClient.createEvent({
  name: 'My Event',
});

console.log(event.id);
```

###### Source

[conversations/lib/conversations.ts:803](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L803)

##### createMember()

> **createMember**(`conversationId`, `member`): `Promise`\<[`Member`](README.md#member)\>

Creates a new member with the provided details.

###### Parameters

• **conversationId**: `string`

The conversation id to create the member in.

• **member**: [`Member`](README.md#member)

The member details to be created.

###### Returns

`Promise`\<[`Member`](README.md#member)\>

- A promise resolving to the created member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#createMember](https://developer.vonage.com/en/api/conversation#createMember)

###### Example

Create a new member

```ts
const member = await memberClient.createMember(
  CONVERSATION_ID,
  {
    name: 'My Member',
  },
);

console.log(member.id);
```

###### Source

[conversations/lib/conversations.ts:574](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L574)

##### deleteConversation()

> **deleteConversation**(`conversationId`): `Promise`\<`void`\>

Deletes an conversation by its unique identifier.

###### Parameters

• **conversationId**: `string`

The unique identifier of the conversation to delete.

###### Returns

`Promise`\<`void`\>

- A promise indicating the successful deletion of the conversation.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#deleteConversation](https://developer.vonage.com/en/api/conversation#deleteConversation)

###### Example

Delete an conversation

```ts
await conversationClient.deleteConversation(conversation_ID);
```

###### Source

[conversations/lib/conversations.ts:351](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L351)

##### deleteEvent()

> **deleteEvent**(`conversationId`, `eventId`): `Promise`\<`void`\>

Deletes an event by its unique identifier.

###### Parameters

• **conversationId**: `string`

The conversation id to delete the event from.

• **eventId**: `string`

The unique identifier of the conversation to delete.

###### Returns

`Promise`\<`void`\>

- A promise indicating the successful deletion of the event.

###### See

API Specification [https://developer.vonage.com/en/api/event#deleteEvent](https://developer.vonage.com/en/api/event#deleteEvent)

###### Example

Delete an event

```ts
await eventClient.deleteEvent(conversation_ID);
```

###### Source

[conversations/lib/conversations.ts:836](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L836)

##### getConversation()

> **getConversation**(`conversationId`): `Promise`\<[`Conversation`](README.md#conversation)\>

Retrieves an conversation by its unique identifier.

###### Parameters

• **conversationId**: `string`

The unique identifier of the conversation to retrieve.

###### Returns

`Promise`\<[`Conversation`](README.md#conversation)\>

- A promise resolving to the retrieved conversation.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getConversation](https://developer.vonage.com/en/api/conversation#getConversation)

###### Example

Retrieve an conversation

```ts
const conversation = await conversationClient.getConversation(conversation_ID);
console.log(conversation.name);
```

###### Source

[conversations/lib/conversations.ts:297](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L297)

##### getConversationPage()

> **getConversationPage**(`filter`): `Promise`\<[`ConversationPage`](README.md#conversationpage)\>

Retrieves a page of conversations based on filter parameters.

###### Parameters

• **filter**: [`ListConversationsParameters`](README.md#listconversationsparameters)

The filter parameters for pagination.

###### Returns

`Promise`\<[`ConversationPage`](README.md#conversationpage)\>

- A promise resolving to a page of conversations.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#listConversation](https://developer.vonage.com/en/api/conversation#listConversation)

###### Example

Get a single page of conversations

```ts
const conversations = await conversationClient.getConversationPage({
  page: 1,
  size: 10
});

conversations.conversations.forEach(conversation => {
  console.log(conversation.name);
});
```

###### Source

[conversations/lib/conversations.ts:227](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L227)

##### getEvent()

> **getEvent**(`conversationId`, `eventId`): `Promise`\<[`Event`](README.md#event)\>

Retrieves an event by its unique identifier.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve the event from.

• **eventId**: `string`

The unique identifier of the event to retrieve.

###### Returns

`Promise`\<[`Event`](README.md#event)\>

- A promise resolving to the retrieved event.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getEvent](https://developer.vonage.com/en/api/conversation#getEvent)

###### Example

Retrieve an event

```ts
const event = await eventClient.getEvent(CONVERSATION_ID, event_ID);
console.log(event.name);
```

###### Source

[conversations/lib/conversations.ts:772](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L772)

##### getEventPage()

> **getEventPage**(`conversationId`, `filter`): `Promise`\<[`EventPage`](README.md#eventpage)\>

Retrieves a page of events based on filter parameters.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve events from.

• **filter**: [`ListEventParameters`](README.md#listeventparameters)

The filter parameters for pagination.

###### Returns

`Promise`\<[`EventPage`](README.md#eventpage)\>

- A promise resolving to a page of events.

###### See

API Specification [https://developer.vonage.com/en/api/event#listEvent](https://developer.vonage.com/en/api/event#listEvent)

###### Example

Get a single page of events

```ts
const events = await eventClient.getEventPage({
  page: 1,
  size: 10
});

events.events.forEach(event => {
  console.log(event.name);
});
```

###### Source

[conversations/lib/conversations.ts:734](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L734)

##### getMe()

> **getMe**(`conversationId`): `Promise`\<[`Member`](README.md#member)\>

This retrieves the member associated with the sub claim on the JWT

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve the member from.

###### Returns

`Promise`\<[`Member`](README.md#member)\>

- A promise resolving to the retrieved member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getMe](https://developer.vonage.com/en/api/conversation#getMe)

###### Example

Retrieve an member

```ts
const member = await memberClient.getMe(CONVERSATION_ID);
console.log(member.name);
```

###### Source

[conversations/lib/conversations.ts:630](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L630)

##### getMember()

> **getMember**(`conversationId`, `memberId`): `Promise`\<[`Member`](README.md#member)\>

Retrieves an member by its unique identifier.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve the member from.

• **memberId**: `string`

The unique identifier of the member to retrieve.

###### Returns

`Promise`\<[`Member`](README.md#member)\>

- A promise resolving to the retrieved member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getMember](https://developer.vonage.com/en/api/conversation#getMember)

###### Example

Retrieve an member

```ts
const member = await memberClient.getMember(CONVERSATION_ID, MEMBER_ID);
console.log(member.name);
```

###### Source

[conversations/lib/conversations.ts:603](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L603)

##### getMemberPage()

> **getMemberPage**(`conversationId`, `filter`): `Promise`\<[`MemberPage`](README.md#memberpage)\>

Retrieves a page of members in a conversation based on filter parameters.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve members from.

• **filter**: [`ListMemberParameters`](README.md#listmemberparameters)= `{}`

The filter parameters for pagination.

###### Returns

`Promise`\<[`MemberPage`](README.md#memberpage)\>

- A promise resolving to a page of members.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#listMember](https://developer.vonage.com/en/api/conversation#listMember)

###### Example

Get a single page of members

```ts
const members = await memberClient.getMemberPage(
  CONVERSATION_ID,
  {
    page: 1,
    size: 10
  }
);

members.members.forEach(member => {
  console.log(member.name);
});
```

###### Source

[conversations/lib/conversations.ts:533](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L533)

##### getUserSessionsPage()

> **getUserSessionsPage**(`userId`, `filter`): `Promise`\<[`SessionPage`](README.md#sessionpage)\>

Retrieves a page of sessions based on filter parameters.

###### Parameters

• **userId**: `string`

The user id to retrieve sessions from.

• **filter**: [`ListSessionParameters`](README.md#listsessionparameters)

The filter parameters for pagination.

###### Returns

`Promise`\<[`SessionPage`](README.md#sessionpage)\>

- A promise resolving to a page of sessions.

###### See

API Specification [https://developer.vonage.com/en/api/session#listSession](https://developer.vonage.com/en/api/session#listSession)

###### Example

Get a single page of sessions

```ts
const sessions = await conversationClient.getUserSessionPage(
  USER_ID,
  {
    page: 1,
    size: 10
  }
);

sessions.sessions.forEach(session => {
  console.log(session.id);
});
```

###### Source

[conversations/lib/conversations.ts:454](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L454)

##### listAllConversations()

> **listAllConversations**(`params`?): `AsyncGenerator`\<[`Conversation`](README.md#conversation), `void` & [`Conversation`](README.md#conversation), `undefined`\>

Retrieves all conversations, iterating over paginated results.

###### Parameters

• **params?**: [`ListConversationsParameters`](README.md#listconversationsparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Conversation`](README.md#conversation), `void` & [`Conversation`](README.md#conversation), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields conversation items.

###### Example

List conversations with pagination using an iterator

```ts
for await (const conversation of conversationClient.listAllConversations()) {
  console.log(conversation.name);
}
```

###### Source

[conversations/lib/conversations.ts:189](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L189)

##### listAllEvents()

> **listAllEvents**(`conversationId`, `params`?): `AsyncGenerator`\<[`Event`](README.md#event), `void` & [`Event`](README.md#event), `undefined`\>

Retrieves all events, iterating over paginated results.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve events from.

• **params?**: [`ListEventParameters`](README.md#listeventparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Event`](README.md#event), `void` & [`Event`](README.md#event), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields event items.

###### Example

List events with pagination using an iterator

```ts
for await (const event of eventClient.listAllEvents()) {
  console.log(event.name);
}
```

###### Source

[conversations/lib/conversations.ts:694](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L694)

##### listAllMembers()

> **listAllMembers**(`conversationId`, `params`?): `AsyncGenerator`\<[`Member`](README.md#member), `void` & [`Member`](README.md#member), `undefined`\>

Retrieves all members, iterating over paginated results.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve members from.

• **params?**: [`ListMemberParameters`](README.md#listmemberparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Member`](README.md#member), `void` & [`Member`](README.md#member), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields member items.

###### Example

List members with pagination using an iterator

```ts
for await (const member of memberClient.listAllMembers(CONVERSATION_ID)) {
  console.log(member.name);
}
```

###### Source

[conversations/lib/conversations.ts:490](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L490)

##### listAllUserConversations()

> **listAllUserConversations**(`userId`, `params`?): `AsyncGenerator`\<[`Conversation`](README.md#conversation), `void` & [`Conversation`](README.md#conversation), `undefined`\>

Retrieves all conversations, for a user

###### Parameters

• **userId**: `string`

The user id to retrieve conversations from.

• **params?**: [`ListConversationsParameters`](README.md#listconversationsparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Conversation`](README.md#conversation), `void` & [`Conversation`](README.md#conversation), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields conversation items.

###### Example

List conversations with pagination using an iterator

```ts
for await (const conversation of conversationClient.listAllUserConversations(USER_ID)) {
  console.log(conversation.name);
}
```

###### Source

[conversations/lib/conversations.ts:374](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L374)

##### listAllUserSessions()

> **listAllUserSessions**(`userId`, `params`?): `AsyncGenerator`\<[`Session`](README.md#session), `void` & [`Session`](README.md#session), `undefined`\>

Retrieves all session, for a user

###### Parameters

• **userId**: `string`

The user id to retrieve sessions from.

• **params?**: [`ListSessionParameters`](README.md#listsessionparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Session`](README.md#session), `void` & [`Session`](README.md#session), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields session items.

###### Example

List sessions with pagination using an iterator

```ts
for await (const session of conversationClient.listAllUserSessions(USER_ID)) {
  console.log(session.id);
}
```

###### Source

[conversations/lib/conversations.ts:411](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L411)

##### parseResponse()

> `protected` **parseResponse**\<`T`\>(`request`, `response`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Parses the response based on its content type.

###### Type parameters

• **T**

The expected type of the parsed response data.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options.

• **response**: `Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`parseResponse`](../Vonage%20Server%20Client/README.md#parseresponse)

###### Source

server-client/dist/client.d.ts:134

##### prepareBody()

> `protected` **prepareBody**(`request`): `undefined` \| `string`

Prepares the body for the request based on the content type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`prepareBody`](../Vonage%20Server%20Client/README.md#preparebody)

###### Source

server-client/dist/client.d.ts:124

##### prepareRequest()

> `protected` **prepareRequest**(`request`): `Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`prepareRequest`](../Vonage%20Server%20Client/README.md#preparerequest)

###### Source

server-client/dist/client.d.ts:117

##### sendDeleteRequest()

> **sendDeleteRequest**\<`T`\>(`url`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a DELETE request to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client/README.md#senddeleterequest)

###### Source

server-client/dist/client.d.ts:44

##### sendFormSubmitRequest()

> **sendFormSubmitRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a POST request with form data to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client/README.md#sendformsubmitrequest)

###### Source

server-client/dist/client.d.ts:52

##### sendGetRequest()

> **sendGetRequest**\<`T`\>(`url`, `queryParams`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a GET request to the specified URL with optional query parameters.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendGetRequest`](../Vonage%20Server%20Client/README.md#sendgetrequest)

###### Source

server-client/dist/client.d.ts:60

##### sendPatchRequest()

> **sendPatchRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a PATCH request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client/README.md#sendpatchrequest)

###### Source

server-client/dist/client.d.ts:70

##### sendPostRequest()

> **sendPostRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a POST request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendPostRequest`](../Vonage%20Server%20Client/README.md#sendpostrequest)

###### Source

server-client/dist/client.d.ts:80

##### sendPutRequest()

> **sendPutRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a PUT request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendPutRequest`](../Vonage%20Server%20Client/README.md#sendputrequest)

###### Source

server-client/dist/client.d.ts:90

##### sendRequest()

> **sendRequest**\<`T`\>(`request`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendRequest`](../Vonage%20Server%20Client/README.md#sendrequest)

###### Source

server-client/dist/client.d.ts:110

##### sendRequestWithData()

> **sendRequestWithData**\<`T`\>(`method`, `url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type parameters

• **T**

###### Parameters

• **method**: [`POST`](../Vonage%20Vetch/README.md#post) \| [`PUT`](../Vonage%20Vetch/README.md#put) \| [`PATCH`](../Vonage%20Vetch/README.md#patch)

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client/README.md#sendrequestwithdata)

###### Source

server-client/dist/client.d.ts:101

##### updateConversation()

> **updateConversation**(`conversation`): `Promise`\<[`Conversation`](README.md#conversation)\>

Updates an existing conversation with the provided details.

###### Parameters

• **conversation**: [`Conversation`](README.md#conversation)

The conversation details to be updated.

###### Returns

`Promise`\<[`Conversation`](README.md#conversation)\>

- A promise resolving to the updated conversation.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#updateConversation](https://developer.vonage.com/en/api/conversation#updateConversation)

###### Example

Update an conversation

```ts
const conversation = await conversationClient.updateConversation({
  id: conversation_ID,
  name: 'My Conversation',
});
console.log(conversation.name);
```

###### Source

[conversations/lib/conversations.ts:326](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L326)

##### updateMember()

> **updateMember**(`conversationId`, `memberId`, `params`): `Promise`\<[`Member`](README.md#member)\>

Updates an existing member with the provided details.

Setting the state to left will result in the member leaving the conversation.

###### Parameters

• **conversationId**: `string`

The conversation id to update the member in.

• **memberId**: `string`

The member details to be updated.

• **params**: [`UpdateMemberParameters`](README.md#updatememberparameters)

The update parameters.

###### Returns

`Promise`\<[`Member`](README.md#member)\>

- A promise resolving to the updated member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#updateMember](https://developer.vonage.com/en/api/conversation#updateMember)

###### Example

```ts
import { MemberState } from '@vonage/conversation';

const member = await memberClient.updateMember(
  CONVERSATION_ID,
  MEMBER_ID,
  {
    state: MemberState.LEFT,
    from: USER_ID,
  },
);

console.log(member.name);
```

###### Source

[conversations/lib/conversations.ts:664](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/conversations.ts#L664)

## Type Aliases

### ASRResult

> **ASRResult**: `object`

#### Type declaration

##### confidence

> **confidence**: `number`

Confidence of the word

##### word

> **word**: `string`

Word recognized

#### Source

[conversations/lib/types/messageASRBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageASRBody.ts#L3)

***

### AnyChannel

> **AnyChannel**: [`PhoneNumberChannel`](README.md#phonenumberchannel) \| [`SipChannel`](README.md#sipchannel) \| [`AppChannel`](README.md#appchannel) \| [`WebSocketChannel`](README.md#websocketchannel) \| [`VbcChannel`](README.md#vbcchannel)

#### Source

[conversations/lib/types/anyChannel.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/anyChannel.ts#L7)

***

### AnyMessageBody

> **AnyMessageBody**: [`MessageASRBody`](README.md#messageasrbody) \| [`MessageChannelBody`](README.md#messagechannelbody) \| [`MessageConversationBody`](README.md#messageconversationbody) \| [`MessageCustomBody`](README.md#messagecustombody) \| [`MessageEventBody`](README.md#messageeventbody) \| [`MessageFileBody`](README.md#messagefilebody) \| [`MessageImageBody`](README.md#messageimagebody) \| [`MessageLegBody`](README.md#messagelegbody) \| [`MessageLocationBody`](README.md#messagelocationbody) \| [`MessageMemberBody`](README.md#messagememberbody) \| [`MessageRTCAnswerBody`](README.md#messagertcanswerbody) \| [`MessageRTCIdBody`](README.md#messagertcidbody) \| [`MessageRecordBody`](README.md#messagerecordbody) \| [`MessageRecordIdBody`](README.md#messagerecordidbody) \| [`MessageSIPDirectionBody`](README.md#messagesipdirectionbody) \| [`MessageSIPHangupBody`](README.md#messagesiphangupbody) \| [`MessageSIPMachineBody`](README.md#messagesipmachinebody) \| [`MessageSIPStatusBody`](README.md#messagesipstatusbody) \| [`MessageSayBody`](README.md#messagesaybody) \| [`MessageSayIdBody`](README.md#messagesayidbody) \| [`MessageStatusBody`](README.md#messagestatusbody) \| [`MessageTemplateBody`](README.md#messagetemplatebody) \| [`MessageTextBody`](README.md#messagetextbody) \| [`MessageVCardBody`](README.md#messagevcardbody) \| [`MessageVideoBody`](README.md#messagevideobody) \| [`MessageAudioBody`](README.md#messageaudiobody)

#### Source

[conversations/lib/types/anyMessageBody.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/anyMessageBody.ts#L29)

***

### AnyMessageBodyResponse

> **AnyMessageBodyResponse**: `{ [P in keyof AnyMessageBody as SnakeToCamelCase<P>]: AnyMessageBody[P] }`

#### Source

[conversations/lib/types/responses/eventResponse.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/eventResponse.ts#L14)

***

### AppChannel

> **AppChannel**: `object`

Type representing an app channel.

#### Type declaration

##### type

> **type**: [`APP`](README.md#app)

The type of channel (app).

##### user

> **user**: `string`

The app user.

#### Source

[conversations/lib/types/appChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/appChannel.ts#L6)

***

### AudioSettings

> **AudioSettings**: `object`

Type representing audio settings.

#### Type declaration

##### earmuffed

> **earmuffed**: `boolean`

Indicates whether audio is earmuffed.

##### enabled

> **enabled**: `boolean`

Indicates whether audio is enabled.

##### muted

> **muted**: `boolean`

Indicates whether audio is muted.

#### Source

[conversations/lib/types/audioSettings.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/audioSettings.ts#L4)

***

### AudioSettingsRequest

> **AudioSettingsRequest**: `object`

#### Type declaration

##### audio

> **audio**: `boolean`

Indicates whether audio is active.

##### earmuffed

> **earmuffed**: `boolean`

Indicates whether audio is earmuffed.

##### enabled

> **enabled**: `boolean`

Indicates whether audio is enabled.

##### muted

> **muted**: `boolean`

Indicates whether audio is muted.

#### Source

[conversations/lib/types/requests/createMemberRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/requests/createMemberRequest.ts#L4)

***

### AudioSettingsResponse

> **AudioSettingsResponse**: `object`

#### Type declaration

##### audio

> **audio**: `boolean`

Indicates whether audio is active.

##### earmuffed

> **earmuffed**: `boolean`

Indicates whether audio is earmuffed.

##### enabled

> **enabled**: `boolean`

Indicates whether audio is enabled.

##### muted

> **muted**: `boolean`

Indicates whether audio is muted.

#### Source

[conversations/lib/types/responses/memberResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/memberResponse.ts#L6)

***

### Conversation

> **Conversation**: `object`

Represents a conversation

#### Type declaration

##### callback?

> `optional` **callback**: [`ConversationCallback`](README.md#conversationcallback)

Callback information (optional).

###### Remarks

This is not set when fetching a converstion from the API.

##### displayName?

> `optional` **displayName**: `string`

The public-facing name of the conversation.

##### id?

> `optional` `readonly` **id**: `string`

The unique identifier for this conversation.

##### imageUrl?

> `optional` **imageUrl**: `string`

An image URL associated with the conversation.

##### name?

> `optional` **name**: `string`

Your internal conversation name. Must be unique.

##### numbers?

> `optional` **numbers**: [`AnyChannel`](README.md#anychannel)[]

Communication channels (optional).

###### Remarks

This is not set when fetching a converstion from the API.

##### properties?

> `optional` **properties**: `object`

The conversation's properties

##### properties.customData

> **customData**: `Record`\<`string`, `unknown`\>

Custom key-value pairs to be included with the conversation.

##### properties.customSortKey

> **customSortKey**: `string`

The conversation's custom sort key.

##### properties.ttl?

> `optional` **ttl**: `number`

The conversation's time to leave.

After how many seconds the conversation is deleted.

##### properties.type

> **type**: `string`

The conversation's type.

##### sequenceNumber?

> `optional` `readonly` **sequenceNumber**: `number`

The last Event ID in this conversation.

This ID can be used to retrieve a specific event.

##### state?

> `optional` **state**: [`ConversationState`](README.md#conversationstate)

The conversation's state.

##### status?

> `optional` `readonly` **status**: [`ConversationState`](README.md#conversationstate)

The conversation's status.

##### timestamp?

> `optional` `readonly` **timestamp**: `object`

Timestamps for when the conversation was created, updated, and destroyed.

##### timestamp.created?

> `optional` `readonly` **created**: `string`

The time the conversation was created.

##### timestamp.destroyed?

> `optional` `readonly` **destroyed**: `string`

The time the conversation was destroyed (if applicable).

##### timestamp.updated?

> `optional` `readonly` **updated**: `string`

The time the conversation was last updated.

#### Source

[conversations/lib/types/conversation.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/conversation.ts#L8)

***

### ConversationCallback

> **ConversationCallback**: `object`

Type representing a callback object in a conversation request.

#### Type declaration

##### eventMask?

> `optional` **eventMask**: `string`

The event mask for the callback.

##### method?

> `optional` **method**: `"POST"` \| `"GET"`

The callback method.

##### params?

> `optional` **params**: `object`

Callback parameters.

##### params.applicationId?

> `optional` **applicationId**: `string`

The application ID for the callback.

##### params.nccoUrl?

> `optional` **nccoUrl**: `string`

The NCCO URL for the callback.

##### url?

> `optional` **url**: `string`

The callback URL.

#### Source

[conversations/lib/types/conversationCallback.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/conversationCallback.ts#L5)

***

### ConversationCallbackRequest

> **ConversationCallbackRequest**: `object`

Type representing a callback object in a conversation request.

#### Type declaration

##### event\_mask?

> `optional` **event\_mask**: `string`

The event mask for the callback.

##### method

> **method**: `"POST"` \| `"GET"`

The callback method.

##### params?

> `optional` **params**: `object`

Callback parameters.

##### params.application\_id

> **application\_id**: `string`

The application ID for the callback.

##### params.ncco\_url

> **ncco\_url**: `string`

The NCCO URL for the callback.

##### url?

> `optional` **url**: `string`

The callback URL.

#### Source

[conversations/lib/types/requests/conversationCallbackRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/requests/conversationCallbackRequest.ts#L4)

***

### ConversationPage

> **ConversationPage**: `object`

A page of conversations.

#### Type declaration

##### conversations

> **conversations**: [`Conversation`](README.md#conversation)[]

Conversations for the page.

##### links?

> `optional` **links**: `Record`\<`string`, [`APILink`](../Vonage%20Server%20Client/README.md#apilink)\>

HAL links for the page.

##### pageSize

> **pageSize**: `number`

How many items are in the page.

#### Source

[conversations/lib/types/conversationPage.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/conversationPage.ts#L7)

***

### ConversationPageResponse

> **ConversationPageResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents the response for listing conversations retrieved from the API.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

Embedded data containing a list of conversations.

##### \_embedded.conversations

> **conversations**: [`ConversationResponse`](README.md#conversationresponse)[]

##### page\_size

> **page\_size**: `number`

The number of records returned in this response.

#### Source

[conversations/lib/types/responses/conversationPageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/conversationPageResponse.ts#L7)

***

### ConversationResponse

> **ConversationResponse**: `object` & `Omit`\<[`Conversation`](README.md#conversation), `"sequenceNumber"` \| `"displayName"` \| `"imageUrl"` \| `"properties"`\> & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents a conversation as it is returned from the API.

#### Type declaration

##### display\_name?

> `optional` **display\_name**: `string`

The public-facing name of the conversation.

##### image\_url?

> `optional` **image\_url**: `string`

An image URL associated with the conversation.

##### properties?

> `optional` **properties**: `object`

The conversation's properties

##### properties.custom\_data

> **custom\_data**: `Record`\<`string`, `unknown`\>

Custom key-value pairs to be included with the conversation.

##### properties.custom\_sort\_key

> **custom\_sort\_key**: `string`

The conversation's custom sort key.

##### properties.ttl?

> `optional` **ttl**: `number`

The conversation's time to leave.

After how many seconds the conversation is deleted.

##### properties.type

> **type**: `string`

The conversation's type.

##### sequence\_number

> **sequence\_number**: `number`

The last Event ID in this conversation. This ID can be used to retrieve a specific event.

#### Source

[conversations/lib/types/responses/conversationResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/conversationResponse.ts#L7)

***

### CreateConversationRequest

> **CreateConversationRequest**: `object`

Type representing a request to create a conversation.

#### Type declaration

##### callback?

> `optional` **callback**: [`ConversationCallbackRequest`](README.md#conversationcallbackrequest)

Callback information (optional).

##### display\_name

> **display\_name**: `string`

The public-facing name of the conversation.

##### image\_url

> **image\_url**: `string`

An image URL associated with the conversation.

##### name

> **name**: `string`

Your internal conversation name.

##### numbers?

> `optional` **numbers**: ([`PhoneNumberChannel`](README.md#phonenumberchannel) \| [`SipChannel`](README.md#sipchannel) \| [`AppChannel`](README.md#appchannel) \| [`WebSocketChannel`](README.md#websocketchannel) \| [`VbcChannel`](README.md#vbcchannel))[]

Communication channels (optional).

##### properties?

> `optional` **properties**: `object`

Conversation properties (optional).

##### properties.custom\_data?

> `optional` **custom\_data**: `Record`\<`string`, `unknown`\>

Custom data as key-value pairs (optional).

##### properties.custom\_sort\_key?

> `optional` **custom\_sort\_key**: `string`

Custom sort key (optional).

##### properties.ttl?

> `optional` **ttl**: `number`

Time to leave in seconds for an empty conversation (optional).

##### properties.type?

> `optional` **type**: `string`

Custom conversation type (optional).

#### Source

[conversations/lib/types/requests/createConversationRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/requests/createConversationRequest.ts#L11)

***

### CreateEventRequest

> **CreateEventRequest**: `object` & `Pick`\<[`Event`](README.md#event), `"type"` \| `"from"`\>

#### Type declaration

##### body

> **body**: [`AnyMessageBodyResponse`](README.md#anymessagebodyresponse)

#### Source

[conversations/lib/types/requests/createEventRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/requests/createEventRequest.ts#L4)

***

### CreateMemberRequest

> **CreateMemberRequest**: `object`

A Member as its sent to the API

#### Type declaration

##### channel

> **channel**: [`AnyChannel`](README.md#anychannel)

The channel associated with the member.

##### from

> **from**: `string`

The user who invited the member.

##### knocking\_id

> **knocking\_id**: `string`

The knocking ID for the member.

##### media

> **media**: `object`

Media-related information for the member.

##### media.audio

> **audio**: `boolean`

Indicates whether the member has audio.

##### media.audio\_settings

> **audio\_settings**: [`AudioSettingsRequest`](README.md#audiosettingsrequest)

Audio settings for the member.

##### member\_id\_inviting

> **member\_id\_inviting**: `string`

The member who invited the member.

##### state

> **state**: [`MemberState`](README.md#memberstate)

The member's state

##### user

> **user**: `object`

The matching user for this member.

##### user.id

> **id**: `string`

The user's ID.

##### user.name

> **name**: `string`

The user's name.

#### Source

[conversations/lib/types/requests/createMemberRequest.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/requests/createMemberRequest.ts#L29)

***

### Event

> **Event**: `object`

#### Type declaration

##### body

> **body**: [`AnyMessageBody`](README.md#anymessagebody)

Data of the event.

##### from

> **from**: `string`

Member ID of the event.

##### fromMember?

> `optional` **fromMember**: `object`

Sender Memeber

##### fromMember.id

> **id**: `string`

Member ID

##### fromUser?

> `optional` **fromUser**: [`EventUser`](README.md#eventuser)

Sender User

##### id

> **id**: `number`

The ID of the message.

##### timestamp?

> `optional` **timestamp**: `string`

Timestamp of the event.

##### type

> **type**: [`EventType`](README.md#eventtype)

Message type

#### Source

[conversations/lib/types/event.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/event.ts#L5)

***

### EventPage

> **EventPage**: `object`

#### Type declaration

##### events

> **events**: [`Event`](README.md#event)[]

Embedded events.

##### links?

> `optional` **links**: `Record`\<`string`, [`APILink`](../Vonage%20Server%20Client/README.md#apilink)\>

Links to other resources.

##### pageSize

> **pageSize**: `number`

The number of items returned on this page.

#### Source

[conversations/lib/types/eventPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/eventPage.ts#L4)

***

### EventPageResponse

> **EventPageResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

#### Type declaration

##### \_embedded

> **\_embedded**: [`EventResponse`](README.md#eventresponse)[]

Embedded events.

##### page\_size

> **page\_size**: `number`

The number of items returned on this page.

#### Source

[conversations/lib/types/responses/eventPageResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/eventPageResponse.ts#L4)

***

### EventResponse

> **EventResponse**: `object` & `Omit`\<[`Event`](README.md#event), `"fromUser"` \| `"body"` \| `"fromMember"`\> & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

##### \_embedded.from\_member

> **from\_member**: `object`

##### \_embedded.from\_member.id

> **id**: `string`

##### \_embedded.from\_user

> **from\_user**: [`EventUserResponse`](README.md#eventuserresponse)

##### body

> **body**: [`AnyMessageBodyResponse`](README.md#anymessagebodyresponse)

#### Source

[conversations/lib/types/responses/eventResponse.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/eventResponse.ts#L18)

***

### EventUser

> **EventUser**: `object`

#### Type declaration

##### customData?

> `optional` **customData**: `Record`\<`string`, `unknown`\>

The user's custom data.

##### displayName

> **displayName**: `string`

The user's display name.

##### id

> **id**: `string`

The user's ID.

##### imageUrl?

> `optional` **imageUrl**: `string`

The user's avatar URL.

##### name

> **name**: `string`

The user's name.

#### Source

[conversations/lib/types/eventUser.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/eventUser.ts#L1)

***

### EventUserResponse

> **EventUserResponse**: `object` & `Omit`\<[`EventUser`](README.md#eventuser), `"displayName"`\>

#### Type declaration

##### display\_name

> **display\_name**: `string`

#### Source

[conversations/lib/types/responses/eventResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/eventResponse.ts#L10)

***

### InitiatorInvited

> **InitiatorInvited**: `object`

#### Type declaration

##### invited

> **invited**: `object`

Details about the initiator when the member invited.

##### invited.isSystem

> **isSystem**: `boolean`

true if the user was invited by an admin JWT

#### Source

[conversations/lib/types/member.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/member.ts#L31)

***

### InitiatorInvitedResponse

> **InitiatorInvitedResponse**: `object`

Type representing the invited initiator as its returned from the API.

#### Type declaration

##### invited

> **invited**: `object`

Details about the initiator when the member invited.

##### invited.is\_system

> **is\_system**: `boolean`

true if the user was invited by an admin JWT

#### Source

[conversations/lib/types/responses/memberResponse.ts:56](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/memberResponse.ts#L56)

***

### InitiatorJoined

> **InitiatorJoined**: `object`

Type representing the joined initiator.

#### Type declaration

##### joined

> **joined**: `object`

Details about the initiator when the member joined.

##### joined.isSystem

> **isSystem**: `boolean`

true if the user was invited by an admin JWT

##### joined.memberId

> **memberId**: `string`

The member ID of the initiator.

##### joined.userId

> **userId**: `string`

The user ID of the initiator.

#### Source

[conversations/lib/types/member.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/member.ts#L9)

***

### InitiatorJoinedResponse

> **InitiatorJoinedResponse**: `object`

Type representing the joined initiator as its returned from the API.

#### Type declaration

##### joined

> **joined**: `object`

Details about the initiator when the member joined.

##### joined.is\_system

> **is\_system**: `boolean`

true if the user was invited by an admin JWT

##### joined.member\_id

> **member\_id**: `string`

The member ID of the initiator.

##### joined.user\_id

> **user\_id**: `string`

The user ID of the initiator.

#### Source

[conversations/lib/types/responses/memberResponse.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/memberResponse.ts#L31)

***

### LegState

> **LegState**: `object`

#### Type declaration

##### reason?

> `optional` **reason**: [`ReasonCode`](README.md#reasoncode)

Reason code of the message leg

##### status

> **status**: [`LegStatus`](README.md#legstatus)

Status of the message leg

##### succssful?

> `optional` **succssful**: `boolean`

If the leg is successful

#### Source

[conversations/lib/types/messageLegBody.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageLegBody.ts#L5)

***

### ListConversationsParameters

> **ListConversationsParameters**: `object`

Represents the query parameters for listing conversations.

#### Type declaration

##### byUser?

> `optional` **byUser**: `string`

Return the records that were created by this user.

##### cursor?

> `optional` **cursor**: `string`

The cursor to start returning results from.
You are not expected to provide this manually but to follow the URL
provided in _links.next.href or _links.prev.href in the response which contains a cursor value.

###### Remarks

When using the generator from the client, this is handled for you.

##### dateEnd?

> `optional` **dateEnd**: `string`

Return the records that occurred before this point in time.

##### dateStart?

> `optional` **dateStart**: `string`

Return the records that occurred after this point in time.

##### includeCustomData?

> `optional` **includeCustomData**: `boolean`

Include custom data for the conversation

##### order?

> `optional` **order**: `"asc"` \| `"desc"`

Return the records in ascending or descending order.
Must be one of: 'asc', 'desc'.

##### pageSize?

> `optional` **pageSize**: `number`

Return this amount of records in the response.

#### Source

[conversations/lib/types/parameters/listConversationsParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/parameters/listConversationsParameters.ts#L4)

***

### ListEventParameters

> **ListEventParameters**: `object`

List Event Parameters

#### Type declaration

##### cursor?

> `optional` **cursor**: `string`

The cursor to start returning results from.
You are not expected to provide this manually, but to follow the URL provided
in _links.next.href or _links.prev.href in the response which contains a cursor value.

##### endId?

> `optional` **endId**: `string`

The ID to end returning events at.

##### eventType?

> `optional` **eventType**: `string`

The type of event to search for. Does not currently support custom events.

##### excludeDeletedEvents?

> `optional` **excludeDeletedEvents**: `boolean`

Exclude deleted events.

##### order?

> `optional` **order**: `"asc"` \| `"desc"`

Return the records in ascending or descending order.
Must be one of: 'asc', 'desc'.

##### pageSize?

> `optional` **pageSize**: `number`

Return this amount of records in the response.

##### startId?

> `optional` **startId**: `string`

The ID to start returning events at.

#### Source

[conversations/lib/types/parameters/listEventParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/parameters/listEventParameters.ts#L4)

***

### ListMemberParameters

> **ListMemberParameters**: `object`

#### Type declaration

##### cursor?

> `optional` **cursor**: `string`

Return the records starting from this cursor

You are not expected to provide this manually, but to follow the url
provided in _links.next.href or _links.prev.href in the response which
contains a cursor value.

##### order?

> `optional` **order**: `"asc"` \| `"desc"`

Return the records in ascending or descending order

##### pageSize?

> `optional` **pageSize**: `number`

Return this number of members

#### Source

[conversations/lib/types/parameters/listMemberParameters.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/parameters/listMemberParameters.ts#L1)

***

### ListMemberResponse

> **ListMemberResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

A Mmbmer as its returned from the API in the listMembers

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

##### \_embedded.user

> **user**: [`MemberUserResponse`](README.md#memberuserresponse)

The matching user for this member.

##### id

> **id**: `string`

The member's id

##### state

> **state**: [`MemberState`](README.md#memberstate)

The member's state

#### Source

[conversations/lib/types/responses/listMemberResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/listMemberResponse.ts#L9)

***

### ListSessionParameters

> **ListSessionParameters**: `object`

#### Type declaration

##### cursor?

> `optional` **cursor**: `string`

The cursor to start returning results from.

You are not expected to provide this manually but to follow the URL
provided in _links.next.href or _links.prev.href in the response which contains a cursor value.

###### Remarks

When using the generator from the client, this is handled for you.

##### order?

> `optional` **order**: `"asc"` \| `"desc"`

Return the records in ascending or descending order.

##### pageSize?

> `optional` **pageSize**: `number`

Return the records per page

#### Source

[conversations/lib/types/parameters/listSessionParameters.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/parameters/listSessionParameters.ts#L1)

***

### Member

> **Member**: `object`

Type representing a member in a conversation.

#### Type declaration

##### channel?

> `optional` **channel**: [`AnyChannel`](README.md#anychannel)

The channel associated with the member.

##### conversationId?

> `optional` **conversationId**: `string`

##### id?

> `optional` **id**: `string`

The unique ID of the member.

##### initiator?

> `optional` **initiator**: [`InitiatorJoined`](README.md#initiatorjoined) \| [`InitiatorInvited`](README.md#initiatorinvited)

The initiator of the member's joining.

##### invitedBy

> **invitedBy**: `string`

The user who invited the member.

##### knockingId

> **knockingId**: `string`

The knocking ID for the member.

##### media?

> `optional` **media**: `object`

Media-related information for the member.

##### media.audio

> **audio**: `boolean`

Indicates whether audio is active.

##### media.audioSettings

> **audioSettings**: [`AudioSettings`](README.md#audiosettings)

Audio settings for the member.

##### state?

> `optional` **state**: [`MemberState`](README.md#memberstate)

The state of the member (INVITED, JOINED, LEFT, UNKNOWN).

##### timestamp?

> `optional` **timestamp**: `object`

Timestamps for various states of the member.

##### timestamp.invited

> **invited**: `string`

Timestamp when the member was invited.

##### timestamp.joined

> **joined**: `string`

Timestamp when the member joined.

##### timestamp.left

> **left**: `string`

Timestamp when the member left.

##### user

> **user**: [`UserType`](../Vonage%20Users/README.md#usertype)

The user associated with the member.

###### Remarks

Either the user id or name is required.

#### Source

[conversations/lib/types/member.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/member.ts#L46)

***

### MemberPage

> **MemberPage**: `object`

#### Type declaration

##### links?

> `optional` **links**: `Record`\<`string`, [`APILink`](../Vonage%20Server%20Client/README.md#apilink)\>

HAL links for the page.

##### members

> **members**: [`Member`](README.md#member)[]

The list of members.

##### pageSize

> **pageSize**: `number`

The list of members.

#### Source

[conversations/lib/types/memberPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/memberPage.ts#L4)

***

### MemberPageResponse

> **MemberPageResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

HAL Page response

##### \_embedded.members

> **members**: [`ListMemberResponse`](README.md#listmemberresponse)[]

The members in the page.

##### page\_size

> **page\_size**: `number`

Number of members in the page.

#### Source

[conversations/lib/types/responses/memberPageResponse.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/memberPageResponse.ts#L5)

***

### MemberResponse

> **MemberResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

A Mmbmer as its returned from the API

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

##### \_embedded.user

> **user**: [`MemberUserResponse`](README.md#memberuserresponse)

The matching user for this member.

##### channel

> **channel**: [`AnyChannel`](README.md#anychannel)

The channel associated with the member.

##### id

> **id**: `string`

The member's id

##### initiator

> **initiator**: [`InitiatorJoinedResponse`](README.md#initiatorjoinedresponse) \| [`InitiatorInvitedResponse`](README.md#initiatorinvitedresponse)

The initiator of the member's joining.

##### invited\_by

> **invited\_by**: `string`

The user who invited the member.

##### knocking\_id

> **knocking\_id**: `string`

The knocking ID for the member.

##### media

> **media**: `object`

Media-related information for the member.

##### media.audio

> **audio**: `boolean`

Indicates whether audio is active.

##### media.audio\_settings

> **audio\_settings**: [`AudioSettingsResponse`](README.md#audiosettingsresponse)

Audio settings for the member.

##### state

> **state**: [`MemberState`](README.md#memberstate)

The member's state

##### timestamp

> **timestamp**: `object`

Timestamps for various states of the member.

##### timestamp.invited

> **invited**: `string`

Timestamp when the member was invited.

##### timestamp.joined

> **joined**: `string`

Timestamp when the member joined.

##### timestamp.left

> **left**: `string`

Timestamp when the member left.

#### Source

[conversations/lib/types/responses/memberResponse.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/memberResponse.ts#L71)

***

### MemberUserResponse

> **MemberUserResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

The user as its returned from the API

#### Type declaration

##### display\_name

> **display\_name**: `string`

A string to be displayed for the user. This does not have to be unique.

##### id

> **id**: `string`

The user's id

##### name

> **name**: `string`

The Unique name for the user

#### Source

[conversations/lib/types/responses/memberUserResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/memberUserResponse.ts#L6)

***

### MessageASRBody

> **MessageASRBody**: `object`

#### Type declaration

##### asr

> **asr**: `object`

ASR Result

##### asr.asrId

> **asrId**: `string`

ASR Id

##### asr.callId

> **callId**: `string`

ASR Call Id

##### asr.endTime?

> `optional` **endTime**: `string`

ASR End Time

###### Remarks

Present only when recording is done

##### asr.error

> **error**: `string`

ASR Error

##### asr.format?

> `optional` **format**: `string`

ASR Audio Format

###### Remarks

Present only when recording is done

##### asr.mediaServiceUUID?

> `optional` **mediaServiceUUID**: `string`

ASR Media Service UUID

###### Remarks

Present only when recording is done

##### asr.result?

> `optional` **result**: [`ASRResult`](README.md#asrresult)[]

ASR Results

###### Remarks

Present only when recording is happening

##### asr.size?

> `optional` **size**: `number`

ASR File size

###### Remarks

Present only when recording is done

##### asr.startTime?

> `optional` **startTime**: `string`

ASR Start Time

###### Remarks

Present only when recording is done

##### asr.timeoutReason?

> `optional` **timeoutReason**: `string`

ASR Timeout Reason

###### Remarks

Present only when recording is happening

##### channel

> **channel**: [`MessageChannelBody`](README.md#messagechannelbody)

Channel Information

#### Source

[conversations/lib/types/messageASRBody.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageASRBody.ts#L15)

***

### MessageAudioBody

> **MessageAudioBody**: `object`

#### Type declaration

##### audio

> **audio**: `object`

Message audio

##### audio.url

> **url**: `string`

Audio URL

##### messageType

> **messageType**: [`AUDIO`](README.md#audio)

Message type

#### Source

[conversations/lib/types/messageAudioBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageAudioBody.ts#L3)

***

### MessageChannelBody

> **MessageChannelBody**: `object`

#### Type declaration

##### channel

> **channel**: `object`

Channel Details

##### channel.from

> **from**: [`AnyChannel`](README.md#anychannel)

Channel is coming from user/type

##### channel.to

> **to**: [`AnyChannel`](README.md#anychannel)

Channel is going to user/type

##### headers

> **headers**: `Record`\<`string`, `string`\>

Message headers

##### id

> **id**: `string`

Message ID

##### type

> **type**: [`ChannelType`](README.md#channeltype)

Message Type

#### Source

[conversations/lib/types/messageChannelBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageChannelBody.ts#L4)

***

### MessageConversationBody

> **MessageConversationBody**: `object`

#### Type declaration

##### displayName?

> `optional` **displayName**: `string`

The conversation display name.

##### id

> **id**: `string`

The conversation id.

##### imageUrl?

> `optional` **imageUrl**: `string`

The image for the conversation.

##### name

> **name**: `string`

The conversation name.

##### state

> **state**: [`ConversationState`](README.md#conversationstate)

The conversation state.

##### timestamp?

> `optional` `readonly` **timestamp**: `object`

Timestamps for when the conversation was created, updated, and destroyed.

##### timestamp.created?

> `optional` `readonly` **created**: `string`

The time the conversation was created.

##### timestamp.destroyed?

> `optional` `readonly` **destroyed**: `string`

The time the conversation was destroyed (if applicable).

##### timestamp.updated?

> `optional` `readonly` **updated**: `string`

The time the conversation was last updated.

#### Source

[conversations/lib/types/messageConversationBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageConversationBody.ts#L3)

***

### MessageCustomBody

> **MessageCustomBody**: `object`

#### Type declaration

##### custom

> **custom**: `Record`\<`string`, `number` \| `string` \| `boolean`\>

Custom data for message

##### messageType

> **messageType**: [`CUSTOM`](README.md#custom)

Message type

#### Source

[conversations/lib/types/messageCustomBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageCustomBody.ts#L4)

***

### MessageEventBody

> **MessageEventBody**: `object`

#### Type declaration

##### eventId

> **eventId**: `string`

The event id.

#### Source

[conversations/lib/types/messageEventBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageEventBody.ts#L1)

***

### MessageFileBody

> **MessageFileBody**: `object`

#### Type declaration

##### file

> **file**: `object`

##### file.url

> **url**: `string`

File URL

##### messageType

> **messageType**: [`FILE`](README.md#file)

Message type

#### Source

[conversations/lib/types/messageFileBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageFileBody.ts#L3)

***

### MessageImageBody

> **MessageImageBody**: `object`

#### Type declaration

##### image

> **image**: `object`

Message image

##### image.url

> **url**: `string`

Image URL

##### messageType

> **messageType**: [`IMAGE`](README.md#image)

Message type

#### Source

[conversations/lib/types/messageImageBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageImageBody.ts#L3)

***

### MessageLegBody

> **MessageLegBody**: `object`

#### Type declaration

##### direction

> **direction**: [`CallDirection`](../Vonage%20Voice/README.md#calldirection)

Call direction of the message leg

##### legId

> **legId**: `string`

Id of the message leg

##### state

> **state**: [`LegState`](README.md#legstate)

State of the message leg

##### status

> **status**: [`CallStatus`](../Vonage%20Voice/README.md#callstatus)

Call status of the message leg

##### statusHistory

> **statusHistory**: `object`

Last status of the leg

##### statusHistory.conversationId?

> `optional` **conversationId**: `string`

Conversation Id

##### statusHistory.knockerId?

> `optional` **knockerId**: `string`

Id of the knocker

##### statusHistory.memberId?

> `optional` **memberId**: `string`

Member Id

##### statusHistory.state

> **state**: [`LegState`](README.md#legstate)

Last state of the leg

##### statusHistory.status

> **status**: [`CallStatus`](../Vonage%20Voice/README.md#callstatus)

Call status of the leg

##### type

> **type**: [`Channels`](../Vonage%20Messages/README.md#channels)

Channel type of the message leg

#### Source

[conversations/lib/types/messageLegBody.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageLegBody.ts#L23)

***

### MessageLocationBody

> **MessageLocationBody**: `object`

#### Type declaration

##### location

> **location**: `object`

##### location.address

> **address**: `string`

Address

##### location.latitude

> **latitude**: `string`

Latitude

##### location.longitude

> **longitude**: `string`

Longitude

##### location.name

> **name**: `string`

Name

##### messageType

> **messageType**: [`LOCATION`](README.md#location)

Message Type

#### Source

[conversations/lib/types/messageLocationBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageLocationBody.ts#L3)

***

### MessageMemberBody

> **MessageMemberBody**: `object` & `Omit`\<[`Member`](README.md#member), `"status"` \| `"id"` \| `"conversationId"`\> & `Omit`\<[`UpdateMemberParameters`](README.md#updatememberparameters), `"state"` \| `"from"`\>

#### Type declaration

##### audio?

> `optional` **audio**: `boolean`

Audio Message

##### memberId

> **memberId**: `string`

Member ID

#### Source

[conversations/lib/types/messageMemberBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageMemberBody.ts#L4)

***

### MessagePlayDTMFBody

> **MessagePlayDTMFBody**: `object`

#### Type declaration

##### channel

> **channel**: `object`

Channel information.

##### channel.from

> **from**: `object`

Channel message was sent from.

##### channel.from.from

> **from**: `object`

From Channel information.

##### channel.from.from.type

> **type**: [`Channels`](../Vonage%20Messages/README.md#channels)

Channel type.

##### channel.from.to

> **to**: `object`

To Channel information.

##### channel.from.to.type

> **type**: `string`

Channel type.

##### channel.from.to.user

> **user**: `string`

User ID.

##### channel.from.type

> **type**: [`Channels`](../Vonage%20Messages/README.md#channels)

Channel type.

##### channel.headers

> **headers**: `Record`\<`string`, `string`\>

Message headers

##### channel.id

> **id**: `string`

Mmessage Id

##### channel.to

> **to**: `object`

Channel message was sent to.

##### channel.to.from

> **from**: `object`

From Channel information.

##### channel.to.from.type

> **type**: [`Channels`](../Vonage%20Messages/README.md#channels)

Channel type.

##### channel.to.to

> **to**: `object`

To Channel information.

##### channel.to.to.type

> **type**: `string`

Channel type.

##### channel.to.to.user

> **user**: `string`

User ID.

##### channel.to.type

> **type**: [`Channels`](../Vonage%20Messages/README.md#channels)

Channel type.

##### channel.type

> **type**: `"app"` \| `"phone"` \| `"sip"` \| `"websocket"` \| `"vcp"` \| `"websocket"`

Message type

##### digits

> **digits**: `string`

The digits to play.

##### dtmfSeq?

> `optional` **dtmfSeq**: `number`

The sequence number of the DTMF event.

##### duration

> **duration**: `number`

The duration of the DTMF event.

##### method

> **method**: `"in"`

The method used to send the DTMF event.

#### Source

[conversations/lib/types/messagePlayDTMFBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messagePlayDTMFBody.ts#L3)

***

### MessageRTCAnswerBody

> **MessageRTCAnswerBody**: `object` & [`MessageRTCIdBody`](README.md#messagertcidbody)

#### Type declaration

##### answer

> **answer**: `string`

##### isFromMb

> **isFromMb**: `boolean`

##### sessionDestination

> **sessionDestination**: `string`

#### Source

[conversations/lib/types/messageRTCAnswerBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageRTCAnswerBody.ts#L3)

***

### MessageRTCIdBody

> **MessageRTCIdBody**: `object`

#### Type declaration

##### rtcId

> **rtcId**: `string`

RTC ID

#### Source

[conversations/lib/types/messageRTCIdBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageRTCIdBody.ts#L1)

***

### MessageRandomBody

> **MessageRandomBody**: `object`

#### Type declaration

##### messageType

> **messageType**: [`RANDOM`](README.md#random)

#### Source

[conversations/lib/types/messageRandomBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageRandomBody.ts#L3)

***

### MessageRecordBody

> **MessageRecordBody**: `object`

#### Type declaration

##### beepEnd

> **beepEnd**: `boolean`

Play beep at the end of the recording

##### beepStart

> **beepStart**: `boolean`

Play beep at the beginning of the recording

##### channels

> **channels**: `number`

Number of channels

##### detectSpeach

> **detectSpeach**: `boolean`

Detect speech

##### format

> **format**: `string`

Audio format

##### multiTrack

> **multiTrack**: `boolean`

Recording has multiple tracks

##### recordId

> **recordId**: `string`

Recording ID

##### split

> **split**: `boolean`

Split the audio

##### streamed

> **streamed**: `boolean`

Audio is streamed

##### transcription

> **transcription**: `object`

Transcription settings

##### transcription.language

> **language**: `string`

Transcription language

##### transcription.sentimentAnalysis

> **sentimentAnalysis**: `boolean`

Include sentiment analysis

##### validity

> **validity**: `number`

Recording URL

#### Source

[conversations/lib/types/messageRecordBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageRecordBody.ts#L1)

***

### MessageRecordIdBody

> **MessageRecordIdBody**: `object`

#### Type declaration

##### recordId

> **recordId**: `string`

Recording ID

#### Source

[conversations/lib/types/messageRecordIdBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageRecordIdBody.ts#L1)

***

### MessageSIPBody

> **MessageSIPBody**: `object`

Standard SIP and RTC message body

#### Remarks

This is the same body for RTC and SIP

#### Type declaration

##### channel

> **channel**: [`AnyChannel`](../Vonage%20Messages/README.md#anychannel)

Call channel

#### Source

[conversations/lib/types/messageSIPBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageSIPBody.ts#L8)

***

### MessageSIPDirectionBody

> **MessageSIPDirectionBody**: `object` & [`MessageSIPBody`](README.md#messagesipbody)

Standard SIP and RTC message body with direction

#### Remarks

This is the same body for RTC and SIP

#### Type declaration

##### direction

> **direction**: [`CallDirection`](../Vonage%20Voice/README.md#calldirection)

Direction of the call

#### Source

[conversations/lib/types/messageSIPDirectionBody.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageSIPDirectionBody.ts#L9)

***

### MessageSIPHangupBody

> **MessageSIPHangupBody**: `object` & [`MessageSIPDirectionBody`](README.md#messagesipdirectionbody)

Standard SIP and RTC

#### Remarks

This is the same body for RTC and SIP

#### Type declaration

##### bandwidth

> **bandwidth**: `object`

Bandwidth of the call

##### bandwidth.byteIn

> **byteIn**: `number`

Total number of bytes received

##### bandwidth.byteOut

> **byteOut**: `number`

Total number of bytes sent

##### quality

> **quality**: `object`

Quality of the call

##### quality.flawTotal

> **flawTotal**: `number`

Total number of packets that had flaws

##### quality.jitterBurstRate

> **jitterBurstRate**: `number`

Average amount of jitter burst

##### quality.jitterLossRate

> **jitterLossRate**: `number`

Average amount of jitter loss

##### quality.jitterMaxVar

> **jitterMaxVar**: `number`

Most amount ofjitter

##### quality.jitterMinVar

> **jitterMinVar**: `number`

Least amount of jitter

##### quality.mosScore

> **mosScore**: `number`

The MOS score of the call

##### quality.packetCnt

> **packetCnt**: `number`

Total number of packets

##### quality.packetLossPerc

> **packetLossPerc**: `number`

Total number of packets lost

##### quality.qualityPercentage

> **qualityPercentage**: `number`

The percentage of the call that was not silence

##### reason

> **reason**: `object`

The reason of the call hangup

##### reason.code

> **code**: `string`

The SIP reason Code of the call

##### reason.sipCode

> **sipCode**: `string`

The SIP code of the call

##### reason.text

> **text**: `string`

The reason of the call

#### Source

[conversations/lib/types/messageSIPHangupBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageSIPHangupBody.ts#L8)

***

### MessageSIPMachineBody

> **MessageSIPMachineBody**: `object` & [`MessageSIPBody`](README.md#messagesipbody)

#### Type declaration

##### confidence

> **confidence**: `number`

Confidence of the machine detection

##### type

> **type**: `string`

Type of SIP call

#### Source

[conversations/lib/types/messageSIPMachineBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageSIPMachineBody.ts#L3)

***

### MessageSIPStatusBody

> **MessageSIPStatusBody**: `object` & [`MessageSIPBody`](README.md#messagesipbody)

SIP and RTC message body with status

#### Remarks

This is the same body for RTC and SIP

#### Type declaration

##### direction

> **direction**: [`CallDirection`](../Vonage%20Voice/README.md#calldirection)

Direction of the call

##### duration

> **duration**: `string`

Call duration

##### endTime

> **endTime**: `string`

Time of the end of the call

##### from

> **from**: `string`

Phone number of the caller

##### networkCode

> **networkCode**: `string`

Network code of the caller

##### price

> **price**: `string`

Price for the call

##### rate

> **rate**: `string`

Rate per minute

##### requestTime

> **requestTime**: `string`

Time of the request

##### startTime

> **startTime**: `string`

Time of the start of the call

##### state

> **state**: `object`

State of the call

##### state.status

> **status**: [`CallStatus`](../Vonage%20Voice/README.md#callstatus)

Status of the call

##### status

> **status**: [`CallStatus`](../Vonage%20Voice/README.md#callstatus)

Status of the call

##### to

> **to**: `string`

Phone number

#### Source

[conversations/lib/types/messageSIPStatusBody.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageSIPStatusBody.ts#L9)

***

### MessageSayBody

> **MessageSayBody**: `object`

#### Type declaration

##### language

> **language**: `string`

The language of the voice

##### level

> **level**: `number`

Volume level

##### loop

> **loop**: `number`

Number of times to repeat the audio

##### premium

> **premium**: `boolean`

Whether to use the premium voice

##### queue

> **queue**: `boolean`

Queue the audio

##### ssml

> **ssml**: `boolean`

Whether to use SSML

##### style

> **style**: `number`

The style of the voice

##### text

> **text**: `string`

The text to say

##### voiceName

> **voiceName**: `string`

The name of the voice to use

#### Source

[conversations/lib/types/messageSayBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageSayBody.ts#L1)

***

### MessageSayIdBody

> **MessageSayIdBody**: `object`

#### Type declaration

##### sayId

> **sayId**: `string`

The ID of the message.

#### Source

[conversations/lib/types/messageSayIdBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageSayIdBody.ts#L1)

***

### MessageStatusBody

> **MessageStatusBody**: `object`

#### Type declaration

##### audio?

> `optional` **audio**: `object`

##### audio.url

> **url**: `string`

Audio URL

##### channelType?

> `optional` **channelType**: `"sms"` \| `"mms"` \| `"whatsapp"` \| `"viber"` \| `"messenger"`

Channel type

##### custom?

> `optional` **custom**: `Record`\<`string`, `unknown`\>

##### error?

> `optional` **error**: `Record`\<`string`, `unknown`\>

Message error

##### file?

> `optional` **file**: `object`

##### file.url

> **url**: `string`

File URL

##### from?

> `optional` **from**: `string`

Member ID of the sender.

##### image?

> `optional` **image**: `object`

##### image.url

> **url**: `string`

Image URL

##### location?

> `optional` **location**: `object`

##### location.address

> **address**: `string`

Location address

##### location.latitude

> **latitude**: `number`

Latitude

##### location.longitude

> **longitude**: `number`

Longitude

##### location.name

> **name**: `string`

Location name

##### messageType?

> `optional` **messageType**: [`EventMessageType`](README.md#eventmessagetype)

Type of event

##### messageUUID?

> `optional` **messageUUID**: `string`

The ID of the message.

##### originalEventId?

> `optional` **originalEventId**: `string`

The ID of the message.

##### template?

> `optional` **template**: `object`

##### template.name

> **name**: `string`

##### template.parameters

> **parameters**: `string`[]

Template variables

##### text?

> `optional` **text**: `string`

Message text

##### to?

> `optional` **to**: `string`

Member ID of the recipient.

##### vcard?

> `optional` **vcard**: `object`

##### vcard.url

> **url**: `string`

VCard URL

##### video?

> `optional` **video**: `object`

##### video.url

> **url**: `string`

Video URL

##### whatsapp?

> `optional` **whatsapp**: `object`

##### whatsapp.locale

> **locale**: `string`

Whats App locale

##### whatsapp.policy

> **policy**: `string`

Whats App policy

#### Source

[conversations/lib/types/messageStatusBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageStatusBody.ts#L3)

***

### MessageTemplateBody

> **MessageTemplateBody**: `object`

#### Type declaration

##### messageType

> **messageType**: [`TEMPLATE`](README.md#template)

Message type

##### template

> **template**: `object`

Message template

##### template.name

> **name**: `string`

Template name

##### template.parameters

> **parameters**: `unknown`[]

Template parameters

##### template.whatsapp

> **whatsapp**: `object`

Whatsapp settings

##### template.whatsapp.locale

> **locale**: `string`

Template locale

##### template.whatsapp.policy

> **policy**: `string`

Template policy

#### Source

[conversations/lib/types/messageTemplateBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageTemplateBody.ts#L3)

***

### MessageTextBody

> **MessageTextBody**: `object`

#### Type declaration

##### messageType

> **messageType**: [`TEXT`](README.md#text)

Message type

##### text

> **text**: `string`

Message text

#### Source

[conversations/lib/types/messageTextBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageTextBody.ts#L3)

***

### MessageVCardBody

> **MessageVCardBody**: `object`

#### Type declaration

##### image

> **image**: `object`

##### image.url

> **url**: `string`

Image URL

##### messageType

> **messageType**: [`VCARD`](README.md#vcard)

Message type

##### vcard

> **vcard**: `object`

Message vcard

##### vcard.url

> **url**: `string`

Vcard url

#### Source

[conversations/lib/types/messageVCardBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageVCardBody.ts#L3)

***

### MessageVideoBody

> **MessageVideoBody**: `object`

#### Type declaration

##### messageType

> **messageType**: [`VIDEO`](README.md#video)

Message type

##### video

> **video**: `object`

Message video

##### video.url

> **url**: `string`

Video URL

#### Source

[conversations/lib/types/messageVideoBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/messageVideoBody.ts#L3)

***

### PhoneNumberChannel

> **PhoneNumberChannel**: `object`

Type representing a phone number channel.

#### Type declaration

##### number

> **number**: `string`

The phone number.

##### type

> **type**: [`PHONE`](README.md#phone)

The type of channel (phone).

#### Source

[conversations/lib/types/phoneNumberChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/phoneNumberChannel.ts#L6)

***

### Session

> **Session**: `object`

#### Type declaration

##### apiKey

> **apiKey**: `string`

The API Key for the session.

##### id

> **id**: `string`

The ID of the session.

##### properties

> **properties**: `object`

Session properties

##### properties.ttl

> **ttl**: `number`

Time to live in seconds.

##### user

> **user**: [`SessionUser`](README.md#sessionuser)

User for the session

#### Source

[conversations/lib/types/session.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/session.ts#L13)

***

### SessionPage

> **SessionPage**: `object`

#### Type declaration

##### links?

> `optional` **links**: `Record`\<`string`, [`APILink`](../Vonage%20Server%20Client/README.md#apilink)\>

HAL links for the page.

##### pageSize

> **pageSize**: `number`

The number of items in the page.

##### sessions

> **sessions**: [`Session`](README.md#session)[]

Sessions in the page.

#### Source

[conversations/lib/types/sessionPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/sessionPage.ts#L4)

***

### SessionPageResponse

> **SessionPageResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

HAL Page response

##### \_embedded.sessions

> **sessions**: [`SessionResponse`](README.md#sessionresponse)[]

The sessions in the page.

##### page\_size

> **page\_size**: `number`

Number of members in the page.

#### Source

[conversations/lib/types/responses/sessionPageResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/sessionPageResponse.ts#L4)

***

### SessionResponse

> **SessionResponse**: `object` & `Omit`\<[`Session`](README.md#session), `"user"`\>

A session as its returned from the API

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

##### \_embedded.api\_key

> **api\_key**: `string`

API Key for the session.

##### \_embedded.user

> **user**: [`SessionUser`](README.md#sessionuser)

The matching user for this member.

#### Source

[conversations/lib/types/responses/sessionResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/responses/sessionResponse.ts#L6)

***

### SessionUser

> **SessionUser**: `object`

#### Type declaration

##### id

> **id**: `string`

The ID of the user.

##### name

> **name**: `string`

The name of the user.

#### Source

[conversations/lib/types/session.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/session.ts#L1)

***

### SipChannel

> **SipChannel**: `object`

Type representing a SIP channel.

#### Type declaration

##### password

> **password**: `string`

The SIP password.

##### type

> **type**: [`SIP`](README.md#sip)

The type of channel (SIP).

##### uri

> **uri**: `string`

The SIP URI.

##### username

> **username**: `string`

The SIP username.

#### Source

[conversations/lib/types/sipChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/sipChannel.ts#L6)

***

### UpdateMemberParameters

> **UpdateMemberParameters**: `object`

Parameters for updating a member.

#### Type declaration

##### from

> **from**: `string`

Member ID of who is making the update.

##### reason?

> `optional` **reason**: `object`

The reason for the update.

##### reason.code

> **code**: `string`

The reason code.

##### reason.text

> **text**: `string`

The reason text.

##### state

> **state**: [`LEFT`](README.md#left) \| [`JOINED`](README.md#joined)

The new state to public set

Setting to `MemberState.LEFT` will remove the member from the `reason` is
required when setting to `MemberState.JOINED`

#### Source

[conversations/lib/types/parameters/updateMemberParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/parameters/updateMemberParameters.ts#L6)

***

### VbcChannel

> **VbcChannel**: `object`

Type representing a VBC (Voice Business Cloud) channel.

#### Type declaration

##### extension

> **extension**: `string`

The VBC extension.

##### type

> **type**: [`VBC`](README.md#vbc)

The type of channel (VBC).

#### Source

[conversations/lib/types/vbcChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/vbcChannel.ts#L6)

***

### WebSocketChannel

> **WebSocketChannel**: `object`

Type representing a WebSocket channel.

#### Type declaration

##### contentType

> **contentType**: `string`

The content type for WebSocket.

##### type

> **type**: [`ChannelType`](README.md#channeltype)

The type of channel (WebSocket).

##### uri

> **uri**: `string`

The WebSocket URI.

#### Source

[conversations/lib/types/websocketChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/conversations/lib/types/websocketChannel.ts#L6)
