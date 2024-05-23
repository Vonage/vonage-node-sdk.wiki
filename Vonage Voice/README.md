**Vonage Voice** • **Docs**

***

[Documentation](../README.md) / Vonage Voice

# Vonage Voice SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/voice?label=%40vonage%2Fvoice&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Voice SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

If you are updating from V2 to V3, please check the migration guide found [here](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/voice/v2_TO_v3_MIGRATION_GUIDE.md)

* [Installation](#installation)
* [Usage](#usage)
* [Promises](#promises)
* [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Voice API.

### With NPM

```bash
npm install @vonage/voice
```

### With Yarn

```bash
yarn add @vonage/voice
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `voice` property off of the client that you instantiate.

```js
const { Vonage } = require('@vonage/server-sdk');

const credentials = {
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
};
const options = {};
const vonage = new Vonage(credentials, options);

vonage.voice.getCall(CALL_UUID)
  .then(resp => console.log(resp))
  .catch(err => console.error(err));
```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if you only need to use the Voice API. All you need to do is `require('@vonage/voice')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/auth');
const { Voice } = require('@vonage/voice');

const credentials = new Auth({
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
});
const options = {};
const voiceClient = new Voice(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.voice.getCall(CALL_UUID)

vonage.voice.getCall(CALL_UUID)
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

### AdvancedMachineDetectionMode

Enum representing different modes for advanced machine detection in the Connect NCCO action.

#### Enumeration Members

##### DETECT

> **DETECT**: `"detect"`

Detect mode, used for advanced machine detection without beep detection.

###### Source

[voice/lib/enums/AdvancedMachineDetectionMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/AdvancedMachineDetectionMode.ts#L8)

##### DETECTBEEP

> **DETECTBEEP**: `"detect_beep"`

Detect beep mode, used for advanced machine detection with beep detection.

###### Source

[voice/lib/enums/AdvancedMachineDetectionMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/AdvancedMachineDetectionMode.ts#L13)

***

### CallDirection

Enum representing the direction of a call, whether it is outbound or inbound.

#### Enumeration Members

##### INBOUND

> **INBOUND**: `"inbound"`

Inbound call direction.

###### Source

[voice/lib/enums/CallDirection.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallDirection.ts#L13)

##### OUTBOUND

> **OUTBOUND**: `"outbound"`

Outbound call direction.

###### Source

[voice/lib/enums/CallDirection.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallDirection.ts#L8)

***

### CallStatus

Enum representing the status of a call, including its various stages and outcomes.

#### Enumeration Members

##### ANSWERED

> **ANSWERED**: `"answered"`

The call has been answered.

###### Source

[voice/lib/enums/CallStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L18)

##### BUSY

> **BUSY**: `"busy"`

The call is busy.

###### Source

[voice/lib/enums/CallStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L33)

##### CANCELLED

> **CANCELLED**: `"cancelled"`

The call has been cancelled.

###### Source

[voice/lib/enums/CallStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L38)

##### COMPLETED

> **COMPLETED**: `"completed"`

The call has been completed.

###### Source

[voice/lib/enums/CallStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L28)

##### FAILED

> **FAILED**: `"failed"`

The call has failed.

###### Source

[voice/lib/enums/CallStatus.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L43)

##### MACHINE

> **MACHINE**: `"machine"`

The call has been detected as a machine.

###### Source

[voice/lib/enums/CallStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L23)

##### REJECTED

> **REJECTED**: `"rejected"`

The call has been rejected.

###### Source

[voice/lib/enums/CallStatus.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L48)

##### RINGING

> **RINGING**: `"ringing"`

The call is ringing.

###### Source

[voice/lib/enums/CallStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L13)

##### STARTED

> **STARTED**: `"started"`

The call has started.

###### Source

[voice/lib/enums/CallStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L8)

##### TIMEOUT

> **TIMEOUT**: `"timeout"`

The call has timed out.

###### Source

[voice/lib/enums/CallStatus.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L53)

##### UNANSWERED

> **UNANSWERED**: `"unanswered"`

The call went unanswered.

###### Source

[voice/lib/enums/CallStatus.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/CallStatus.ts#L58)

***

### ConnectEventType

Enum representing different event types for the Connect NCCO action.

#### Enumeration Members

##### SYNCHRONOUS

> **SYNCHRONOUS**: `"synchronous"`

Synchronous event type.

###### Source

[voice/lib/enums/NCCO/ConnectEventType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCO/ConnectEventType.ts#L8)

***

### HttpMethod

Enum representing HTTP methods used for making web requests.

#### Enumeration Members

##### GET

> **GET**: `"GET"`

The HTTP GET method, used for retrieving data from a server.

###### Source

[voice/lib/enums/HttpMethod.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/HttpMethod.ts#L8)

##### POST

> **POST**: `"POST"`

The HTTP POST method, used for sending data to a server to create or update resources.

###### Source

[voice/lib/enums/HttpMethod.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/HttpMethod.ts#L13)

***

### MachineDetection

Enum representing machine detection behavior for the Connect NCCO action.

#### Enumeration Members

##### CONTINUE

> **CONTINUE**: `"continue"`

Continue with the call if machine detection is triggered.

###### Source

[voice/lib/enums/NCCO/MachineDetection.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCO/MachineDetection.ts#L8)

##### HANGUP

> **HANGUP**: `"hangup"`

Hang up the call if machine detection is triggered.

###### Source

[voice/lib/enums/NCCO/MachineDetection.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCO/MachineDetection.ts#L13)

***

### MachineDetectionBehavior

Enum representing the behavior of machine detection in a call.

#### Enumeration Members

##### CONTINUE

> **CONTINUE**: `"continue"`

Continue the call even if a machine is detected.

###### Source

[voice/lib/enums/MachineDetctionBehavior.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/MachineDetctionBehavior.ts#L8)

##### HANGUP

> **HANGUP**: `"hangup"`

Hang up the call if a machine is detected.

###### Source

[voice/lib/enums/MachineDetctionBehavior.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/MachineDetctionBehavior.ts#L13)

***

### NCCOActions

Enum representing the available actions in a Nexmo Call Control Object (NCCO).

#### Enumeration Members

##### CONNECT

> **CONNECT**: `"connect"`

Connect the call to an endpoint or multiple endpoints.

###### Source

[voice/lib/enums/NCCOActions.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCOActions.ts#L8)

##### CONVERSATION

> **CONVERSATION**: `"conversation"`

Start a conversation that can include multiple participants.

###### Source

[voice/lib/enums/NCCOActions.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCOActions.ts#L13)

##### INPUT

> **INPUT**: `"input"`

Collect input from the caller, including DTMF tones or speech.

###### Source

[voice/lib/enums/NCCOActions.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCOActions.ts#L18)

##### NOTIFY

> **NOTIFY**: `"notify"`

Send a notification or message to a specified endpoint.

###### Source

[voice/lib/enums/NCCOActions.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCOActions.ts#L23)

##### RECORD

> **RECORD**: `"record"`

Record the audio of a call.

###### Source

[voice/lib/enums/NCCOActions.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCOActions.ts#L28)

##### STREAM

> **STREAM**: `"stream"`

Stream audio to a call.

###### Source

[voice/lib/enums/NCCOActions.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCOActions.ts#L33)

##### TALK

> **TALK**: `"talk"`

Play a text-to-speech message to the caller.

###### Source

[voice/lib/enums/NCCOActions.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCOActions.ts#L38)

***

### RecordingFormat

Enum representing different recording formats for the Record NCCO action.

#### Enumeration Members

##### MP3

> **MP3**: `"mp3"`

MP3 audio format.

###### Source

[voice/lib/enums/NCCO/RecordingFormat.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCO/RecordingFormat.ts#L8)

##### OGG

> **OGG**: `"ogg"`

OGG audio format.

###### Source

[voice/lib/enums/NCCO/RecordingFormat.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCO/RecordingFormat.ts#L18)

##### WAV

> **WAV**: `"wav"`

WAV audio format.

###### Source

[voice/lib/enums/NCCO/RecordingFormat.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/NCCO/RecordingFormat.ts#L13)

***

### TTSLanguages

Enum representing the supported Text-to-Speech (TTS) languages for Nexmo's voice calls.

#### Enumeration Members

##### AF\_ZA

> **AF\_ZA**: `"af-ZA"`

Afrikaans (af-ZA) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L8)

##### AR

> **AR**: `"ar"`

Arabic (ar) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L13)

##### BG\_BG

> **BG\_BG**: `"bg-BG"`

Bulgarian (bg-BG) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L18)

##### BN\_IN

> **BN\_IN**: `"bn-IN"`

Bengali (bn-IN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L23)

##### CA\_ES

> **CA\_ES**: `"ca-ES"`

Catalan, Valencian (ca-ES) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L28)

##### CMN\_CN

> **CMN\_CN**: `"cmn-CN"`

China Chinese, Mandarin (cmn-CN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L33)

##### CMN\_TW

> **CMN\_TW**: `"cmn-TW"`

Taiwan Chinese, Mandarin (cmn-TW) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L38)

##### CS\_CZ

> **CS\_CZ**: `"cs-CZ"`

Czech (cs-CZ) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L43)

##### CY\_GB

> **CY\_GB**: `"cy-GB"`

Welsh (cy-GB) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L48)

##### DA\_DK

> **DA\_DK**: `"da-DK"`

Danish (da-DK) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L53)

##### DE\_AT

> **DE\_AT**: `"de-AT"`

Austria German (de-AT) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L58)

##### DE\_DE

> **DE\_DE**: `"de-DE"`

German (de-DE) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L63)

##### EL\_GR

> **EL\_GR**: `"el-GR"`

Greek (el-GR) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L68)

##### EN\_AU

> **EN\_AU**: `"en-AU"`

Australia English (en-AU) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L73)

##### EN\_GB

> **EN\_GB**: `"en-GB"`

United Kingdom English (en-GB) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L78)

##### EN\_GB\_SCT

> **EN\_GB\_SCT**: `"en-GB-SCT"`

Scotland English (en-GB-SCT) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L83)

##### EN\_GB\_WLS

> **EN\_GB\_WLS**: `"en-GB-WLS"`

Wales English (en-GB-WLS) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L88)

##### EN\_IE

> **EN\_IE**: `"en-IE"`

Ireland English (en-IE) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L93)

##### EN\_IN

> **EN\_IN**: `"en-IN"`

India English (en-IN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L98)

##### EN\_NZ

> **EN\_NZ**: `"en-NZ"`

New Zealand English (en-NZ) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L103)

##### EN\_US

> **EN\_US**: `"en-US"`

United States English (en-US) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L108)

##### EN\_ZA

> **EN\_ZA**: `"en-ZA"`

South Africa English (en-ZA) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L113)

##### ES\_CO

> **ES\_CO**: `"es-CO"`

Colombia Spanish (es-CO) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L118)

##### ES\_ES

> **ES\_ES**: `"es-ES"`

Spain Spanish (es-ES) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L123)

##### ES\_MX

> **ES\_MX**: `"es-MX"`

Mexico Spanish (es-MX) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L128)

##### ES\_US

> **ES\_US**: `"es-US"`

United States Spanish (es-US) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L133)

##### EU\_ES

> **EU\_ES**: `"eu-ES"`

Basque (eu-ES) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L138)

##### FIL\_PH

> **FIL\_PH**: `"fil-PH"`

Filipino (fil-PH) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L148)

##### FI\_FI

> **FI\_FI**: `"fi-FI"`

Finnish (fi-FI) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L143)

##### FR\_CA

> **FR\_CA**: `"fr-CA"`

Canada French (fr-CA) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:153](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L153)

##### FR\_FR

> **FR\_FR**: `"fr-FR"`

France French (fr-FR) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:158](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L158)

##### GL\_ES

> **GL\_ES**: `"gl-ES"`

Spain Galician (gl-ES) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:163](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L163)

##### GU\_IN

> **GU\_IN**: `"gu-IN"`

Gujarati (gu-IN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L168)

##### HE\_IL

> **HE\_IL**: `"he-IL"`

Hebrew (he-IL) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:173](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L173)

##### HI\_IN

> **HI\_IN**: `"hi-IN"`

Hindi (hi-IN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L178)

##### HU\_HU

> **HU\_HU**: `"hu-HU"`

Hungarian (hu-HU) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L183)

##### ID\_ID

> **ID\_ID**: `"id-ID"`

Indonesian (id-ID) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:188](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L188)

##### IS\_IS

> **IS\_IS**: `"is-IS"`

Icelandic (is-IS) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:193](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L193)

##### IT\_IT

> **IT\_IT**: `"it-IT"`

Italian (it-IT) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:198](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L198)

##### JA\_JP

> **JA\_JP**: `"ja-JP"`

Japanese (ja-JP) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:203](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L203)

##### KN\_IN

> **KN\_IN**: `"kn-IN"`

Kannada (kn-IN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:208](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L208)

##### KO\_KR

> **KO\_KR**: `"ko-KR"`

Korean (ko-KR) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:213](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L213)

##### LV\_LV

> **LV\_LV**: `"lv-LV"`

Latvian (lv-LV) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:218](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L218)

##### ML\_IN

> **ML\_IN**: `"ml-IN"`

Malayalam (ml-IN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:223](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L223)

##### MS\_MY

> **MS\_MY**: `"ms-MY"`

Malay (ms-MY) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:228](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L228)

##### NB\_NO

> **NB\_NO**: `"nb-NO"`

Norwegian (nb-NO) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:233](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L233)

##### NL\_BE

> **NL\_BE**: `"nl-BE"`

Belgium Dutch (nl-BE) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:238](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L238)

##### NL\_NL

> **NL\_NL**: `"nl-NL"`

Netherlands Dutch (nl-NL) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:243](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L243)

##### NO\_NO

> **NO\_NO**: `"no-NO"`

Norwegian (no-NO) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:248](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L248)

##### PA\_IN

> **PA\_IN**: `"pa-IN"`

Punjabi (pa-IN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:253](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L253)

##### PL\_PL

> **PL\_PL**: `"pl-PL"`

Polish (pl-PL) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:258](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L258)

##### PT\_BR

> **PT\_BR**: `"pt-BR"`

Brazil Portuguese (pt-BR) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:263](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L263)

##### PT\_PT

> **PT\_PT**: `"pt-PT"`

Portugal Portuguese (pt-PT) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:268](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L268)

##### RO\_RO

> **RO\_RO**: `"ro-RO"`

Romanian (ro-RO) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:273](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L273)

##### RU\_RU

> **RU\_RU**: `"ru-RU"`

Russian (ru-RU) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:278](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L278)

##### SK\_SK

> **SK\_SK**: `"sk-SK"`

Slovak (sk-SK) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:283](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L283)

##### SR\_RS

> **SR\_RS**: `"sr-RS"`

Serbian (sr-RS) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:288](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L288)

##### SV\_SE

> **SV\_SE**: `"sv-SE"`

Swedish (sv-SE) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:293](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L293)

##### TA\_IN

> **TA\_IN**: `"ta-IN"`

Tamil (ta-IN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:298](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L298)

##### TE\_IN

> **TE\_IN**: `"te-IN"`

Telugu (te-IN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:303](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L303)

##### TH\_TH

> **TH\_TH**: `"th-TH"`

Thai (th-TH) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:308](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L308)

##### TR\_TR

> **TR\_TR**: `"tr-TR"`

Turkish (tr-TR) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:313](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L313)

##### UK\_UA

> **UK\_UA**: `"uk-UA"`

Ukrainian (uk-UA) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:318](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L318)

##### VI\_VN

> **VI\_VN**: `"vi-VN"`

Vietnamese (vi-VN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:323](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L323)

##### YUE\_CN

> **YUE\_CN**: `"yue-CN"`

China Chinese, Cantonese (yue-CN) - Supported Text-to-Speech (TTS) language.

###### Source

[voice/lib/enums/TTSLanguages.ts:328](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSLanguages.ts#L328)

***

### TTSVoices

Enum representing supported Text-to-Speech (TTS) voices.

#### Enumeration Members

##### ADITI

> **ADITI**: `"Aditi"`

Aditi - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L8)

##### AGNIESZKA

> **AGNIESZKA**: `"Agnieszka"`

Agnieszka - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L13)

##### ALVA

> **ALVA**: `"Alva"`

Alva - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L18)

##### AMY

> **AMY**: `"Amy"`

Amy - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L23)

##### ASTRID

> **ASTRID**: `"Astrid"`

Astrid - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L28)

##### BIANCA

> **BIANCA**: `"Bianca"`

Bianca - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L33)

##### BRIAN

> **BRIAN**: `"Brian"`

Brian - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L38)

##### CARLA

> **CARLA**: `"Carla"`

Carla - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L43)

##### CARMEN

> **CARMEN**: `"Carmen"`

Carmen - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L48)

##### CARMIT

> **CARMIT**: `"Carmit"`

Carmit - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L53)

##### CATARINA

> **CATARINA**: `"Catarina"`

Catarina - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L58)

##### CELINE

> **CELINE**: `"Celine"`

Celine - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L63)

##### CEM

> **CEM**: `"Cem"`

Cem - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L68)

##### CHANTAL

> **CHANTAL**: `"Chantal"`

Chantal - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L73)

##### CHIPMUNK

> **CHIPMUNK**: `"Chipmunk"`

Chipmunk - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L78)

##### CONCHITA

> **CONCHITA**: `"Conchita"`

Conchita - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L83)

##### CRISTIANO

> **CRISTIANO**: `"Cristiano"`

Cristiano - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L88)

##### DAMAYANTI

> **DAMAYANTI**: `"Damayanti"`

Damayanti - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L93)

##### DORA

> **DORA**: `"Dora"`

Dora - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L98)

##### EMMA

> **EMMA**: `"Emma"`

Emma - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L103)

##### EMPAR

> **EMPAR**: `"Empar"`

Empar - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L108)

##### ENRIQUE

> **ENRIQUE**: `"Enrique"`

Enrique - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L113)

##### ERIC

> **ERIC**: `"Eric"`

Eric - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L118)

##### EWA

> **EWA**: `"Ewa"`

Ewa - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L123)

##### FELIPE

> **FELIPE**: `"Felipe"`

Felipe - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L128)

##### FILIZ

> **FILIZ**: `"Filiz"`

Filiz - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L133)

##### GERAINT

> **GERAINT**: `"Geraint"`

Geraint - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L138)

##### GIORGIO

> **GIORGIO**: `"Giorgio"`

Giorgio - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L143)

##### GWYNETH

> **GWYNETH**: `"Gwyneth"`

Gwyneth - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L148)

##### HANS

> **HANS**: `"Hans"`

Hans - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:153](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L153)

##### HENRIK

> **HENRIK**: `"Henrik"`

Henrik - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:158](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L158)

##### INES

> **INES**: `"Ines"`

Ines - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:163](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L163)

##### IOANA

> **IOANA**: `"Ioana"`

Ioana - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L168)

##### IVETA

> **IVETA**: `"Iveta"`

Iveta - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:173](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L173)

##### IVY

> **IVY**: `"Ivy"`

Ivy - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L178)

##### JACEK

> **JACEK**: `"Jacek"`

Jacek - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L183)

##### JAN

> **JAN**: `"Jan"`

Jan - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:188](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L188)

##### JENNIFER

> **JENNIFER**: `"Jennifer"`

Jennifer - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:193](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L193)

##### JOANA

> **JOANA**: `"Joana"`

Joana - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:198](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L198)

##### JOANNA

> **JOANNA**: `"Joanna"`

Joanna - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:203](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L203)

##### JOEY

> **JOEY**: `"Joey"`

Joey - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:208](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L208)

##### JORDI

> **JORDI**: `"Jordi"`

Jordi - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:213](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L213)

##### JUSTIN

> **JUSTIN**: `"Justin"`

Justin - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:218](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L218)

##### KANYA

> **KANYA**: `"Kanya"`

Kanya - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:223](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L223)

##### KARL

> **KARL**: `"Karl"`

Karl - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:228](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L228)

##### KENDRA

> **KENDRA**: `"Kendra"`

Kendra - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:233](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L233)

##### KIMBERLY

> **KIMBERLY**: `"Kimberly"`

Kimberly - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:238](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L238)

##### LAILA

> **LAILA**: `"Laila"`

Laila - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:243](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L243)

##### LAURA

> **LAURA**: `"Laura"`

Laura - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:248](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L248)

##### LEA

> **LEA**: `"Lea"`

Lea - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:253](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L253)

##### LEKHA

> **LEKHA**: `"Lekha"`

Lekha - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:258](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L258)

##### LIV

> **LIV**: `"Liv"`

Liv - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:263](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L263)

##### LOTTE

> **LOTTE**: `"Lotte"`

Lotte - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:268](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L268)

##### LUCIA

> **LUCIA**: `"Lucia"`

Lucia - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:273](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L273)

##### LUCIANA

> **LUCIANA**: `"Luciana"`

Luciana - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:278](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L278)

##### MADS

> **MADS**: `"Mads"`

Mads - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:283](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L283)

##### MAGED

> **MAGED**: `"Maged"`

Maged - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:288](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L288)

##### MAJA

> **MAJA**: `"Maja"`

Maja - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:293](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L293)

##### MARISKA

> **MARISKA**: `"Mariska"`

Mariska - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:298](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L298)

##### MARLENE

> **MARLENE**: `"Marlene"`

Marlene - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:303](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L303)

##### MATHIEU

> **MATHIEU**: `"Mathieu"`

Mathieu - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:308](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L308)

##### MATTHEW

> **MATTHEW**: `"Matthew"`

Matthew - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:313](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L313)

##### MAXIM

> **MAXIM**: `"Maxim"`

Maxim - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:318](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L318)

##### MEI\_JIA

> **MEI\_JIA**: `"Mei-Jia"`

Mei-Jia - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:323](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L323)

##### MELINA

> **MELINA**: `"Melina"`

Melina - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:328](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L328)

##### MIA

> **MIA**: `"Mia"`

Mia - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:333](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L333)

##### MIGUEL

> **MIGUEL**: `"Miguel"`

Miguel - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:338](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L338)

##### MIREN

> **MIREN**: `"Miren"`

Miren - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:343](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L343)

##### MIZUKI

> **MIZUKI**: `"Mizuki"`

Mizuki - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:348](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L348)

##### MONTSERRAT

> **MONTSERRAT**: `"Montserrat"`

Montserrat - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:353](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L353)

##### NAJA

> **NAJA**: `"Naja"`

Naja - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:358](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L358)

##### NICOLE

> **NICOLE**: `"Nicole"`

Nicole - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:363](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L363)

##### NIKOS

> **NIKOS**: `"Nikos"`

Nikos - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:368](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L368)

##### NORA

> **NORA**: `"Nora"`

Nora - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:373](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L373)

##### OSKAR

> **OSKAR**: `"Oskar"`

Oskar - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:378](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L378)

##### PENELOPE

> **PENELOPE**: `"Penelope"`

Penelope - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:383](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L383)

##### RAVEENA

> **RAVEENA**: `"Raveena"`

Raveena - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:388](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L388)

##### RICARDO

> **RICARDO**: `"Ricardo"`

Ricardo - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:393](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L393)

##### RUBEN

> **RUBEN**: `"Ruben"`

Ruben - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:398](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L398)

##### RUSSELL

> **RUSSELL**: `"Russell"`

Russell - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:403](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L403)

##### SALLI

> **SALLI**: `"Salli"`

Salli - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:408](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L408)

##### SATU

> **SATU**: `"Satu"`

Satu - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:413](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L413)

##### SEOYEON

> **SEOYEON**: `"Seoyeon"`

Seoyeon - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:418](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L418)

##### SIN\_JI

> **SIN\_JI**: `"Sin-Ji"`

Sin-Ji - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:423](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L423)

##### SORA

> **SORA**: `"Sora"`

Sora - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:428](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L428)

##### TAKUMI

> **TAKUMI**: `"Takumi"`

Takumi - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:433](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L433)

##### TARIK

> **TARIK**: `"Tarik"`

Tarik - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:438](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L438)

##### TATYANA

> **TATYANA**: `"Tatyana"`

Tatyana - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:443](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L443)

##### TESSA

> **TESSA**: `"Tessa"`

Tessa - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:448](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L448)

##### TIAN\_TIAN

> **TIAN\_TIAN**: `"Tian-Tian"`

Tian-Tian - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:453](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L453)

##### VICKI

> **VICKI**: `"Vicki"`

Vicki - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:458](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L458)

##### VITORIA

> **VITORIA**: `"Vitoria"`

Vitoria - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:463](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L463)

##### YELDA

> **YELDA**: `"Yelda"`

Yelda - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:468](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L468)

##### ZEINA

> **ZEINA**: `"Zeina"`

Zeina - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:473](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L473)

##### ZHIYU

> **ZHIYU**: `"Zhiyu"`

Zhiyu - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:478](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L478)

##### ZUZANA

> **ZUZANA**: `"Zuzana"`

Zuzana - Supported Text-to-Speech (TTS) voice.

###### Source

[voice/lib/enums/TTSVoices.ts:483](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/TTSVoices.ts#L483)

***

### WebsocketBitrate

Enum representing different bitrate options for audio in a WebSocket configuration.

#### Enumeration Members

##### RATE\_16000

> **RATE\_16000**: `"audio/l16;rate=16000"`

Audio bitrate at 16000 samples per second.

###### Source

[voice/lib/enums/Endpoint/WebsocketBitrate.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/Endpoint/WebsocketBitrate.ts#L13)

##### RATE\_8000

> **RATE\_8000**: `"audio/l16;rate=8000"`

Audio bitrate at 8000 samples per second.

###### Source

[voice/lib/enums/Endpoint/WebsocketBitrate.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/enums/Endpoint/WebsocketBitrate.ts#L8)

## Classes

### Connect

Represents a Connect action in the Nexmo Call Control Object (NCCO) for making voice calls.

#### Implements

- `ConnectAction`
- `Serializable`

#### Constructors

##### new Connect()

> **new Connect**(`endpoint`, `from`?, `randomFromNumber`?, `eventType`?, `timeout`?, `limit`?, `machineDetection`?, `eventUrl`?, `eventMethod`?, `ringbackTone`?): [`Connect`](README.md#connect-1)

Create a new Connect instance.

###### Parameters

• **endpoint**: [`CallEndpoint`](README.md#callendpoint)

An array of CallEndpoint objects representing the endpoints to connect to in the call.

• **from?**: `string`

The caller's phone number to display as the caller ID.

• **randomFromNumber?**: `boolean`

Set to true to use a random phone number as the caller ID.

• **eventType?**: [`SYNCHRONOUS`](README.md#synchronous)

The event type for call progress events.

• **timeout?**: `number`

The timeout value in seconds.

• **limit?**: `number`

The maximum number of concurrent calls.

• **machineDetection?**: [`MachineDetection`](README.md#machinedetection)

The behavior when voicemail is detected.

• **eventUrl?**: `string`

An array of event URLs.

• **eventMethod?**: `string`

The HTTP method used for event callbacks.

• **ringbackTone?**: `string`

The URL of the ringback tone audio file.

###### Returns

[`Connect`](README.md#connect-1)

###### Source

[voice/lib/classes/NCCO/Connect.ts:104](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L104)

#### Properties

##### action

> **action**: [`CONNECT`](README.md#connect) = `NCCOActions.CONNECT`

The action type, which is always 'connect'.

###### Implementation of

`ConnectAction.action`

###### Source

[voice/lib/classes/NCCO/Connect.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L15)

##### endpoint

> **endpoint**: [`CallEndpoint`](README.md#callendpoint)[]

An array of CallEndpoint objects representing the endpoints to connect to in the call.

###### Param

An array of CallEndpoint objects
representing the endpoints to connect to in the call.

###### Implementation of

`ConnectAction.endpoint`

###### Source

[voice/lib/classes/NCCO/Connect.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L23)

##### eventMethod?

> `optional` **eventMethod**: `string`

The HTTP method used to send event information to the event URL(s).

###### Param

The HTTP method used for event callbacks.

###### Implementation of

`ConnectAction.eventMethod`

###### Source

[voice/lib/classes/NCCO/Connect.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L80)

##### eventType?

> `optional` **eventType**: [`SYNCHRONOUS`](README.md#synchronous)

The event type for call progress events sent to the specified event URL.

###### Param

The event type for call progress events.

###### Implementation of

`ConnectAction.eventType`

###### Source

[voice/lib/classes/NCCO/Connect.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L45)

##### eventUrl?

> `optional` **eventUrl**: `string`[]

An array of event URLs where call progress events are sent to. Multiple URLs can be specified.

###### Param

An array of event URLs.

###### Implementation of

`ConnectAction.eventUrl`

###### Source

[voice/lib/classes/NCCO/Connect.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L73)

##### from?

> `optional` **from**: `string`

The caller's phone number to display as the caller ID.

###### Param

The caller's phone number to display as the caller ID.

###### Implementation of

`ConnectAction.from`

###### Source

[voice/lib/classes/NCCO/Connect.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L30)

##### limit?

> `optional` **limit**: `number`

The maximum number of concurrent calls that can be handled by your application.

###### Param

The maximum number of concurrent calls.

###### Implementation of

`ConnectAction.limit`

###### Source

[voice/lib/classes/NCCO/Connect.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L59)

##### machineDetection?

> `optional` **machineDetection**: [`MachineDetection`](README.md#machinedetection)

Configure the behavior when Vonage detects that the call is answered by voicemail.

###### Param

The behavior when voicemail is detected.

###### Implementation of

`ConnectAction.machineDetection`

###### Source

[voice/lib/classes/NCCO/Connect.ts:66](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L66)

##### randomFromNumber?

> `optional` **randomFromNumber**: `boolean`

Set to true to use a random phone number as the caller ID from the list of
numbers assigned to the current application.

###### Param

Set to true to use a random phone number as the caller ID.

###### Implementation of

`ConnectAction.randomFromNumber`

###### Source

[voice/lib/classes/NCCO/Connect.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L38)

##### ringbackTone?

> `optional` **ringbackTone**: `string`

The URL of a ringback tone to play to the caller while waiting for the call to be answered.

###### Param

The URL of the ringback tone audio file.

###### Implementation of

`ConnectAction.ringbackTone`

###### Source

[voice/lib/classes/NCCO/Connect.ts:87](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L87)

##### timeout?

> `optional` **timeout**: `number`

The time in seconds that Vonage waits for the call to be answered before timing out.

###### Param

The timeout value in seconds.

###### Implementation of

`ConnectAction.timeout`

###### Source

[voice/lib/classes/NCCO/Connect.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L52)

#### Methods

##### serializeToNCCO()

> **serializeToNCCO**(): `ConnectAction`

Serialize the Connect action to a Nexmo Call Control Object (NCCO) format.

###### Returns

`ConnectAction`

- The serialized Connect action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Source

[voice/lib/classes/NCCO/Connect.ts:152](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Connect.ts#L152)

***

### Conversation

Represents a Conversation action in the Nexmo Call Control Object (NCCO) for managing audio conferences.

#### Implements

- [`ConversationAction`](README.md#conversationaction)
- `Serializable`

#### Constructors

##### new Conversation()

> **new Conversation**(`name`, `musicOnHoldUrl`?, `startOnEnter`?, `endOnExit`?, `record`?, `canSpeak`?, `canHear`?, `mute`?): [`Conversation`](README.md#conversation-1)

Create a new Conversation instance.

###### Parameters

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

###### Returns

[`Conversation`](README.md#conversation-1)

###### Source

[voice/lib/classes/NCCO/Conversation.ts:82](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L82)

#### Properties

##### action

> **action**: [`CONVERSATION`](README.md#conversation) = `NCCOActions.CONVERSATION`

The action type, which is always 'conversation'.

###### Implementation of

`ConversationAction.action`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L12)

##### canHear?

> `optional` **canHear**: `string`[]

An array of participant IDs (e.g., phone numbers) who can hear in the conversation.

###### Param

An array of participant IDs who can hear in the conversation.

###### Implementation of

`ConversationAction.canHear`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L61)

##### canSpeak?

> `optional` **canSpeak**: `string`[]

An array of participant IDs (e.g., phone numbers) who can speak in the conversation.

###### Param

An array of participant IDs who can speak in the conversation.

###### Implementation of

`ConversationAction.canSpeak`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L54)

##### endOnExit?

> `optional` **endOnExit**: `boolean`

Set to true to end the conversation when the last participant exits.

###### Param

Set to true to end the conversation on last participant exit.

###### Implementation of

`ConversationAction.endOnExit`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L40)

##### musicOnHoldUrl?

> `optional` **musicOnHoldUrl**: `string`[]

An array of URLs for music to be played while participants are on hold.

###### Param

An array of music on hold URLs.

###### Implementation of

`ConversationAction.musicOnHoldUrl`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L26)

##### mute?

> `optional` **mute**: `boolean`

Set to true to mute all participants in the conversation.

###### Param

Set to true to mute all participants in the conversation.

###### Implementation of

`ConversationAction.mute`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L68)

##### name

> **name**: `string`

The name of the conversation.

###### Param

The name of the conversation.

###### Implementation of

`ConversationAction.name`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L19)

##### record?

> `optional` **record**: `boolean`

Set to true to record the conversation.

###### Param

Set to true to record the conversation.

###### Implementation of

`ConversationAction.record`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L47)

##### startOnEnter?

> `optional` **startOnEnter**: `boolean`

Set to true to start the conversation when a participant enters.

###### Param

Set to true to start the conversation on participant enter.

###### Implementation of

`ConversationAction.startOnEnter`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L33)

#### Methods

##### serializeToNCCO()

> **serializeToNCCO**(): `ConversationAction`

Serialize the Conversation action to a Nexmo Call Control Object (NCCO) format.

###### Returns

`ConversationAction`

- The serialized Conversation action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Source

[voice/lib/classes/NCCO/Conversation.ts:122](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Conversation.ts#L122)

***

### Input

Represents an Input action in the Nexmo Call Control Object (NCCO) for gathering user input.

#### Implements

- `InputAction`
- `Serializable`

#### Constructors

##### new Input()

> **new Input**(`dtmf`?, `speech`?, `eventUrl`?, `eventMethod`?): [`Input`](README.md#input-1)

Create a new Input instance.

###### Parameters

• **dtmf?**: `DTMFSettings`

DTMF input settings.

• **speech?**: `SpeechSettings`

Speech input settings.

• **eventUrl?**: `string`

URL to send events to asynchronously.

• **eventMethod?**: `string`

The HTTP method used to send events.

###### Returns

[`Input`](README.md#input-1)

###### Source

[voice/lib/classes/NCCO/Input.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Input.ts#L49)

#### Properties

##### action

> **action**: [`INPUT`](README.md#input) = `NCCOActions.INPUT`

The action type, which is always 'input'.

###### Implementation of

`InputAction.action`

###### Source

[voice/lib/classes/NCCO/Input.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Input.ts#L14)

##### dtmf?

> `optional` **dtmf**: `DTMFSettings`

DTMF input settings.

###### Implementation of

`InputAction.dtmf`

###### Source

[voice/lib/classes/NCCO/Input.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Input.ts#L24)

##### eventMethod?

> `optional` **eventMethod**: `string`

The HTTP method used to send events (e.g., 'POST' or 'GET').

###### Implementation of

`InputAction.eventMethod`

###### Source

[voice/lib/classes/NCCO/Input.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Input.ts#L39)

##### eventUrl?

> `optional` **eventUrl**: `string`[] = `[]`

An array of URLs to send events to asynchronously.

###### Implementation of

`InputAction.eventUrl`

###### Source

[voice/lib/classes/NCCO/Input.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Input.ts#L34)

##### speech?

> `optional` **speech**: `SpeechSettings`

Speech input settings.

###### Implementation of

`InputAction.speech`

###### Source

[voice/lib/classes/NCCO/Input.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Input.ts#L29)

##### type

> **type**: `string`[] = `[]`

An array of input types ('dtmf' and/or 'speech').

###### Implementation of

`InputAction.type`

###### Source

[voice/lib/classes/NCCO/Input.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Input.ts#L19)

#### Methods

##### serializeToNCCO()

> **serializeToNCCO**(): `InputAction`

Serialize the Input action to a Nexmo Call Control Object (NCCO) format.

###### Returns

`InputAction`

- The serialized Input action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Source

[voice/lib/classes/NCCO/Input.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Input.ts#L85)

***

### NCCOBuilder

A builder class for creating Nexmo Call Control Objects (NCCOs).

#### Constructors

##### new NCCOBuilder()

> **new NCCOBuilder**(): [`NCCOBuilder`](README.md#nccobuilder)

###### Returns

[`NCCOBuilder`](README.md#nccobuilder)

#### Properties

##### actions

> `protected` **actions**: [`NCCOAction`](README.md#nccoaction)[] = `[]`

###### Source

[voice/lib/classes/NCCO/NCCOBuilder.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/NCCOBuilder.ts#L8)

#### Methods

##### addAction()

> **addAction**(`action`): [`NCCOBuilder`](README.md#nccobuilder)

Add an action to the NCCO builder.

###### Parameters

• **action**: [`NCCOAction`](README.md#nccoaction)

The action to add to the NCCO.

###### Returns

[`NCCOBuilder`](README.md#nccobuilder)

- The NCCO builder instance (for method chaining).

###### Source

[voice/lib/classes/NCCO/NCCOBuilder.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/NCCOBuilder.ts#L16)

##### build()

> **build**(): [`NCCOAction`](README.md#nccoaction)[]

Build the NCCO by serializing the added actions.

###### Returns

[`NCCOAction`](README.md#nccoaction)[]

- The built NCCO, which is an array of actions.

###### Source

[voice/lib/classes/NCCO/NCCOBuilder.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/NCCOBuilder.ts#L31)

***

### Notify

Represents a Notify action in an NCCO.

#### Implements

- `NotifyAction`
- `Serializable`

#### Constructors

##### new Notify()

> **new Notify**(`payload`, `eventUrl`, `eventMethod`?): [`Notify`](README.md#notify-1)

Creates a new Notify action.

###### Parameters

• **payload**

The payload data to send with the notification.

• **eventUrl**: `string`

The URL where the notification events will be sent.

• **eventMethod?**: `string`

The HTTP method for sending notification events (e.g., "POST").

###### Returns

[`Notify`](README.md#notify-1)

###### Source

[voice/lib/classes/NCCO/Notify.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Notify.ts#L23)

#### Properties

##### action

> **action**: [`NOTIFY`](README.md#notify) = `NCCOActions.NOTIFY`

###### Implementation of

`NotifyAction.action`

###### Source

[voice/lib/classes/NCCO/Notify.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Notify.ts#L9)

##### eventMethod?

> `optional` **eventMethod**: `string`

###### Implementation of

`NotifyAction.eventMethod`

###### Source

[voice/lib/classes/NCCO/Notify.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Notify.ts#L14)

##### eventUrl

> **eventUrl**: `string`[]

###### Implementation of

`NotifyAction.eventUrl`

###### Source

[voice/lib/classes/NCCO/Notify.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Notify.ts#L13)

##### payload

> **payload**: `object`

###### Index signature

 \[`key`: `string`\]: `string`

###### Implementation of

`NotifyAction.payload`

###### Source

[voice/lib/classes/NCCO/Notify.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Notify.ts#L10)

#### Methods

##### serializeToNCCO()

> **serializeToNCCO**(): `NotifyAction`

Serialize the Notify action to an NCCO-compatible format.

###### Returns

`NotifyAction`

- The serialized Notify action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Source

[voice/lib/classes/NCCO/Notify.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Notify.ts#L41)

***

### ~~OutboundCallWithAnswerURL~~

Represents an outbound call with an answer URL.

#### Deprecated

This class is deprecated. Please update to use the CallWithAnswerURL type

#### Extends

- `OutboundCall`

#### Constructors

##### new OutboundCallWithAnswerURL()

> **new OutboundCallWithAnswerURL**(`answerUrl`, `to`, `from`?): [`OutboundCallWithAnswerURL`](README.md#outboundcallwithanswerurl)

Creates a new outbound call with an answer URL.

###### Parameters

• **answerUrl**: `string`

The answer URL for the call.

• **to**: [`CallEndpoint`](README.md#callendpoint)

The call endpoint to which the outbound call will be made.

• **from?**: [`PhoneEndpoint`](README.md#phoneendpoint)

The phone endpoint object representing the caller's information.

###### Returns

[`OutboundCallWithAnswerURL`](README.md#outboundcallwithanswerurl)

###### Overrides

`OutboundCall.constructor`

###### Source

[voice/lib/classes/OutboundCallWithAnswerURL.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCallWithAnswerURL.ts#L38)

#### Properties

##### ~~answerUrl~~

> **answerUrl**: `string`[]

The list of answer URLs.

###### Deprecated

Use `answer_url` instead.

###### Source

[voice/lib/classes/OutboundCallWithAnswerURL.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCallWithAnswerURL.ts#L29)

##### ~~answer\_url~~

> **answer\_url**: `string`[]

The list of answer URLs.

###### Source

[voice/lib/classes/OutboundCallWithAnswerURL.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCallWithAnswerURL.ts#L22)

##### ~~eventMethod?~~

> `optional` **eventMethod**: [`HttpMethod`](README.md#httpmethod)

The HTTP method to use for event notifications (optional).

###### Inherited from

`OutboundCall.eventMethod`

###### Source

[voice/lib/classes/OutboundCall.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L39)

##### ~~eventUrl?~~

> `optional` **eventUrl**: `string`[]

The list of event URLs (optional).

###### Inherited from

`OutboundCall.eventUrl`

###### Source

[voice/lib/classes/OutboundCall.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L34)

##### ~~from?~~

> `optional` **from**: [`PhoneEndpoint`](README.md#phoneendpoint)

The phone endpoint object representing the caller's information.

###### Inherited from

`OutboundCall.from`

###### Source

[voice/lib/classes/OutboundCall.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L24)

##### ~~lengthTimer?~~

> `optional` **lengthTimer**: `number`

The length timer for the call (optional).

###### Inherited from

`OutboundCall.lengthTimer`

###### Source

[voice/lib/classes/OutboundCall.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L49)

##### ~~machineDetection?~~

> `optional` **machineDetection**: [`MachineDetectionBehavior`](README.md#machinedetectionbehavior)

The machine detection behavior (optional).

###### Inherited from

`OutboundCall.machineDetection`

###### Source

[voice/lib/classes/OutboundCall.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L44)

##### ~~randomFromNumber?~~

> `optional` **randomFromNumber**: `boolean`

Indicates whether to use a random from number (optional).

###### Inherited from

`OutboundCall.randomFromNumber`

###### Source

[voice/lib/classes/OutboundCall.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L29)

##### ~~ringingTimer?~~

> `optional` **ringingTimer**: `number`

The ringing timer for the call (optional).

###### Inherited from

`OutboundCall.ringingTimer`

###### Source

[voice/lib/classes/OutboundCall.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L54)

##### ~~to~~

> **to**: [`CallEndpoint`](README.md#callendpoint)[]

The list of call endpoints to which the outbound call will be made.

###### Inherited from

`OutboundCall.to`

###### Source

[voice/lib/classes/OutboundCall.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L19)

***

### ~~OutboundCallWithNCCO~~

Represents an outbound call with NCCO (Nexmo Call Control Object).

#### Deprecated

This class is deprecated. Please update to use the CallWithNCCO type

#### Extends

- `OutboundCall`

#### Constructors

##### new OutboundCallWithNCCO()

> **new OutboundCallWithNCCO**(`ncco`, `to`, `from`?): [`OutboundCallWithNCCO`](README.md#outboundcallwithncco)

Creates a new outbound call with NCCO.

###### Parameters

• **ncco**: [`NCCOAction`](README.md#nccoaction)[]

The NCCO actions for the call.

• **to**: [`CallEndpoint`](README.md#callendpoint)

The call endpoint to which the outbound call will be made.

• **from?**: [`PhoneEndpoint`](README.md#phoneendpoint)

The phone endpoint object representing the caller's information.

###### Returns

[`OutboundCallWithNCCO`](README.md#outboundcallwithncco)

###### Overrides

`OutboundCall.constructor`

###### Source

[voice/lib/classes/OutboundCallWithNCCO.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCallWithNCCO.ts#L30)

#### Properties

##### ~~eventMethod?~~

> `optional` **eventMethod**: [`HttpMethod`](README.md#httpmethod)

The HTTP method to use for event notifications (optional).

###### Inherited from

`OutboundCall.eventMethod`

###### Source

[voice/lib/classes/OutboundCall.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L39)

##### ~~eventUrl?~~

> `optional` **eventUrl**: `string`[]

The list of event URLs (optional).

###### Inherited from

`OutboundCall.eventUrl`

###### Source

[voice/lib/classes/OutboundCall.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L34)

##### ~~from?~~

> `optional` **from**: [`PhoneEndpoint`](README.md#phoneendpoint)

The phone endpoint object representing the caller's information.

###### Inherited from

`OutboundCall.from`

###### Source

[voice/lib/classes/OutboundCall.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L24)

##### ~~lengthTimer?~~

> `optional` **lengthTimer**: `number`

The length timer for the call (optional).

###### Inherited from

`OutboundCall.lengthTimer`

###### Source

[voice/lib/classes/OutboundCall.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L49)

##### ~~machineDetection?~~

> `optional` **machineDetection**: [`MachineDetectionBehavior`](README.md#machinedetectionbehavior)

The machine detection behavior (optional).

###### Inherited from

`OutboundCall.machineDetection`

###### Source

[voice/lib/classes/OutboundCall.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L44)

##### ~~ncco~~

> **ncco**: [`NCCOAction`](README.md#nccoaction)[]

The list of NCCO actions.

###### Source

[voice/lib/classes/OutboundCallWithNCCO.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCallWithNCCO.ts#L21)

##### ~~randomFromNumber?~~

> `optional` **randomFromNumber**: `boolean`

Indicates whether to use a random from number (optional).

###### Inherited from

`OutboundCall.randomFromNumber`

###### Source

[voice/lib/classes/OutboundCall.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L29)

##### ~~ringingTimer?~~

> `optional` **ringingTimer**: `number`

The ringing timer for the call (optional).

###### Inherited from

`OutboundCall.ringingTimer`

###### Source

[voice/lib/classes/OutboundCall.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L54)

##### ~~to~~

> **to**: [`CallEndpoint`](README.md#callendpoint)[]

The list of call endpoints to which the outbound call will be made.

###### Inherited from

`OutboundCall.to`

###### Source

[voice/lib/classes/OutboundCall.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/OutboundCall.ts#L19)

***

### Record

Represents a Record action in an NCCO.

#### Implements

- `RecordAction`

#### Constructors

##### new Record()

> **new Record**(`format`?, `split`?, `channels`?, `endOnSilence`?, `endOnKey`?, `timeout`?, `beepStart`?, `eventUrl`?, `eventMethod`?): [`Record`](README.md#record-2)

Creates a new Record action.

###### Parameters

• **format?**: [`RecordingFormat`](README.md#recordingformat)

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

###### Returns

[`Record`](README.md#record-2)

###### Source

[voice/lib/classes/NCCO/Record.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L72)

#### Properties

##### action

> **action**: [`RECORD`](README.md#record) = `NCCOActions.RECORD`

The action type for the Record action.

###### Implementation of

`RecordAction.action`

###### Source

[voice/lib/classes/NCCO/Record.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L12)

##### beepStart?

> `optional` **beepStart**: `boolean`

Whether to play a beep before recording starts.

###### Implementation of

`RecordAction.beepStart`

###### Source

[voice/lib/classes/NCCO/Record.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L47)

##### eventMethod?

> `optional` **eventMethod**: `string`

The HTTP method for sending recording events (e.g., "POST").

###### Implementation of

`RecordAction.eventMethod`

###### Source

[voice/lib/classes/NCCO/Record.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L57)

##### eventUrl?

> `optional` **eventUrl**: `string`[]

The URL where recording events will be sent.

###### Implementation of

`RecordAction.eventUrl`

###### Source

[voice/lib/classes/NCCO/Record.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L52)

##### format?

> `optional` **format**: [`RecordingFormat`](README.md#recordingformat)

The recording format (e.g., "mp3", "wav").

###### Implementation of

`RecordAction.format`

###### Source

[voice/lib/classes/NCCO/Record.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L17)

##### wrappedChannels?

> `protected` `optional` **wrappedChannels**: `number`

The number of audio channels (1 to 32).

###### Source

[voice/lib/classes/NCCO/Record.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L27)

##### wrappedEndOnKey?

> `protected` `optional` **wrappedEndOnKey**: `string`

The DTMF key that ends the recording (e.g., "0", "*", "#").

###### Source

[voice/lib/classes/NCCO/Record.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L37)

##### wrappedEndOnSilence?

> `protected` `optional` **wrappedEndOnSilence**: `number`

The duration of silence (in seconds) to end the recording (3 to 10 seconds).

###### Source

[voice/lib/classes/NCCO/Record.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L32)

##### wrappedSplit?

> `protected` `optional` **wrappedSplit**: `string`

The split type for recording (always "conversation").

###### Source

[voice/lib/classes/NCCO/Record.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L22)

##### wrappedTimeOut?

> `protected` `optional` **wrappedTimeOut**: `number`

The maximum recording duration in seconds (3 to 7200 seconds).

###### Source

[voice/lib/classes/NCCO/Record.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L42)

#### Accessors

##### channels

> `get` **channels**(): `undefined` \| `number`

Getter for the number of audio channels.

> `set` **channels**(`channels`): `void`

Setter for the number of audio channels.

###### Throws

- If the channel value is invalid or split is not set to "conversation."

###### Parameters

• **channels**: `number`

The number of audio channels (1 to 32).

###### Returns

`undefined` \| `number`

- The current number of audio channels.

###### Source

[voice/lib/classes/NCCO/Record.ts:117](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L117)

##### endOnKey

> `get` **endOnKey**(): `undefined` \| `string`

Getter for the character that signals the end of recording.

> `set` **endOnKey**(`character`): `void`

Setter for the DTMF key that ends the recording.

###### Throws

- If the character is not a valid DTMF key.

###### Parameters

• **character**: `string`

The DTMF key that ends the recording (e.g., "0", "*", "#").

###### Returns

`undefined` \| `string`

- The character that signals the end of recording.

###### Source

[voice/lib/classes/NCCO/Record.ts:146](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L146)

##### endOnSilence

> `get` **endOnSilence**(): `undefined` \| `number`

Getter for the duration of silence (in seconds) that signals the end of recording.

> `set` **endOnSilence**(`numSeconds`): `void`

Setter for the duration of silence to end the recording.

###### Throws

- If the duration value is out of the valid range.

###### Parameters

• **numSeconds**: `number`

The duration of silence in seconds (3 to 10 seconds).

###### Returns

`undefined` \| `number`

- The duration of silence (in seconds) that signals the end of recording.

###### Source

[voice/lib/classes/NCCO/Record.ts:170](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L170)

##### split

> `get` **split**(): `"conversation"`

Getter for the recording split type.

> `set` **split**(`splitType`): `void`

Setter for the recording split type.

###### Throws

- Throws an error if the splitType is not 'conversation'.

###### Parameters

• **splitType**: `string`

The recording split type. Must be set to 'conversation'.

###### Returns

`"conversation"`

- The recording split type, which is always 'conversation'.

###### Source

[voice/lib/classes/NCCO/Record.ts:195](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L195)

##### timeout

> `get` **timeout**(): `undefined` \| `number`

Getter for the recording timeout duration in seconds.

> `set` **timeout**(`seconds`): `void`

Setter for the recording timeout.

###### Throws

- If the timeout value is out of the valid range.

###### Parameters

• **seconds**: `number`

The maximum recording duration in seconds (3 to 7200 seconds).

###### Returns

`undefined` \| `number`

- The recording timeout duration in seconds.

###### Source

[voice/lib/classes/NCCO/Record.ts:218](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L218)

#### Methods

##### serializeToNCCO()

> **serializeToNCCO**(): `RecordAction`

Serializes the Record action to NCCO format.

###### Returns

`RecordAction`

- The serialized Record action.

###### Source

[voice/lib/classes/NCCO/Record.ts:243](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Record.ts#L243)

***

### Stream

Represents a Stream action in a Nexmo Call Control Object (NCCO).

This action allows streaming audio into the call.

#### Implements

- [`StreamAction`](README.md#streamaction)
- `Serializable`

#### Constructors

##### new Stream()

> **new Stream**(`streamUrl`, `level`?, `bargeIn`?, `loop`?): [`Stream`](README.md#stream-1)

Creates a new Stream action.

###### Parameters

• **streamUrl**: `string`

The URL of the audio stream.

• **level?**: `number`

The audio level at which to play the stream (optional).

• **bargeIn?**: `boolean`

Indicates whether the stream should allow barge-in (optional).

• **loop?**: `number`

The number of times to loop the audio (optional).

###### Returns

[`Stream`](README.md#stream-1)

###### Source

[voice/lib/classes/NCCO/Stream.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Stream.ts#L44)

#### Properties

##### action

> **action**: [`STREAM`](README.md#stream) = `NCCOActions.STREAM`

The action type for this NCCO action.

###### Implementation of

`StreamAction.action`

###### Source

[voice/lib/classes/NCCO/Stream.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Stream.ts#L14)

##### bargeIn?

> `optional` **bargeIn**: `boolean`

Indicates whether the stream should allow barge-in (optional).

###### Implementation of

`StreamAction.bargeIn`

###### Source

[voice/lib/classes/NCCO/Stream.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Stream.ts#L29)

##### level?

> `optional` **level**: `number`

The audio level at which to play the stream (optional).

###### Implementation of

`StreamAction.level`

###### Source

[voice/lib/classes/NCCO/Stream.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Stream.ts#L24)

##### loop?

> `optional` **loop**: `number`

The number of times to loop the audio (optional).

###### Implementation of

`StreamAction.loop`

###### Source

[voice/lib/classes/NCCO/Stream.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Stream.ts#L34)

##### streamUrl

> **streamUrl**: `string`[]

An array of stream URLs to play audio from.

###### Implementation of

`StreamAction.streamUrl`

###### Source

[voice/lib/classes/NCCO/Stream.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Stream.ts#L19)

#### Methods

##### serializeToNCCO()

> **serializeToNCCO**(): `StreamAction`

Serializes the Stream action to a Nexmo Call Control Object (NCCO).

###### Returns

`StreamAction`

- The serialized Stream action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Source

[voice/lib/classes/NCCO/Stream.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Stream.ts#L68)

***

### Talk

Represents a Talk action in a Nexmo Call Control Object (NCCO).

This action allows the text-to-speech (TTS) synthesis of spoken words in the call.

#### Implements

- `TalkAction`
- `Serializable`

#### Constructors

##### new Talk()

> **new Talk**(`text`, `bargeIn`?, `loop`?, `level`?, `language`?, `style`?, `premium`?): [`Talk`](README.md#talk-1)

Creates a new Talk action.

###### Parameters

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

###### Returns

[`Talk`](README.md#talk-1)

###### Source

[voice/lib/classes/NCCO/Talk.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L62)

#### Properties

##### action

> **action**: [`TALK`](README.md#talk) = `NCCOActions.TALK`

The action type for this NCCO action.

###### Implementation of

`TalkAction.action`

###### Source

[voice/lib/classes/NCCO/Talk.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L14)

##### bargeIn?

> `optional` **bargeIn**: `boolean`

Indicates whether the talk action allows barge-in (optional).

###### Implementation of

`TalkAction.bargeIn`

###### Source

[voice/lib/classes/NCCO/Talk.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L24)

##### language?

> `optional` **language**: `string`

The language for the text-to-speech synthesis (optional).

###### Implementation of

`TalkAction.language`

###### Source

[voice/lib/classes/NCCO/Talk.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L39)

##### level?

> `optional` **level**: `string`

The audio level at which to play the speech (optional).

###### Implementation of

`TalkAction.level`

###### Source

[voice/lib/classes/NCCO/Talk.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L34)

##### loop?

> `optional` **loop**: `number`

The number of times to loop the speech (optional).

###### Implementation of

`TalkAction.loop`

###### Source

[voice/lib/classes/NCCO/Talk.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L29)

##### premium?

> `optional` **premium**: `boolean`

Indicates whether to use premium text-to-speech (optional).

###### Implementation of

`TalkAction.premium`

###### Source

[voice/lib/classes/NCCO/Talk.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L49)

##### style?

> `optional` **style**: `string`

The speech style (optional).

###### Implementation of

`TalkAction.style`

###### Source

[voice/lib/classes/NCCO/Talk.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L44)

##### text

> **text**: `string`

The text to be spoken during the call.

###### Implementation of

`TalkAction.text`

###### Source

[voice/lib/classes/NCCO/Talk.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L19)

#### Methods

##### serializeToNCCO()

> **serializeToNCCO**(): `TalkAction`

Serializes the Talk action to a Nexmo Call Control Object (NCCO).

###### Returns

`TalkAction`

- The serialized Talk action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Source

[voice/lib/classes/NCCO/Talk.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/classes/NCCO/Talk.ts#L98)

***

### Voice

A Clint to make calls to the Vonage Voice API.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Examples

Create a standalone Voice client

```ts
import { Voice } from '@vonage/voice';

const voiceClient = new Voice({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Voice client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const voiceClient = vonage.voice;
```

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Voice()

> **new Voice**(`credentials`, `options`?): [`Voice`](README.md#voice)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Voice`](README.md#voice)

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

> `protected` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[voice/lib/voice.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L73)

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

##### callAction()

> `protected` **callAction**(`uuid`, `action`, `destination`?): `Promise`\<`void`\>

Send a call action to a specific call identified by its UUID.

###### Parameters

• **uuid**: `string`

The UUID of the call to which the action should be applied.

• **action**: `string`

The action to perform on the call (e.g., 'hangup', 'mute', 'unmute').

• **destination?**: `NCCODestination`

The destination details for transfer actions.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call action has been successfully executed.

###### Example

```ts
await voiceClient.callAction(CALL_UUID, 'mute');
```

###### Source

[voice/lib/voice.ts:581](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L581)

##### createOutboundCall()

> **createOutboundCall**(`call`): `Promise`\<[`CallResult`](README.md#callresult)\>

Initiates an outbound call with the specified configuration.

###### Parameters

• **call**: [`OutboundCall`](README.md#outboundcall)

The configuration for the outbound call.

###### Returns

`Promise`\<[`CallResult`](README.md#callresult)\>

A promise that resolves to the result of the outbound call initiation.

###### Examples

Create a call with answer NCCO
```ts
const call = await voiceClient.createOutboundCall({
  to: [{
    type: 'phone',
    number: TO_NUMBER
  }],
  asnwer_url: ['https://example.com/answer'],
});

console.log(call.uuid);

```

Create a call with answer URL
```ts
const call = await voiceClient.createOutboundCall({
  to: [{
    type: 'phone',
    number: TO_NUMBER
  }],
  ncco: [{
    action: 'talk',
    text: 'This is a text to speech call from Vonage'
  }]
});

console.log(call.uuid);
```

###### Source

[voice/lib/voice.ts:239](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L239)

##### downloadRecording()

> **downloadRecording**(`file`, `path`): `Promise`\<`void`\>

Download the recording of a call to the specified file path.

###### Parameters

• **file**: `string`

The name of the recording file to download.

• **path**: `string`

The local file path where the recording will be saved.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the recording has been successfully downloaded.

###### Example

```ts
await voiceClient.downloadRecording(RECORDING_UUID, './recording.mp3');
```

###### Source

[voice/lib/voice.ts:540](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L540)

##### downloadTranscription()

> **downloadTranscription**(`file`, `path`): `Promise`\<`void`\>

Download the transcription of a call to the specified file path.

###### Parameters

• **file**: `string`

The name of the transcription file to download.

• **path**: `string`

The local file path where the transcription will be saved.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the transcription has been successfully downloaded.

###### Example

```ts
await voiceClient.downloadTranscription(TRANSCRIPTION_UUID, './transcription.txt');
```

###### Source

[voice/lib/voice.ts:560](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L560)

##### earmuffCall()

> **earmuffCall**(`uuid`): `Promise`\<`void`\>

Places a call on earmuff, muting the audio for all participants except the user.

###### Parameters

• **uuid**: `string`

The UUID of the call to earmuff.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully earmuffed.

###### Example

```ts
await voiceClient.earmuffCall(CALL_UUID);
```

###### Source

[voice/lib/voice.ts:509](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L509)

##### getAllCalls()

> **getAllCalls**(`params`): `AsyncGenerator`\<[`CallDetail`](README.md#calldetail), `void` & [`CommonCallFields`](README.md#commoncallfields) & [`BasicCallDetail`](README.md#basiccalldetail) & `object`, `undefined`\>

Retrieves details of all calls using pagination.

###### Parameters

• **params**: [`GetCallDetailsParameters`](README.md#getcalldetailsparameters)= `{}`

Optional parameters for filtering and pagination.

###### Returns

`AsyncGenerator`\<[`CallDetail`](README.md#calldetail), `void` & [`CommonCallFields`](README.md#commoncallfields) & [`BasicCallDetail`](README.md#basiccalldetail) & `object`, `undefined`\>

An async generator that yields call details or void when there are no more results.

###### Example

```ts
for await (const call of voiceClient.getAllCalls()) {
  console.log(call.startTime);
}
```

###### Source

[voice/lib/voice.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L88)

##### getCall()

> **getCall**(`uuid`): `Promise`\<[`CallDetail`](README.md#calldetail)\>

Retrieves detailed information about a specific call using its UUID.

###### Parameters

• **uuid**: `string`

The UUID of the call to retrieve details for.

###### Returns

`Promise`\<[`CallDetail`](README.md#calldetail)\>

A promise that resolves to detailed information about the call.

###### Example

```ts
const call = await voiceClient.getCall('CALL_UUID');
console.log(call.startTime);
```

###### Source

[voice/lib/voice.ts:195](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L195)

##### getCallsPage()

> **getCallsPage**(`params`): `Promise`\<[`CallPageResponse`](README.md#callpageresponse)\>

Retrieves a page of call details based on the specified parameters.

###### Parameters

• **params**: [`GetCallDetailsParameters`](README.md#getcalldetailsparameters)

Optional parameters for filtering and pagination.

###### Returns

`Promise`\<[`CallPageResponse`](README.md#callpageresponse)\>

A promise that resolves to a page of call details.

###### Examples

```ts
const page = await voiceClient.getCallsPage();
for (const call of page._embedded.calls) {
  console.log(call.startTime);
}
```

Get the next page of call details
```ts
const page = await voiceClient.getCallsPage({
  pageSize: 4,
  recordIndex: 10,
});
for (const call of page._embedded.calls) {
  console.log(call.startTime);
}
```

Get all started calls
```ts
import { CallStatus } from '@vonage/voice';

const page = await voiceClient.getCallsPage({
  pageSize: 4,
  recordIndex: 10,
  status: CallStatus.STARTED,
});
for (const call of page._embedded.calls) {
  console.log(call.startTime);
}
```

###### Source

[voice/lib/voice.ts:147](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L147)

##### hangupCall()

> **hangupCall**(`uuid`): `Promise`\<`void`\>

Hang up an active call.

###### Parameters

• **uuid**: `string`

The UUID of the call to hang up.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully hung up.

###### Example

```ts
await voiceClient.hangupCall(CALL_UUID);
```

###### Source

[voice/lib/voice.ts:464](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L464)

##### muteCall()

> **muteCall**(`uuid`): `Promise`\<`void`\>

Mute an active call.

###### Parameters

• **uuid**: `string`

The UUID of the call to mute.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully muted.

###### Example

```ts
await voiceClient.muteCall(CALL_UUID);
```

###### Source

[voice/lib/voice.ts:479](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L479)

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

##### playDTMF()

> **playDTMF**(`uuid`, `digits`): `Promise`\<[`CallUpdateResult`](README.md#callupdateresult)\>

Plays DTMF (Dual-Tone Multi-Frequency) tones on an active call.

###### Parameters

• **uuid**: `string`

The UUID of the call on which to play DTMF tones.

• **digits**: `string`

The DTMF tones to play.

###### Returns

`Promise`\<[`CallUpdateResult`](README.md#callupdateresult)\>

A promise that resolves to the result of playing DTMF tones on the call.

###### Example

```ts
const result = await voiceClient.playDTMF('CALL_UUID', '1234');
console.log(result.status);
```

###### Source

[voice/lib/voice.ts:272](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L272)

##### playTTS()

> **playTTS**(`uuid`, `action`): `Promise`\<[`CallUpdateResult`](README.md#callupdateresult)\>

Plays text-to-speech (TTS) audio on an active call.

###### Parameters

• **uuid**: `string`

The UUID of the call on which to play TTS audio.

• **action**: `TalkAction`

The TTS action configuration.

###### Returns

`Promise`\<[`CallUpdateResult`](README.md#callupdateresult)\>

A promise that resolves to the result of playing TTS audio on the call.

###### Example

```ts
const result = await voiceClient.playTTS(
  CALL_UUID,
  {
    text: 'This is a text to speech call from Vonage',
  },
);

console.log(result.status);
```

###### Source

[voice/lib/voice.ts:303](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L303)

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

##### search()

> **search**(`filter`?): `Promise`\<[`CallPageResponse`](README.md#callpageresponse)\>

Searches for call details based on the provided filter.

###### Parameters

• **filter?**: [`GetCallDetailsParameters`](README.md#getcalldetailsparameters)

Optional filter criteria to narrow down the search.

###### Returns

`Promise`\<[`CallPageResponse`](README.md#callpageresponse)\>

A promise that resolves to a page of call details matching the filter.

###### Example

```ts
const page = await voiceClient.search({
  pageSize: 4,
});

for (const call of page._embedded.calls) {
  console.log(call.startTime);
  console.log(call.status);
  console.log(call.direction);
  console.log(call.duration);
};
```

###### Source

[voice/lib/voice.ts:179](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L179)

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

##### stopStreamAudio()

> **stopStreamAudio**(`uuid`): `Promise`\<[`CallUpdateResult`](README.md#callupdateresult)\>

Stop streaming audio to an active call.

###### Parameters

• **uuid**: `string`

The UUID of the call from which to stop streaming audio.

###### Returns

`Promise`\<[`CallUpdateResult`](README.md#callupdateresult)\>

A promise that resolves to the result of stopping audio streaming to the call.

###### Example

```ts
const result = await voiceClient.stopStreamAudio(CALL_UUID);
console.log(result.message);
```

###### Source

[voice/lib/voice.ts:396](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L396)

##### stopTTS()

> **stopTTS**(`uuid`): `Promise`\<[`CallUpdateResult`](README.md#callupdateresult)\>

Stops any ongoing text-to-speech (TTS) audio playback on an active call.

###### Parameters

• **uuid**: `string`

The UUID of the call on which to stop TTS audio playback.

###### Returns

`Promise`\<[`CallUpdateResult`](README.md#callupdateresult)\>

A promise that resolves to the result of stopping TTS audio playback on the call.

###### Example

```ts
const result = await voiceClient.stopTTS(CALL_UUID);
console.log(result.status);
```

###### Source

[voice/lib/voice.ts:336](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L336)

##### streamAudio()

> **streamAudio**(`uuid`, `url`, `loop`?, `volumeLevel`?): `Promise`\<[`UpdateCallResponse`](README.md#updatecallresponse)\>

Stream audio to an active call, allowing you to play audio files or live audio streams.

###### Parameters

• **uuid**: `string`

The UUID of the call to which to stream audio.

• **url**: `string`

The URL of the audio stream to play.

• **loop?**: `number`= `1`

The number of times to loop the audio stream (default is 1).

• **volumeLevel?**: `number`= `0.0`

The volume level of the audio stream (0.0 to 1.0, default is 0.0).

###### Returns

`Promise`\<[`UpdateCallResponse`](README.md#updatecallresponse)\>

A promise that resolves to the result of streaming audio to the call.

###### Example

```ts
const result = await voiceClient.streamAudio(CALL_UUID, 'https://example.com/audio.mp3');
console.log(result.message);
```

###### Source

[voice/lib/voice.ts:363](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L363)

##### transferCallWithNCCO()

> **transferCallWithNCCO**(`uuid`, `ncco`): `Promise`\<`void`\>

Transfer an active call to a new destination using a Nexmo Call Control Object (NCCO).

###### Parameters

• **uuid**: `string`

The UUID of the call to transfer.

• **ncco**: [`NCCOAction`](README.md#nccoaction)[]

The NCCO actions defining the transfer destination.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully transferred.

###### Example

```ts
await voiceClient.transferCallWithNCCO(
  CALL_UUID,
  [{
    action: 'talk',
    text: 'You will now be transferred to a new destination''
  }],
)
```

###### Source

[voice/lib/voice.ts:425](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L425)

##### transferCallWithURL()

> **transferCallWithURL**(`uuid`, `url`): `Promise`\<`void`\>

Transfer an active call to a new destination using a URL.

###### Parameters

• **uuid**: `string`

The UUID of the call to transfer.

• **url**: `string`

The URL of the transfer destination.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully transferred.

###### Example

```ts
await voiceClient.transferCallWithURL(
  CALL_UUID,
  'https://example.com/transfer',
);
```

###### Source

[voice/lib/voice.ts:447](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L447)

##### unearmuffCall()

> **unearmuffCall**(`uuid`): `Promise`\<`void`\>

Remove an earmuff from a call, allowing all participants to hear each other again.

###### Parameters

• **uuid**: `string`

The UUID of the call to unearmuff.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully unearmuffed.

###### Example

```ts
await voiceClient.unearmuffCall(CALL_UUID);
```

###### Source

[voice/lib/voice.ts:524](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L524)

##### unmuteCall()

> **unmuteCall**(`uuid`): `Promise`\<`void`\>

Unmute a muted call, allowing audio to be transmitted again.

###### Parameters

• **uuid**: `string`

The UUID of the call to unmute.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully unmuted.

###### Example

```ts
await voiceClient.unmuteCall(CALL_UUID);
```

###### Source

[voice/lib/voice.ts:494](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/voice.ts#L494)

## Interfaces

### NCCOTransfer

Represents a Nexmo Call Control Object (NCCO) transfer action.

#### Properties

##### action

> **action**: `string`

The action type, which is 'transfer'.

###### Source

[voice/lib/interfaces/NCCO/Transfer.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/Transfer.ts#L10)

##### destination

> **destination**: `object`

The destination of the transfer, including the type and NCCO actions.

###### ncco

> **ncco**: [`NCCOAction`](README.md#nccoaction)[]

The NCCO actions to be executed at the destination.

###### type

> **type**: `string`

The type of destination, which is 'ncco'.

###### Source

[voice/lib/interfaces/NCCO/Transfer.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/Transfer.ts#L15)

***

### URLTransfer

Represents a Nexmo Call Control Object (NCCO) URL transfer action.

#### Properties

##### action

> **action**: `string`

The action type, which is 'transfer'.

###### Source

[voice/lib/interfaces/NCCO/Transfer.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/Transfer.ts#L35)

##### destination

> **destination**: `object`

The destination of the transfer, including the type and URL.

###### type

> **type**: `string`

The type of destination, which is 'url'.

###### url

> **url**: `string`[]

The URL to which the call will be transferred.

###### Source

[voice/lib/interfaces/NCCO/Transfer.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/Transfer.ts#L40)

## Type Aliases

### Action

> **Action**: [`NCCOAction`](README.md#nccoaction)

Represents a Nexmo Call Control Object (NCCO) action that defines the behavior of a call.
This type is an alias for the `NCCOAction` type.

#### Source

[voice/lib/types/NCCO/Action.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/NCCO/Action.ts#L7)

***

### AdvancedMachineDetection

> **AdvancedMachineDetection**: `object`

Represents advanced settings for machine detection during a call, including
behavior, mode, and optional beep timeout.

#### Type declaration

##### beepTimeout?

> `optional` **beepTimeout**: `number`

(Optional) The timeout duration (in seconds) for detecting a beep during
machine detection.

##### behavior

> **behavior**: [`MachineDetectionBehavior`](README.md#machinedetectionbehavior)

The behavior to follow when machine detection occurs.

##### mode

> **mode**: [`AdvancedMachineDetectionMode`](README.md#advancedmachinedetectionmode)

The mode of advanced machine detection.

#### Source

[voice/lib/types/AdvancedMachineDetection.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/AdvancedMachineDetection.ts#L10)

***

### BasicCallDetail

> **BasicCallDetail**: `object`

Represents basic details of a call, including its UUID, conversation UUID, duration, and status.

#### Type declaration

##### conversationUUID

> **conversationUUID**: `string`

The UUID of the conversation associated with the call.

##### duration

> **duration**: `string`

The duration of the call in a string format.

##### status

> **status**: [`CallStatus`](README.md#callstatus)

The status of the call, indicating its current state.

##### uuid

> **uuid**: `string`

The UUID of the call.

#### Source

[voice/lib/types/BasicCallDetail.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/BasicCallDetail.ts#L6)

***

### CallDetail

> **CallDetail**: [`CommonCallFields`](README.md#commoncallfields) & [`BasicCallDetail`](README.md#basiccalldetail) & `object`

Represents detailed information about a call, including common call fields, call direction, rate, price, start time,
end time, and network information.

#### Type declaration

##### direction

> **direction**: [`CallDirection`](README.md#calldirection)

The direction of the call, indicating whether it is inbound or outbound.

##### endTime

> **endTime**: `string`

The end time of the call in a string format.

##### network

> **network**: `string`

The network information related to the call.

##### price

> **price**: `string`

The price of the call in a string format.

##### rate

> **rate**: `string`

The rate associated with the call in a string format.

##### startTime

> **startTime**: `string`

The start time of the call in a string format.

#### Source

[voice/lib/types/CallDetail.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/CallDetail.ts#L9)

***

### CallDetailResponse

> **CallDetailResponse**: `object` & `Omit`\<[`CallDetail`](README.md#calldetail), `"conversationUUID"` \| `"startTime"` \| `"endTime"` \| `"to"` \| `"from"`\> & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents the response for retrieving call details.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### conversation\_uuid

> **conversation\_uuid**: `string`

The UUID of the conversation associated with the call.

##### end\_time

> **end\_time**: `string`

The end time of the call.

##### start\_time

> **start\_time**: `string`

The start time of the call.

##### to

> **to**: [`CallEndpointResponse`](README.md#callendpointresponse)

Information about the recipient (callee) of the call.

#### Source

[voice/lib/types/Responses/CallDetailResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Responses/CallDetailResponse.ts#L12)

***

### CallEndpoint

> **CallEndpoint**: [`WebsocketEndpoint`](README.md#websocketendpoint) \| [`PhoneEndpoint`](README.md#phoneendpoint) \| [`SIPEndpoint`](README.md#sipendpoint) \| [`VBCEndpoint`](README.md#vbcendpoint)

Represents a call endpoint, which can be of different types such as Phone, SIP, VBC, or Websocket.
This type can be used to specify the destination for an outbound call.

#### Source

[voice/lib/types/Endpoint/CallEndpoint.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Endpoint/CallEndpoint.ts#L10)

***

### ~~CallEndpointObject~~

> **CallEndpointObject**: [`CallEndpoint`](README.md#callendpoint)

#### Deprecated

This interface is deprecated. Please update to use the CallEndpoint type

#### Source

[voice/lib/interfaces/Endpoint/CallEndpointObject.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/Endpoint/CallEndpointObject.ts#L11)

***

### CallEndpointResponse

> **CallEndpointResponse**: [`PhoneEndpoint`](README.md#phoneendpoint) \| [`WebsocketEndpoint`](README.md#websocketendpoint) \| [`SIPEndpoint`](README.md#sipendpoint) \| [`VBCEndpoint`](README.md#vbcendpoint)

Represents the response for a call endpoint, which can be one of the following:
- Phone endpoint
- Websocket endpoint
- SIP endpoint
- VBC (Vonage Business Cloud) endpoint

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Source

[voice/lib/types/Responses/CallEndpointResponse.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Responses/CallEndpointResponse.ts#L19)

***

### ~~CallListFilter~~

> **CallListFilter**: `object` & [`GetCallDetailsParameters`](README.md#getcalldetailsparameters)

#### Deprecated

Pelease use GetCallDetailsParameters instead

#### Type declaration

##### ~~conversation\_uuid?~~

> `optional` **conversation\_uuid**: `string`

##### ~~date\_end?~~

> `optional` **date\_end**: `string`

##### ~~date\_start?~~

> `optional` **date\_start**: `string`

##### ~~page\_size?~~

> `optional` **page\_size**: `string`

##### ~~record\_index?~~

> `optional` **record\_index**: `string`

#### Source

[voice/lib/types/Parameters/CallListFilter.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/CallListFilter.ts#L6)

***

### CallPageResponse

> **CallPageResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents the response for a page of call details, including information
about the page itself and an array of call details.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

An embedded object containing an array of call details.

##### \_embedded.calls

> **calls**: [`CallDetailResponse`](README.md#calldetailresponse)[]

An array of call details.

##### count

> **count**: `number`

The total count of call details in the response.

##### page\_size

> **page\_size**: `number`

The number of call details per page.

##### record\_index

> **record\_index**: `number`

The index of the first call detail in the current page.

#### Source

[voice/lib/types/Responses/CallPageResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Responses/CallPageResponse.ts#L12)

***

### CallResult

> **CallResult**: `object`

Represents the result of a call, including the UUID, status, direction (inbound or outbound), and conversation UUID.

#### Type declaration

##### conversationUUID

> **conversationUUID**: `string`

The UUID associated with the conversation related to the call.

##### direction

> **direction**: `"inbound"` \| `"outbound"`

The direction of the call, specifying whether it is inbound or outbound.

##### status

> **status**: [`CallStatus`](README.md#callstatus)

The status of the call, indicating its current state or outcome.

##### uuid

> **uuid**: `string`

The universally unique identifier (UUID) associated with the call.

#### Source

[voice/lib/types/CallResult.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/CallResult.ts#L6)

***

### CallUpdateResult

> **CallUpdateResult**: `object`

Represents the result of updating a call, including the UUID and a message describing the update.

#### Type declaration

##### message

> **message**: `string`

A message describing the update or the result of the call update operation.

##### uuid

> **uuid**: `string`

The universally unique identifier (UUID) associated with the call.

#### Source

[voice/lib/types/CallUpdateResult.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/CallUpdateResult.ts#L4)

***

### CallWithAnswerURL

> **CallWithAnswerURL**: [`CommonOutboundCall`](README.md#commonoutboundcall) & `object`

Represents an outbound call with an answer URL, including common call properties and the answer URL information.

#### Type declaration

##### answerMethod?

> `optional` **answerMethod**: [`HttpMethod`](README.md#httpmethod)

The HTTP method used to send events to the answer URL(s), typically "GET" or "POST."

##### answerUrl

> **answerUrl**: `string`[]

The URL(s) to which call events should be sent when the call is answered.

#### Source

[voice/lib/types/CallWithAnswerURL.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/CallWithAnswerURL.ts#L7)

***

### CallWithNCCO

> **CallWithNCCO**: [`CommonOutboundCall`](README.md#commonoutboundcall) & `object`

Represents an outbound call with associated Nexmo Call Control Objects (NCCO) actions.

#### Type declaration

##### ncco

> **ncco**: [`NCCOAction`](README.md#nccoaction)[]

An array of NCCO actions to be executed during the call.

#### Source

[voice/lib/types/CallWithNCCO.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/CallWithNCCO.ts#L7)

***

### CommonCallFields

> **CommonCallFields**: `object`

Represents common fields for defining an outbound call, including the caller (from) and recipient (to) endpoints.

#### Type declaration

##### from

> **from**: `Omit`\<[`PSTNEndpoint`](README.md#pstnendpoint), `"dtmfAnswer"`\>

The caller's endpoint information, excluding DTMF answer details.

##### to

> **to**: [`CallEndpoint`](README.md#callendpoint)

The recipient's endpoint information for the call.

#### Source

[voice/lib/types/CommonCallFields.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/CommonCallFields.ts#L6)

***

### CommonOutboundCall

> **CommonOutboundCall**: `Omit`\<[`CommonCallFields`](README.md#commoncallfields), `"to"`\> & `object`

Represents common fields for defining an outbound call, including the caller (from) and recipient (to) endpoints,
along with additional call parameters.

#### Type declaration

##### advancedMachineDetection?

> `optional` **advancedMachineDetection**: [`AdvancedMachineDetection`](README.md#advancedmachinedetection)

Advanced machine detection settings for the call.

##### eventMethod?

> `optional` **eventMethod**: [`HttpMethod`](README.md#httpmethod)

The HTTP method to use when sending events to the specified event URLs.

##### eventUrl?

> `optional` **eventUrl**: `string`[]

An array of URLs to notify with call events.

##### lengthTimer?

> `optional` **lengthTimer**: `number`

The length of time to wait for call answer, in seconds.

##### machineDetection?

> `optional` **machineDetection**: [`MachineDetectionBehavior`](README.md#machinedetectionbehavior)

Specifies the behavior for machine detection during the call.

##### ringingTimer?

> `optional` **ringingTimer**: `number`

The length of time to wait for the call to ring before considering it unanswered, in seconds.

##### to

> **to**: [`CallEndpoint`](README.md#callendpoint)[]

An array of recipient endpoints for the call.

#### Source

[voice/lib/types/CommonOutboundCall.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/CommonOutboundCall.ts#L10)

***

### ~~ConnectAction~~

> **ConnectAction**: `ConnectActionType`

#### Deprecated

This interface is deprecated. Please update to use the ConnectActionType type

#### Source

[voice/lib/interfaces/NCCO/ConnectAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/ConnectAction.ts#L12)

***

### ~~ConversationAction~~

> **ConversationAction**: `ConnectionActionType`

#### Deprecated

This interface is deprecated. Please update to use the ConnectionActionType type

#### Source

[voice/lib/interfaces/NCCO/ConversationAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/ConversationAction.ts#L12)

***

### CreateCallParameters

> **CreateCallParameters**: [`OutboundCall`](README.md#outboundcall)

#### Source

[voice/lib/types/Parameters/CreateCallParameters.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/CreateCallParameters.ts#L3)

***

### CreateCallRequest

> **CreateCallRequest**: `object` & `Omit`\<[`OutboundCall`](README.md#outboundcall), `"randomFromNumber"` \| `"eventUrl"` \| `"machineDetection"` \| `"advancedMachineDetection"` \| `"lengthTimer"` \| `"ringingTimer"`\>

Represents the request payload for creating a call, including various call settings.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### advanced\_machine\_detection

> **advanced\_machine\_detection**: `object` & `Omit`\<[`AdvancedMachineDetection`](README.md#advancedmachinedetection), `"beepTimeout"`\>

Advanced machine detection settings, including beep timeout.

###### Type declaration

###### beep\_timeout?

> `optional` **beep\_timeout**: `number`

The beep timeout setting for advanced machine detection.

##### event\_url?

> `optional` **event\_url**: `string`[]

An array of URLs for event callbacks during the call's lifecycle.

##### length\_timer?

> `optional` **length\_timer**: `number`

The length timer setting for the call.

##### machine\_detection?

> `optional` **machine\_detection**: [`MachineDetection`](README.md#machinedetection)

The type of machine detection to use for the call.

##### random\_from\_number?

> `optional` **random\_from\_number**: `boolean`

Specifies whether to use a random caller number for the call.

##### ringing\_timer?

> `optional` **ringing\_timer**: `number`

The ringing timer setting for the call.

#### Source

[voice/lib/types/Requests/CreateCallRequest.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Requests/CreateCallRequest.ts#L12)

***

### CreateCallResponse

> **CreateCallResponse**: `object`

Represents the response for creating a call, including the call's UUID, status, direction, and conversation UUID.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### conversation\_uuid

> **conversation\_uuid**: `string`

The UUID of the conversation associated with the call.

##### direction

> **direction**: `string`

The direction of the call (e.g., "outbound" or "inbound").

##### status

> **status**: `string`

The status of the created call.

##### uuid

> **uuid**: `string`

The UUID of the created call.

#### Source

[voice/lib/types/Responses/CreateCallResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Responses/CreateCallResponse.ts#L8)

***

### CreateOutboundCallResponse

> **CreateOutboundCallResponse**: `object` & `Omit`\<[`BasicCallDetail`](README.md#basiccalldetail), `"conversationUUID"`\>

Represents the response for creating an outbound call, including the conversation UUID and basic call details.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### conversation\_uuid

> **conversation\_uuid**: `string`

The UUID of the conversation associated with the outbound call.

#### Source

[voice/lib/types/Responses/CreateOutboundCallResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Responses/CreateOutboundCallResponse.ts#L10)

***

### ~~DTMFSettings~~

> **DTMFSettings**: `DTMFSettingsType`

#### Deprecated

This interface is deprecated. Please update to use the DTMFSettingsType type

#### Source

[voice/lib/interfaces/NCCO/DTMFSettings.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/DTMFSettings.ts#L12)

***

### EarmuffCallParameters

> **EarmuffCallParameters**: `object`

Represents parameters for an "earmuff" action in a call.

#### Type declaration

##### action

> **action**: `"earmuff"`

The action to earmuff the call.

#### Source

[voice/lib/types/Parameters/EarmuffCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/EarmuffCallParameters.ts#L4)

***

### GetCallDetailsParameters

> **GetCallDetailsParameters**: `object`

Represents parameters for retrieving call details.

#### Type declaration

##### conversationUuid?

> `optional` **conversationUuid**: `string`

Optional: The conversation UUID for filtering calls.

##### dateEnd?

> `optional` **dateEnd**: `string`

Optional: The end date for filtering calls.

##### dateStart?

> `optional` **dateStart**: `string`

Optional: The start date for filtering calls.

##### order?

> `optional` **order**: `"asc"` \| `"desc"`

Optional: The order in which calls are retrieved (ascending or descending).

##### pageSize?

> `optional` **pageSize**: `number`

Optional: The page size for pagination.

##### recordIndex?

> `optional` **recordIndex**: `number`

Optional: The record index for pagination.

##### status?

> `optional` **status**: [`CallStatus`](README.md#callstatus)

Optional: The status of the calls to retrieve.

#### Source

[voice/lib/types/Parameters/GetCallsDetailsParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/GetCallsDetailsParameters.ts#L6)

***

### GetCallDetailsRequest

> **GetCallDetailsRequest**: `object` & `Omit`\<[`GetCallDetailsParameters`](README.md#getcalldetailsparameters), `"dateEnd"` \| `"dateStart"` \| `"pageSize"` \| `"recordIndex"` \| `"conversationUuid"`\>

Represents the request payload for retrieving call details with various filtering options.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### conversation\_uuid?

> `optional` **conversation\_uuid**: `string`

The UUID of the conversation to filter call records by.

##### date\_end?

> `optional` **date\_end**: `string`

The end date for filtering call records.

##### date\_start?

> `optional` **date\_start**: `string`

The start date for filtering call records.

##### page\_size?

> `optional` **page\_size**: `number`

The maximum number of records to return per page.

##### record\_index?

> `optional` **record\_index**: `number`

The record index for pagination.

#### Source

[voice/lib/types/Requests/GetCallsDetailsRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Requests/GetCallsDetailsRequest.ts#L10)

***

### HangupCallParameters

> **HangupCallParameters**: `object`

Represents parameters for hanging up a call.

#### Type declaration

##### action

> **action**: `"hangup"`

The action indicating that the call should be hung up.

#### Source

[voice/lib/types/Parameters/HangupCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/HangupCallParameters.ts#L4)

***

### ~~IOutboundCallWithAnswerURL~~

> **IOutboundCallWithAnswerURL**: [`CallWithAnswerURL`](README.md#callwithanswerurl)

#### Deprecated

This interface is deprecated. Please update to use the CallWithAnswerURL type

#### Source

[voice/lib/interfaces/OutboundCallWithAnswerURL.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/OutboundCallWithAnswerURL.ts#L12)

***

### ~~IOutboundCallWithNCCO~~

> **IOutboundCallWithNCCO**: [`CallWithNCCO`](README.md#callwithncco)

#### Deprecated

This interface is deprecated. Please update to use the CallWithNCCO type

#### Source

[voice/lib/interfaces/OutboundCallWithNCCO.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/OutboundCallWithNCCO.ts#L11)

***

### ~~InputAction~~

> **InputAction**: `InputActionType`

#### Deprecated

This interface is deprecated. Please update to use the InputActionType type

#### Source

[voice/lib/interfaces/NCCO/InputAction.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/InputAction.ts#L11)

***

### ModifyCallRequestParameters

> **ModifyCallRequestParameters**: [`EarmuffCallParameters`](README.md#earmuffcallparameters) \| [`HangupCallParameters`](README.md#hangupcallparameters) \| [`MuteCallParameters`](README.md#mutecallparameters) \| [`TransferCallParameters`](README.md#transfercallparameters) \| [`UnearmuffCallParameters`](README.md#unearmuffcallparameters) \| [`UnmuteCallParameters`](README.md#unmutecallparameters)

Represents the parameters for modifying a call, including actions like
earmuff, hangup, mute, transfer, unearmuff, and unmute.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Source

[voice/lib/types/Requests/ModifyCallRequest.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Requests/ModifyCallRequest.ts#L18)

***

### MuteCallParameters

> **MuteCallParameters**: `object`

Represents parameters for muting a call.

#### Type declaration

##### action

> **action**: `"mute"`

The action indicating that the call should be muted.

#### Source

[voice/lib/types/Parameters/MuteCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/MuteCallParameters.ts#L4)

***

### NCCOAction

> **NCCOAction**: `ConnectAction` \| `ConversationAction` \| `InputAction` \| `NotifyAction` \| `RecordAction` \| `StreamAction` \| `TalkAction`

Represents a Nexmo Call Control Object (NCCO) action, which can be one of the following types:
- ConnectAction
- ConversationAction
- InputAction
- NotifyAction
- RecordAction
- StreamAction
- TalkAction

An NCCO action defines a specific action or behavior in a call flow, and these actions can be combined
to create complex call scenarios when constructing NCCOs.

#### Source

[voice/lib/types/NCCO/NCCOActions.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/NCCO/NCCOActions.ts#L22)

***

### ~~NotifyAction~~

> **NotifyAction**: `NotifyActionType`

#### Deprecated

This interface is deprecated. Please update to use the NotifyActionType type

#### Source

[voice/lib/interfaces/NCCO/NotifyAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/NotifyAction.ts#L12)

***

### OutboundCall

> **OutboundCall**: [`CallWithNCCO`](README.md#callwithncco) \| [`CallWithAnswerURL`](README.md#callwithanswerurl)

Represents an outbound call, which can either include an answer URL (for simple call scenarios)
or an NCCO (Nexmo Call Control Object) for more complex call scenarios. Depending on the use case,
it can be either a `CallWithAnswerURL` or a `CallWithNCCO`.

#### Source

[voice/lib/types/OutboundCall.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/OutboundCall.ts#L9)

***

### PSTNEndpoint

> **PSTNEndpoint**: `object`

Represents a PSTN (Public Switched Telephone Network) endpoint, which can be used as a call destination.

#### Type declaration

##### dtmfAnswer?

> `optional` **dtmfAnswer**: `string`

An optional DTMF (Dual-Tone Multi-Frequency) answer string. When provided,
it enables automated call answering by sending DTMF tones.

##### number

> **number**: `string`

The phone number associated with the endpoint.

##### type

> **type**: `"phone"`

Specifies the type of endpoint, which is 'phone' for phone numbers.

#### Source

[voice/lib/types/Endpoint/PSTNEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Endpoint/PSTNEndpoint.ts#L4)

***

### PhoneEndpoint

> **PhoneEndpoint**: `object`

Represents a phone endpoint, which can be used as a call destination.

#### Type declaration

##### number

> **number**: `string`

The phone number associated with the endpoint.

##### type

> **type**: `"phone"`

Specifies the type of endpoint, which is 'phone' for phone numbers.

#### Source

[voice/lib/types/Endpoint/PhoneEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Endpoint/PhoneEndpoint.ts#L4)

***

### ~~PhoneEndpointObject~~

> **PhoneEndpointObject**: [`PhoneEndpoint`](README.md#phoneendpoint)

#### Deprecated

This interface is deprecated. Please update to use the PhoneEndpoint type

#### Source

[voice/lib/interfaces/Endpoint/PhoneEndpointObject.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/Endpoint/PhoneEndpointObject.ts#L11)

***

### PlayDTMFRequest

> **PlayDTMFRequest**: `PlayDTMFParameters`

Represents the parameters for playing DTMF (Dual-Tone Multi-Frequency) tones during a call.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Source

[voice/lib/types/Requests/PlayDTMFRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Requests/PlayDTMFRequest.ts#L10)

***

### PlayTTSParameters

> **PlayTTSParameters**: `object`

Represents parameters for playing Text-to-Speech (TTS) in a call.

#### Type declaration

##### language?

> `optional` **language**: [`TTSLanguages`](README.md#ttslanguages) \| `string`

The language in which the text should be spoken. Optional.

##### level?

> `optional` **level**: `string`

The audio level for the TTS playback. Optional.

##### loop?

> `optional` **loop**: `number`

The number of times to loop the TTS playback. Optional.

##### premium?

> `optional` **premium**: `boolean`

Indicates if premium TTS features should be used. Optional.

##### style?

> `optional` **style**: `number`

The style or voice variant for the TTS. Optional.

##### text

> **text**: `string`

The text to be converted to speech and played in the call.

##### voiceName?

> `optional` **voiceName**: [`TTSVoices`](README.md#ttsvoices)

The name of the specific TTS voice to use. Optional.

#### Source

[voice/lib/types/Parameters/PlayTTSParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/PlayTTSParameters.ts#L6)

***

### PlayTTSRequest

> **PlayTTSRequest**: `object` & `Omit`\<[`PlayTTSParameters`](README.md#playttsparameters), `"voiceName"`\>

Represents the parameters for playing text-to-speech (TTS) during a call.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### voice\_name?

> `optional` **voice\_name**: [`TTSVoices`](README.md#ttsvoices)

The name of the TTS voice to use for speech synthesis.

#### Source

[voice/lib/types/Requests/PlayTTSRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Requests/PlayTTSRequest.ts#L11)

***

### ~~RecordAction~~

> **RecordAction**: `RecordActionType`

#### Deprecated

This interface is deprecated. Please update to use the RecordActionType type

#### Source

[voice/lib/interfaces/NCCO/RecordAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/RecordAction.ts#L12)

***

### SIPEndpoint

> **SIPEndpoint**: `object`

Represents a SIP (Session Initiation Protocol) endpoint, which can be used as a call destination.

#### Type declaration

##### headers?

> `optional` **headers**: `Record`\<`string`, `unknown`\>[]

An optional array of headers as key-value pairs. These headers can be included in the SIP request.

##### type

> **type**: `"sip"`

Specifies the type of endpoint, which is 'sip' for SIP URIs.

##### uri

> **uri**: `string`

The SIP URI associated with the endpoint.

#### Source

[voice/lib/types/Endpoint/SIPEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Endpoint/SIPEndpoint.ts#L4)

***

### ~~SIPEndpointObject~~

> **SIPEndpointObject**: [`SIPEndpoint`](README.md#sipendpoint)

#### Deprecated

This interface is deprecated. Please update to use the SIPEndpoint type

#### Source

[voice/lib/interfaces/Endpoint/SIPEndpointObject.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/Endpoint/SIPEndpointObject.ts#L11)

***

### ~~SpeechSettings~~

> **SpeechSettings**: `SpeechSettingsType`

#### Deprecated

This interface is deprecated. Please update to use the SpeechSettingsType type

#### Source

[voice/lib/interfaces/NCCO/SpeechSettings.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/SpeechSettings.ts#L12)

***

### ~~StreamAction~~

> **StreamAction**: `StreamActionType`

#### Deprecated

This interface is deprecated. Please update to use the StreamActionType type

#### Source

[voice/lib/interfaces/NCCO/StreamAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/StreamAction.ts#L12)

***

### StreamAudioRequest

> **StreamAudioRequest**: `object` & `Omit`\<`StreamAudioParameters`, `"streamUrl"`\>

Represents the parameters for streaming audio during a call.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### stream\_url

> **stream\_url**: `string`[]

An array of stream URLs for the audio source.

#### Source

[voice/lib/types/Requests/StreamAudioRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Requests/StreamAudioRequest.ts#L10)

***

### ~~TalkAction~~

> **TalkAction**: `TalkActionType`

#### Deprecated

This interface is deprecated. Please update to use the TalkActionType type

#### Source

[voice/lib/interfaces/NCCO/TalkAction.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/NCCO/TalkAction.ts#L11)

***

### TransferCallParameters

> **TransferCallParameters**: `object`

Represents parameters for transferring a call to another destination.

#### Type declaration

##### action

> **action**: `"transfer"`

The action type indicating a call transfer.

##### destination

> **destination**: `object` & `XOR`\<`TransferWithURL`, `TransferWithNCCO`\>

The destination of the transfer, which can be specified using NCCO or a URL.

###### Type declaration

###### type

> **type**: `"ncco"`

The type of destination, either 'ncco' for NCCO-based transfer or 'url' for URL-based transfer.

#### Source

[voice/lib/types/Parameters/TransferCallParameters.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/TransferCallParameters.ts#L21)

***

### UnearmuffCallParameters

> **UnearmuffCallParameters**: `object`

Represents parameters for unearmuffing a call, allowing the call audio to be heard again.

#### Type declaration

##### action

> **action**: `"unearmuff"`

The action type indicating unearmuffing of a call.

#### Source

[voice/lib/types/Parameters/UnearmuffCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/UnearmuffCallParameters.ts#L4)

***

### UnmuteCallParameters

> **UnmuteCallParameters**: `object`

Represents parameters for unmuting a call, allowing audio to be transmitted and received again.

#### Type declaration

##### action

> **action**: `"unmute"`

The action type indicating unmuting of a call.

#### Source

[voice/lib/types/Parameters/UnmuteCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Parameters/UnmuteCallParameters.ts#L4)

***

### UpdateCallResponse

> **UpdateCallResponse**: `object`

Represents the response for updating a call, including a message and the UUID of the call.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### message

> **message**: `string`

A message associated with the call update response.

##### uuid

> **uuid**: `string`

The UUID of the call that was updated.

#### Source

[voice/lib/types/Responses/UpdateCallResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Responses/UpdateCallResponse.ts#L8)

***

### VBCEndpoint

> **VBCEndpoint**: `object`

Represents a Vonage Business Cloud (VBC) endpoint, which can be used as a call destination.

#### Type declaration

##### extension?

> `optional` **extension**: `string`

An optional extension associated with the VBC endpoint. If provided, the call will be directed to this extension.

##### type

> **type**: `"vbc"`

Specifies the type of endpoint, which is 'vbc' for Vonage Business Cloud.

#### Source

[voice/lib/types/Endpoint/VBCEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Endpoint/VBCEndpoint.ts#L4)

***

### ~~VBCEndpointObject~~

> **VBCEndpointObject**: [`VBCEndpoint`](README.md#vbcendpoint)

#### Deprecated

This interface is deprecated. Please update to use the VBCEndpoint type

#### Source

[voice/lib/interfaces/Endpoint/VBCEndpointObject.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/Endpoint/VBCEndpointObject.ts#L11)

***

### WebsocketEndpoint

> **WebsocketEndpoint**: `object`

Represents a WebSocket endpoint, which can be used as a call destination.

#### Type declaration

##### contentType?

> `optional` **contentType**: `string`

An optional content type to specify the format of the data sent to the WebSocket endpoint.

##### headers?

> `optional` **headers**: `Record`\<`string`, `unknown`\>

Optional headers to include when connecting to the WebSocket endpoint.

##### type

> **type**: `"websocket"`

Specifies the type of endpoint, which is 'websocket' for WebSocket.

##### uri

> **uri**: `string`

The URI (Uniform Resource Identifier) of the WebSocket endpoint.

#### Source

[voice/lib/types/Endpoint/WebsocketEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/types/Endpoint/WebsocketEndpoint.ts#L4)

***

### ~~WebsocketEndpointObject~~

> **WebsocketEndpointObject**: [`WebsocketEndpoint`](README.md#websocketendpoint)

#### Deprecated

This interface is deprecated. Please update to use the WebsocketEndpoint type

#### Source

[voice/lib/interfaces/Endpoint/WebsocketEndpointObject.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/voice/lib/interfaces/Endpoint/WebsocketEndpointObject.ts#L12)
