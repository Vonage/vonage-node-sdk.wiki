[**Vonage Voice**](index.md)

***

[Documentation](./HOME) / Vonage Voice

# Vonage Voice

## Enumerations

### AdvancedMachineDetectionMode

Enum representing different modes for advanced machine detection in the Connect NCCO action.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `DEFAULT` | `"default"` | Default mode, used for advanced async machine detection, including beep detection. | [voice/lib/enums/AdvancedMachineDetectionMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/AdvancedMachineDetectionMode.ts#L8) |
| `DETECT` | `"detect"` | Detect mode, used for advanced sync machine detection without beep detection. | [voice/lib/enums/AdvancedMachineDetectionMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/AdvancedMachineDetectionMode.ts#L13) |
| `DETECTBEEP` | `"detect_beep"` | Detect beep mode, used for advanced sync machine detection with beep detection. | [voice/lib/enums/AdvancedMachineDetectionMode.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/AdvancedMachineDetectionMode.ts#L18) |

***

### CallDirection

Enum representing the direction of a call, whether it is outbound or inbound.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `INBOUND` | `"inbound"` | Inbound call direction. | [voice/lib/enums/CallDirection.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallDirection.ts#L13) |
| `OUTBOUND` | `"outbound"` | Outbound call direction. | [voice/lib/enums/CallDirection.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallDirection.ts#L8) |

***

### CallStatus

Enum representing the status of a call, including its various stages and outcomes.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `ANSWERED` | `"answered"` | The call has been answered. | [voice/lib/enums/CallStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L18) |
| `BUSY` | `"busy"` | The call is busy. | [voice/lib/enums/CallStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L33) |
| `CANCELLED` | `"cancelled"` | The call has been cancelled. | [voice/lib/enums/CallStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L38) |
| `COMPLETED` | `"completed"` | The call has been completed. | [voice/lib/enums/CallStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L28) |
| `FAILED` | `"failed"` | The call has failed. | [voice/lib/enums/CallStatus.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L43) |
| `MACHINE` | `"machine"` | The call has been detected as a machine. | [voice/lib/enums/CallStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L23) |
| `REJECTED` | `"rejected"` | The call has been rejected. | [voice/lib/enums/CallStatus.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L48) |
| `RINGING` | `"ringing"` | The call is ringing. | [voice/lib/enums/CallStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L13) |
| `STARTED` | `"started"` | The call has started. | [voice/lib/enums/CallStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L8) |
| `TIMEOUT` | `"timeout"` | The call has timed out. | [voice/lib/enums/CallStatus.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L53) |
| `UNANSWERED` | `"unanswered"` | The call went unanswered. | [voice/lib/enums/CallStatus.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/CallStatus.ts#L58) |

***

### ConnectEventType

Enum representing different event types for the Connect NCCO action.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `SYNCHRONOUS` | `"synchronous"` | Synchronous event type. | [voice/lib/enums/NCCO/ConnectEventType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCO/ConnectEventType.ts#L8) |

***

### HttpMethod

Enum representing HTTP methods used for making web requests.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `GET` | `"GET"` | The HTTP GET method, used for retrieving data from a server. | [voice/lib/enums/HttpMethod.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/HttpMethod.ts#L8) |
| `POST` | `"POST"` | The HTTP POST method, used for sending data to a server to create or update resources. | [voice/lib/enums/HttpMethod.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/HttpMethod.ts#L13) |

***

### MachineDetection

Enum representing machine detection behavior for the Connect NCCO action.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `CONTINUE` | `"continue"` | Continue with the call if machine detection is triggered. | [voice/lib/enums/NCCO/MachineDetection.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCO/MachineDetection.ts#L8) |
| `HANGUP` | `"hangup"` | Hang up the call if machine detection is triggered. | [voice/lib/enums/NCCO/MachineDetection.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCO/MachineDetection.ts#L13) |

***

### MachineDetectionBehavior

Enum representing the behavior of machine detection in a call.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `CONTINUE` | `"continue"` | Continue the call even if a machine is detected. | [voice/lib/enums/MachineDetctionBehavior.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/MachineDetctionBehavior.ts#L8) |
| `HANGUP` | `"hangup"` | Hang up the call if a machine is detected. | [voice/lib/enums/MachineDetctionBehavior.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/MachineDetctionBehavior.ts#L13) |

***

### NCCOActions

Enum representing the available actions in a Nexmo Call Control Object (NCCO).

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `CONNECT` | `"connect"` | Connect the call to an endpoint or multiple endpoints. | [voice/lib/enums/NCCOActions.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCOActions.ts#L8) |
| `CONVERSATION` | `"conversation"` | Start a conversation that can include multiple participants. | [voice/lib/enums/NCCOActions.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCOActions.ts#L13) |
| `INPUT` | `"input"` | Collect input from the caller, including DTMF tones or speech. | [voice/lib/enums/NCCOActions.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCOActions.ts#L18) |
| `NOTIFY` | `"notify"` | Send a notification or message to a specified endpoint. | [voice/lib/enums/NCCOActions.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCOActions.ts#L23) |
| `RECORD` | `"record"` | Record the audio of a call. | [voice/lib/enums/NCCOActions.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCOActions.ts#L28) |
| `STREAM` | `"stream"` | Stream audio to a call. | [voice/lib/enums/NCCOActions.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCOActions.ts#L33) |
| `TALK` | `"talk"` | Play a text-to-speech message to the caller. | [voice/lib/enums/NCCOActions.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCOActions.ts#L38) |

***

### RecordingFormat

Enum representing different recording formats for the Record NCCO action.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `MP3` | `"mp3"` | MP3 audio format. | [voice/lib/enums/NCCO/RecordingFormat.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCO/RecordingFormat.ts#L8) |
| `OGG` | `"ogg"` | OGG audio format. | [voice/lib/enums/NCCO/RecordingFormat.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCO/RecordingFormat.ts#L18) |
| `WAV` | `"wav"` | WAV audio format. | [voice/lib/enums/NCCO/RecordingFormat.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/NCCO/RecordingFormat.ts#L13) |

***

### TTSLanguages

Enum representing the supported Text-to-Speech (TTS) languages for Nexmo's voice calls.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `AF_ZA` | `"af-ZA"` | Afrikaans (af-ZA) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L8) |
| `AR` | `"ar"` | Arabic (ar) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L13) |
| `BG_BG` | `"bg-BG"` | Bulgarian (bg-BG) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L18) |
| `BN_IN` | `"bn-IN"` | Bengali (bn-IN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L23) |
| `CA_ES` | `"ca-ES"` | Catalan, Valencian (ca-ES) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L28) |
| `CMN_CN` | `"cmn-CN"` | China Chinese, Mandarin (cmn-CN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L33) |
| `CMN_TW` | `"cmn-TW"` | Taiwan Chinese, Mandarin (cmn-TW) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L38) |
| `CS_CZ` | `"cs-CZ"` | Czech (cs-CZ) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L43) |
| `CY_GB` | `"cy-GB"` | Welsh (cy-GB) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L48) |
| `DA_DK` | `"da-DK"` | Danish (da-DK) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L53) |
| `DE_AT` | `"de-AT"` | Austria German (de-AT) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L58) |
| `DE_DE` | `"de-DE"` | German (de-DE) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L63) |
| `DE_ET` | `"de-ET"` | Ethiopia German (de-ET) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L68) |
| `EL_GR` | `"el-GR"` | Greek (el-GR) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L73) |
| `EN_AU` | `"en-AU"` | Australia English (en-AU) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L78) |
| `EN_GB` | `"en-GB"` | United Kingdom English (en-GB) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L83) |
| `EN_GB_SCT` | `"en-GB-SCT"` | Scotland English (en-GB-SCT) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L88) |
| `EN_GB_WLS` | `"en-GB-WLS"` | Wales English (en-GB-WLS) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L93) |
| `EN_IE` | `"en-IE"` | Ireland English (en-IE) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L98) |
| `EN_IN` | `"en-IN"` | India English (en-IN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L103) |
| `EN_NZ` | `"en-NZ"` | New Zealand English (en-NZ) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L108) |
| `EN_US` | `"en-US"` | United States English (en-US) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L113) |
| `EN_ZA` | `"en-ZA"` | South Africa English (en-ZA) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L118) |
| `ES_CO` | `"es-CO"` | Colombia Spanish (es-CO) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L123) |
| `ES_ES` | `"es-ES"` | Spain Spanish (es-ES) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L128) |
| `ES_MX` | `"es-MX"` | Mexico Spanish (es-MX) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L133) |
| `ES_US` | `"es-US"` | United States Spanish (es-US) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L138) |
| `EU_ES` | `"eu-ES"` | Basque (eu-ES) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L143) |
| `FI_FI` | `"fi-FI"` | Finnish (fi-FI) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L148) |
| `FIL_PH` | `"fil-PH"` | Filipino (fil-PH) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:153](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L153) |
| `FR_CA` | `"fr-CA"` | Canada French (fr-CA) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:158](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L158) |
| `FR_FR` | `"fr-FR"` | France French (fr-FR) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:163](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L163) |
| `GL_ES` | `"gl-ES"` | Spain Galician (gl-ES) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L168) |
| `GU_IN` | `"gu-IN"` | Gujarati (gu-IN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:173](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L173) |
| `HE_IL` | `"he-IL"` | Hebrew (he-IL) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L178) |
| `HI_IN` | `"hi-IN"` | Hindi (hi-IN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L183) |
| `HU_HU` | `"hu-HU"` | Hungarian (hu-HU) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:188](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L188) |
| `ID_ID` | `"id-ID"` | Indonesian (id-ID) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:193](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L193) |
| `IS_IS` | `"is-IS"` | Icelandic (is-IS) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:198](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L198) |
| `IT_IT` | `"it-IT"` | Italian (it-IT) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:203](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L203) |
| `JA_JP` | `"ja-JP"` | Japanese (ja-JP) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:208](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L208) |
| `KN_IN` | `"kn-IN"` | Kannada (kn-IN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:213](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L213) |
| `KO_KR` | `"ko-KR"` | Korean (ko-KR) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:218](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L218) |
| `LV_LV` | `"lv-LV"` | Latvian (lv-LV) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:223](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L223) |
| `ML_IN` | `"ml-IN"` | Malayalam (ml-IN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:228](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L228) |
| `MS_MY` | `"ms-MY"` | Malay (ms-MY) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:233](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L233) |
| `NB_NO` | `"nb-NO"` | Norwegian (nb-NO) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:238](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L238) |
| `NL_BE` | `"nl-BE"` | Belgium Dutch (nl-BE) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:243](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L243) |
| `NL_NL` | `"nl-NL"` | Netherlands Dutch (nl-NL) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:248](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L248) |
| `NO_NO` | `"no-NO"` | Norwegian (no-NO) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:253](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L253) |
| `PA_IN` | `"pa-IN"` | Punjabi (pa-IN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:258](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L258) |
| `PL_PL` | `"pl-PL"` | Polish (pl-PL) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:263](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L263) |
| `PT_BR` | `"pt-BR"` | Brazil Portuguese (pt-BR) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:268](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L268) |
| `PT_PT` | `"pt-PT"` | Portugal Portuguese (pt-PT) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:273](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L273) |
| `RO_RO` | `"ro-RO"` | Romanian (ro-RO) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:278](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L278) |
| `RU_RU` | `"ru-RU"` | Russian (ru-RU) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:283](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L283) |
| `SK_SK` | `"sk-SK"` | Slovak (sk-SK) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:288](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L288) |
| `SR_RS` | `"sr-RS"` | Serbian (sr-RS) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:293](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L293) |
| `SV_SE` | `"sv-SE"` | Swedish (sv-SE) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:298](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L298) |
| `TA_IN` | `"ta-IN"` | Tamil (ta-IN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:303](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L303) |
| `TE_IN` | `"te-IN"` | Telugu (te-IN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:308](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L308) |
| `TH_TH` | `"th-TH"` | Thai (th-TH) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:313](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L313) |
| `TR_TR` | `"tr-TR"` | Turkish (tr-TR) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:318](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L318) |
| `UK_UA` | `"uk-UA"` | Ukrainian (uk-UA) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:323](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L323) |
| `VI_VN` | `"vi-VN"` | Vietnamese (vi-VN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:328](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L328) |
| `YUE_CN` | `"yue-CN"` | China Chinese, Cantonese (yue-CN) - Supported Text-to-Speech (TTS) language. | [voice/lib/enums/TTSLanguages.ts:333](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSLanguages.ts#L333) |

***

### TTSVoices

Enum representing supported Text-to-Speech (TTS) voices.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `ADITI` | `"Aditi"` | Aditi - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L8) |
| `AGNIESZKA` | `"Agnieszka"` | Agnieszka - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L13) |
| `ALVA` | `"Alva"` | Alva - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L18) |
| `AMY` | `"Amy"` | Amy - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L23) |
| `ASTRID` | `"Astrid"` | Astrid - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L28) |
| `BIANCA` | `"Bianca"` | Bianca - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L33) |
| `BRIAN` | `"Brian"` | Brian - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L38) |
| `CARLA` | `"Carla"` | Carla - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L43) |
| `CARMEN` | `"Carmen"` | Carmen - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L48) |
| `CARMIT` | `"Carmit"` | Carmit - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L53) |
| `CATARINA` | `"Catarina"` | Catarina - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L58) |
| `CELINE` | `"Celine"` | Celine - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L63) |
| `CEM` | `"Cem"` | Cem - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L68) |
| `CHANTAL` | `"Chantal"` | Chantal - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L73) |
| `CHIPMUNK` | `"Chipmunk"` | Chipmunk - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L78) |
| `CONCHITA` | `"Conchita"` | Conchita - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L83) |
| `CRISTIANO` | `"Cristiano"` | Cristiano - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L88) |
| `DAMAYANTI` | `"Damayanti"` | Damayanti - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L93) |
| `DORA` | `"Dora"` | Dora - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L98) |
| `EMMA` | `"Emma"` | Emma - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L103) |
| `EMPAR` | `"Empar"` | Empar - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L108) |
| `ENRIQUE` | `"Enrique"` | Enrique - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L113) |
| `ERIC` | `"Eric"` | Eric - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L118) |
| `EWA` | `"Ewa"` | Ewa - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L123) |
| `FELIPE` | `"Felipe"` | Felipe - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L128) |
| `FILIZ` | `"Filiz"` | Filiz - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L133) |
| `GERAINT` | `"Geraint"` | Geraint - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L138) |
| `GIORGIO` | `"Giorgio"` | Giorgio - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L143) |
| `GWYNETH` | `"Gwyneth"` | Gwyneth - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L148) |
| `HANS` | `"Hans"` | Hans - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:153](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L153) |
| `HENRIK` | `"Henrik"` | Henrik - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:158](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L158) |
| `INES` | `"Ines"` | Ines - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:163](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L163) |
| `IOANA` | `"Ioana"` | Ioana - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L168) |
| `IVETA` | `"Iveta"` | Iveta - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:173](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L173) |
| `IVY` | `"Ivy"` | Ivy - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L178) |
| `JACEK` | `"Jacek"` | Jacek - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L183) |
| `JAN` | `"Jan"` | Jan - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:188](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L188) |
| `JENNIFER` | `"Jennifer"` | Jennifer - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:193](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L193) |
| `JOANA` | `"Joana"` | Joana - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:198](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L198) |
| `JOANNA` | `"Joanna"` | Joanna - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:203](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L203) |
| `JOEY` | `"Joey"` | Joey - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:208](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L208) |
| `JORDI` | `"Jordi"` | Jordi - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:213](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L213) |
| `JUSTIN` | `"Justin"` | Justin - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:218](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L218) |
| `KANYA` | `"Kanya"` | Kanya - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:223](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L223) |
| `KARL` | `"Karl"` | Karl - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:228](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L228) |
| `KENDRA` | `"Kendra"` | Kendra - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:233](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L233) |
| `KIMBERLY` | `"Kimberly"` | Kimberly - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:238](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L238) |
| `LAILA` | `"Laila"` | Laila - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:243](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L243) |
| `LAURA` | `"Laura"` | Laura - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:248](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L248) |
| `LEA` | `"Lea"` | Lea - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:253](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L253) |
| `LEKHA` | `"Lekha"` | Lekha - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:258](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L258) |
| `LIV` | `"Liv"` | Liv - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:263](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L263) |
| `LOTTE` | `"Lotte"` | Lotte - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:268](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L268) |
| `LUCIA` | `"Lucia"` | Lucia - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:273](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L273) |
| `LUCIANA` | `"Luciana"` | Luciana - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:278](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L278) |
| `MADS` | `"Mads"` | Mads - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:283](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L283) |
| `MAGED` | `"Maged"` | Maged - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:288](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L288) |
| `MAJA` | `"Maja"` | Maja - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:293](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L293) |
| `MARISKA` | `"Mariska"` | Mariska - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:298](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L298) |
| `MARLENE` | `"Marlene"` | Marlene - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:303](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L303) |
| `MATHIEU` | `"Mathieu"` | Mathieu - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:308](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L308) |
| `MATTHEW` | `"Matthew"` | Matthew - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:313](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L313) |
| `MAXIM` | `"Maxim"` | Maxim - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:318](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L318) |
| `MEI_JIA` | `"Mei-Jia"` | Mei-Jia - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:323](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L323) |
| `MELINA` | `"Melina"` | Melina - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:328](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L328) |
| `MIA` | `"Mia"` | Mia - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:333](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L333) |
| `MIGUEL` | `"Miguel"` | Miguel - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:338](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L338) |
| `MIREN` | `"Miren"` | Miren - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:343](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L343) |
| `MIZUKI` | `"Mizuki"` | Mizuki - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:348](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L348) |
| `MONTSERRAT` | `"Montserrat"` | Montserrat - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:353](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L353) |
| `NAJA` | `"Naja"` | Naja - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:358](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L358) |
| `NICOLE` | `"Nicole"` | Nicole - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:363](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L363) |
| `NIKOS` | `"Nikos"` | Nikos - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:368](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L368) |
| `NORA` | `"Nora"` | Nora - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:373](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L373) |
| `OSKAR` | `"Oskar"` | Oskar - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:378](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L378) |
| `PENELOPE` | `"Penelope"` | Penelope - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:383](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L383) |
| `RAVEENA` | `"Raveena"` | Raveena - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:388](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L388) |
| `RICARDO` | `"Ricardo"` | Ricardo - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:393](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L393) |
| `RUBEN` | `"Ruben"` | Ruben - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:398](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L398) |
| `RUSSELL` | `"Russell"` | Russell - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:403](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L403) |
| `SALLI` | `"Salli"` | Salli - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:408](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L408) |
| `SATU` | `"Satu"` | Satu - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:413](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L413) |
| `SEOYEON` | `"Seoyeon"` | Seoyeon - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:418](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L418) |
| `SIN_JI` | `"Sin-Ji"` | Sin-Ji - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:423](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L423) |
| `SORA` | `"Sora"` | Sora - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:428](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L428) |
| `TAKUMI` | `"Takumi"` | Takumi - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:433](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L433) |
| `TARIK` | `"Tarik"` | Tarik - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:438](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L438) |
| `TATYANA` | `"Tatyana"` | Tatyana - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:443](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L443) |
| `TESSA` | `"Tessa"` | Tessa - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:448](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L448) |
| `TIAN_TIAN` | `"Tian-Tian"` | Tian-Tian - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:453](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L453) |
| `VICKI` | `"Vicki"` | Vicki - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:458](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L458) |
| `VITORIA` | `"Vitoria"` | Vitoria - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:463](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L463) |
| `YELDA` | `"Yelda"` | Yelda - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:468](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L468) |
| `ZEINA` | `"Zeina"` | Zeina - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:473](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L473) |
| `ZHIYU` | `"Zhiyu"` | Zhiyu - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:478](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L478) |
| `ZUZANA` | `"Zuzana"` | Zuzana - Supported Text-to-Speech (TTS) voice. | [voice/lib/enums/TTSVoices.ts:483](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/TTSVoices.ts#L483) |

***

### WebsocketBitrate

Enum representing different bitrate options for audio in a WebSocket configuration.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `RATE_16000` | `"audio/l16;rate=16000"` | Audio bitrate at 16000 samples per second. | [voice/lib/enums/Endpoint/WebsocketBitrate.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/Endpoint/WebsocketBitrate.ts#L13) |
| `RATE_8000` | `"audio/l16;rate=8000"` | Audio bitrate at 8000 samples per second. | [voice/lib/enums/Endpoint/WebsocketBitrate.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/enums/Endpoint/WebsocketBitrate.ts#L8) |

## Classes

### Connect

Represents a Connect action in the Nexmo Call Control Object (NCCO) for making voice calls.

#### Implements

- `ConnectAction`
- `Serializable`

#### Constructors

##### new Connect()

```ts
new Connect(
   endpoint, 
   from?, 
   randomFromNumber?, 
   eventType?, 
   timeout?, 
   limit?, 
   machineDetection?, 
   eventUrl?, 
   eventMethod?, 
   ringbackTone?): Connect
```

Create a new Connect instance.

###### Parameters

###### endpoint

[`CallEndpoint`](./Vonage-Voice.md)

An array of CallEndpoint objects representing the endpoints to connect to in the call.

###### from?

`string`

The caller's phone number to display as the caller ID.

###### randomFromNumber?

`boolean`

Set to true to use a random phone number as the caller ID.

###### eventType?

`ConnectEventType`

The event type for call progress events.

###### timeout?

`number`

The timeout value in seconds.

###### limit?

`number`

The maximum number of concurrent calls.

###### machineDetection?

[`MachineDetection`](./Vonage-Voice.md)

The behavior when voicemail is detected.

###### eventUrl?

`string`

An array of event URLs.

###### eventMethod?

`string`

The HTTP method used for event callbacks.

###### ringbackTone?

`string`

The URL of the ringback tone audio file.

###### Returns

[`Connect`](./Vonage-Voice.md)

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:104](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L104)

#### Properties

##### action

```ts
action: CONNECT = NCCOActions.CONNECT;
```

The action type, which is always 'connect'.

###### Implementation of

`ConnectAction.action`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L15)

##### endpoint

```ts
endpoint: CallEndpoint[];
```

An array of CallEndpoint objects representing the endpoints to connect to in the call.

###### Param

An array of CallEndpoint objects
representing the endpoints to connect to in the call.

###### Implementation of

`ConnectAction.endpoint`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L23)

##### eventMethod?

```ts
optional eventMethod: string;
```

The HTTP method used to send event information to the event URL(s).

###### Param

The HTTP method used for event callbacks.

###### Implementation of

`ConnectAction.eventMethod`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L80)

##### eventType?

```ts
optional eventType: ConnectEventType;
```

The event type for call progress events sent to the specified event URL.

###### Param

The event type for call progress events.

###### Implementation of

`ConnectAction.eventType`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L45)

##### eventUrl?

```ts
optional eventUrl: string[];
```

An array of event URLs where call progress events are sent to. Multiple URLs can be specified.

###### Param

An array of event URLs.

###### Implementation of

`ConnectAction.eventUrl`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L73)

##### from?

```ts
optional from: string;
```

The caller's phone number to display as the caller ID.

###### Param

The caller's phone number to display as the caller ID.

###### Implementation of

`ConnectAction.from`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L30)

##### limit?

```ts
optional limit: number;
```

The maximum number of concurrent calls that can be handled by your application.

###### Param

The maximum number of concurrent calls.

###### Implementation of

`ConnectAction.limit`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L59)

##### machineDetection?

```ts
optional machineDetection: MachineDetection;
```

Configure the behavior when Vonage detects that the call is answered by voicemail.

###### Param

The behavior when voicemail is detected.

###### Implementation of

`ConnectAction.machineDetection`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:66](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L66)

##### randomFromNumber?

```ts
optional randomFromNumber: boolean;
```

Set to true to use a random phone number as the caller ID from the list of
numbers assigned to the current application.

###### Param

Set to true to use a random phone number as the caller ID.

###### Implementation of

`ConnectAction.randomFromNumber`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L38)

##### ringbackTone?

```ts
optional ringbackTone: string;
```

The URL of a ringback tone to play to the caller while waiting for the call to be answered.

###### Param

The URL of the ringback tone audio file.

###### Implementation of

`ConnectAction.ringbackTone`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:87](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L87)

##### timeout?

```ts
optional timeout: number;
```

The time in seconds that Vonage waits for the call to be answered before timing out.

###### Param

The timeout value in seconds.

###### Implementation of

`ConnectAction.timeout`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L52)

#### Methods

##### serializeToNCCO()

```ts
serializeToNCCO(): ConnectAction
```

Serialize the Connect action to a Nexmo Call Control Object (NCCO) format.

###### Returns

`ConnectAction`

- The serialized Connect action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Defined in

[voice/lib/classes/NCCO/Connect.ts:152](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Connect.ts#L152)

***

### Conversation

Represents a Conversation action in the Nexmo Call Control Object (NCCO) for managing audio conferences.

#### Implements

- `ConversationAction`
- `Serializable`

#### Constructors

##### new Conversation()

```ts
new Conversation(
   name, 
   musicOnHoldUrl?, 
   startOnEnter?, 
   endOnExit?, 
   record?, 
   canSpeak?, 
   canHear?, 
   mute?): Conversation
```

Create a new Conversation instance.

###### Parameters

###### name

`string`

The name of the conversation.

###### musicOnHoldUrl?

`string`

An array of music on hold URLs.

###### startOnEnter?

`boolean`

Set to true to start the conversation on participant enter.

###### endOnExit?

`boolean`

Set to true to end the conversation on last participant exit.

###### record?

`boolean`

Set to true to record the conversation.

###### canSpeak?

`string`[]

An array of participant IDs who can speak in the conversation.

###### canHear?

`string`[]

An array of participant IDs who can hear in the conversation.

###### mute?

`boolean`

Set to true to mute all participants in the conversation.

###### Returns

[`Conversation`](./Vonage-Voice.md)

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:82](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L82)

#### Properties

##### action

```ts
action: CONVERSATION = NCCOActions.CONVERSATION;
```

The action type, which is always 'conversation'.

###### Implementation of

`ConversationAction.action`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L12)

##### canHear?

```ts
optional canHear: string[];
```

An array of participant IDs (e.g., phone numbers) who can hear in the conversation.

###### Param

An array of participant IDs who can hear in the conversation.

###### Implementation of

`ConversationAction.canHear`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L61)

##### canSpeak?

```ts
optional canSpeak: string[];
```

An array of participant IDs (e.g., phone numbers) who can speak in the conversation.

###### Param

An array of participant IDs who can speak in the conversation.

###### Implementation of

`ConversationAction.canSpeak`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L54)

##### endOnExit?

```ts
optional endOnExit: boolean;
```

Set to true to end the conversation when the last participant exits.

###### Param

Set to true to end the conversation on last participant exit.

###### Implementation of

`ConversationAction.endOnExit`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L40)

##### musicOnHoldUrl?

```ts
optional musicOnHoldUrl: string[];
```

An array of URLs for music to be played while participants are on hold.

###### Param

An array of music on hold URLs.

###### Implementation of

`ConversationAction.musicOnHoldUrl`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L26)

##### mute?

```ts
optional mute: boolean;
```

Set to true to mute all participants in the conversation.

###### Param

Set to true to mute all participants in the conversation.

###### Implementation of

`ConversationAction.mute`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L68)

##### name

```ts
name: string;
```

The name of the conversation.

###### Param

The name of the conversation.

###### Implementation of

`ConversationAction.name`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L19)

##### record?

```ts
optional record: boolean;
```

Set to true to record the conversation.

###### Param

Set to true to record the conversation.

###### Implementation of

`ConversationAction.record`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L47)

##### startOnEnter?

```ts
optional startOnEnter: boolean;
```

Set to true to start the conversation when a participant enters.

###### Param

Set to true to start the conversation on participant enter.

###### Implementation of

`ConversationAction.startOnEnter`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L33)

#### Methods

##### serializeToNCCO()

```ts
serializeToNCCO(): ConversationAction
```

Serialize the Conversation action to a Nexmo Call Control Object (NCCO) format.

###### Returns

`ConversationAction`

- The serialized Conversation action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Defined in

[voice/lib/classes/NCCO/Conversation.ts:122](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Conversation.ts#L122)

***

### Input

Represents an Input action in the Nexmo Call Control Object (NCCO) for gathering user input.

#### Implements

- `InputAction`
- `Serializable`

#### Constructors

##### new Input()

```ts
new Input(
   dtmf?, 
   speech?, 
   eventUrl?, 
   eventMethod?): Input
```

Create a new Input instance.

###### Parameters

###### dtmf?

`DTMFSettings`

DTMF input settings.

###### speech?

`SpeechSettings`

Speech input settings.

###### eventUrl?

`string`

URL to send events to asynchronously.

###### eventMethod?

`string`

The HTTP method used to send events.

###### Returns

[`Input`](./Vonage-Voice.md)

###### Defined in

[voice/lib/classes/NCCO/Input.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Input.ts#L49)

#### Properties

##### action

```ts
action: INPUT = NCCOActions.INPUT;
```

The action type, which is always 'input'.

###### Implementation of

`InputAction.action`

###### Defined in

[voice/lib/classes/NCCO/Input.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Input.ts#L14)

##### dtmf?

```ts
optional dtmf: DTMFSettings;
```

DTMF input settings.

###### Implementation of

`InputAction.dtmf`

###### Defined in

[voice/lib/classes/NCCO/Input.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Input.ts#L24)

##### eventMethod?

```ts
optional eventMethod: string;
```

The HTTP method used to send events (e.g., 'POST' or 'GET').

###### Implementation of

`InputAction.eventMethod`

###### Defined in

[voice/lib/classes/NCCO/Input.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Input.ts#L39)

##### eventUrl?

```ts
optional eventUrl: string[] = [];
```

An array of URLs to send events to asynchronously.

###### Implementation of

`InputAction.eventUrl`

###### Defined in

[voice/lib/classes/NCCO/Input.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Input.ts#L34)

##### speech?

```ts
optional speech: SpeechSettings;
```

Speech input settings.

###### Implementation of

`InputAction.speech`

###### Defined in

[voice/lib/classes/NCCO/Input.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Input.ts#L29)

##### type

```ts
type: string[] = [];
```

An array of input types ('dtmf' and/or 'speech').

###### Implementation of

`InputAction.type`

###### Defined in

[voice/lib/classes/NCCO/Input.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Input.ts#L19)

#### Methods

##### serializeToNCCO()

```ts
serializeToNCCO(): InputAction
```

Serialize the Input action to a Nexmo Call Control Object (NCCO) format.

###### Returns

`InputAction`

- The serialized Input action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Defined in

[voice/lib/classes/NCCO/Input.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Input.ts#L85)

***

### NCCOBuilder

A builder class for creating Nexmo Call Control Objects (NCCOs).

#### Constructors

##### new NCCOBuilder()

```ts
new NCCOBuilder(): NCCOBuilder
```

###### Returns

[`NCCOBuilder`](./Vonage-Voice.md)

#### Properties

##### actions

```ts
protected actions: NCCOAction[] = [];
```

###### Defined in

[voice/lib/classes/NCCO/NCCOBuilder.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/NCCOBuilder.ts#L8)

#### Methods

##### addAction()

```ts
addAction(action): NCCOBuilder
```

Add an action to the NCCO builder.

###### Parameters

###### action

[`NCCOAction`](./Vonage-Voice.md)

The action to add to the NCCO.

###### Returns

[`NCCOBuilder`](./Vonage-Voice.md)

- The NCCO builder instance (for method chaining).

###### Defined in

[voice/lib/classes/NCCO/NCCOBuilder.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/NCCOBuilder.ts#L16)

##### build()

```ts
build(): NCCOAction[]
```

Build the NCCO by serializing the added actions.

###### Returns

[`NCCOAction`](./Vonage-Voice.md)[]

- The built NCCO, which is an array of actions.

###### Defined in

[voice/lib/classes/NCCO/NCCOBuilder.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/NCCOBuilder.ts#L31)

***

### Notify

Represents a Notify action in an NCCO.

#### Implements

- `NotifyAction`
- `Serializable`

#### Constructors

##### new Notify()

```ts
new Notify(
   payload, 
   eventUrl, 
   eventMethod?): Notify
```

Creates a new Notify action.

###### Parameters

###### payload

The payload data to send with the notification.

###### eventUrl

`string`

The URL where the notification events will be sent.

###### eventMethod?

`string`

The HTTP method for sending notification events (e.g., "POST").

###### Returns

[`Notify`](./Vonage-Voice.md)

###### Defined in

[voice/lib/classes/NCCO/Notify.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Notify.ts#L23)

#### Properties

##### action

```ts
action: NOTIFY = NCCOActions.NOTIFY;
```

The action type, which should be set to 'notify'.

###### Implementation of

`NotifyAction.action`

###### Defined in

[voice/lib/classes/NCCO/Notify.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Notify.ts#L9)

##### eventMethod?

```ts
optional eventMethod: string;
```

(Optional) The HTTP method used for sending the notification to the event URLs. If not specified, the default
HTTP method is used.

###### Implementation of

`NotifyAction.eventMethod`

###### Defined in

[voice/lib/classes/NCCO/Notify.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Notify.ts#L14)

##### eventUrl

```ts
eventUrl: string[];
```

An array of event URLs to which the notification will be sent.

###### Implementation of

`NotifyAction.eventUrl`

###### Defined in

[voice/lib/classes/NCCO/Notify.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Notify.ts#L13)

##### payload

```ts
payload: object;
```

The payload to be sent as part of the notification. It is a key-value pair object where the keys and values
are both strings.

###### Index Signature

 \[`key`: `string`\]: `string`

###### Implementation of

`NotifyAction.payload`

###### Defined in

[voice/lib/classes/NCCO/Notify.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Notify.ts#L10)

#### Methods

##### serializeToNCCO()

```ts
serializeToNCCO(): NotifyAction
```

Serialize the Notify action to an NCCO-compatible format.

###### Returns

`NotifyAction`

- The serialized Notify action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Defined in

[voice/lib/classes/NCCO/Notify.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Notify.ts#L41)

***

### ~~OutboundCallWithAnswerURL~~

Represents an outbound call with an answer URL.

#### Deprecated

This class is deprecated. Please update to use the CallWithAnswerURL type

#### Extends

- `OutboundCall`

#### Constructors

##### new OutboundCallWithAnswerURL()

```ts
new OutboundCallWithAnswerURL(
   answerUrl, 
   to, 
   from?): OutboundCallWithAnswerURL
```

Creates a new outbound call with an answer URL.

###### Parameters

###### answerUrl

`string`

The answer URL for the call.

###### to

[`CallEndpoint`](./Vonage-Voice.md)

The call endpoint to which the outbound call will be made.

###### from?

[`PhoneEndpoint`](./Vonage-Voice.md)

The phone endpoint object representing the caller's information.

###### Returns

[`OutboundCallWithAnswerURL`](./Vonage-Voice.md)

###### Overrides

`OutboundCall.constructor`

###### Defined in

[voice/lib/classes/OutboundCallWithAnswerURL.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCallWithAnswerURL.ts#L38)

#### Properties

##### ~~answer\_url~~

```ts
answer_url: string[];
```

The list of answer URLs.

###### Defined in

[voice/lib/classes/OutboundCallWithAnswerURL.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCallWithAnswerURL.ts#L22)

##### ~~answerUrl~~

```ts
answerUrl: string[];
```

The list of answer URLs.

###### Deprecated

Use `answer_url` instead.

###### Defined in

[voice/lib/classes/OutboundCallWithAnswerURL.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCallWithAnswerURL.ts#L29)

##### ~~eventMethod?~~

```ts
optional eventMethod: HttpMethod;
```

The HTTP method to use for event notifications (optional).

###### Inherited from

`OutboundCall.eventMethod`

###### Defined in

[voice/lib/classes/OutboundCall.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L39)

##### ~~eventUrl?~~

```ts
optional eventUrl: string[];
```

The list of event URLs (optional).

###### Inherited from

`OutboundCall.eventUrl`

###### Defined in

[voice/lib/classes/OutboundCall.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L34)

##### ~~from?~~

```ts
optional from: PhoneEndpoint;
```

The phone endpoint object representing the caller's information.

###### Inherited from

`OutboundCall.from`

###### Defined in

[voice/lib/classes/OutboundCall.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L24)

##### ~~lengthTimer?~~

```ts
optional lengthTimer: number;
```

The length timer for the call (optional).

###### Inherited from

`OutboundCall.lengthTimer`

###### Defined in

[voice/lib/classes/OutboundCall.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L49)

##### ~~machineDetection?~~

```ts
optional machineDetection: MachineDetectionBehavior;
```

The machine detection behavior (optional).

###### Inherited from

`OutboundCall.machineDetection`

###### Defined in

[voice/lib/classes/OutboundCall.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L44)

##### ~~randomFromNumber?~~

```ts
optional randomFromNumber: boolean;
```

Indicates whether to use a random from number (optional).

###### Inherited from

`OutboundCall.randomFromNumber`

###### Defined in

[voice/lib/classes/OutboundCall.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L29)

##### ~~ringingTimer?~~

```ts
optional ringingTimer: number;
```

The ringing timer for the call (optional).

###### Inherited from

`OutboundCall.ringingTimer`

###### Defined in

[voice/lib/classes/OutboundCall.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L54)

##### ~~to~~

```ts
to: CallEndpoint[];
```

The list of call endpoints to which the outbound call will be made.

###### Inherited from

`OutboundCall.to`

###### Defined in

[voice/lib/classes/OutboundCall.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L19)

***

### ~~OutboundCallWithNCCO~~

Represents an outbound call with NCCO (Nexmo Call Control Object).

#### Deprecated

This class is deprecated. Please update to use the CallWithNCCO type

#### Extends

- `OutboundCall`

#### Constructors

##### new OutboundCallWithNCCO()

```ts
new OutboundCallWithNCCO(
   ncco, 
   to, 
   from?): OutboundCallWithNCCO
```

Creates a new outbound call with NCCO.

###### Parameters

###### ncco

[`NCCOAction`](./Vonage-Voice.md)[]

The NCCO actions for the call.

###### to

[`CallEndpoint`](./Vonage-Voice.md)

The call endpoint to which the outbound call will be made.

###### from?

[`PhoneEndpoint`](./Vonage-Voice.md)

The phone endpoint object representing the caller's information.

###### Returns

[`OutboundCallWithNCCO`](./Vonage-Voice.md)

###### Overrides

`OutboundCall.constructor`

###### Defined in

[voice/lib/classes/OutboundCallWithNCCO.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCallWithNCCO.ts#L30)

#### Properties

##### ~~eventMethod?~~

```ts
optional eventMethod: HttpMethod;
```

The HTTP method to use for event notifications (optional).

###### Inherited from

`OutboundCall.eventMethod`

###### Defined in

[voice/lib/classes/OutboundCall.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L39)

##### ~~eventUrl?~~

```ts
optional eventUrl: string[];
```

The list of event URLs (optional).

###### Inherited from

`OutboundCall.eventUrl`

###### Defined in

[voice/lib/classes/OutboundCall.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L34)

##### ~~from?~~

```ts
optional from: PhoneEndpoint;
```

The phone endpoint object representing the caller's information.

###### Inherited from

`OutboundCall.from`

###### Defined in

[voice/lib/classes/OutboundCall.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L24)

##### ~~lengthTimer?~~

```ts
optional lengthTimer: number;
```

The length timer for the call (optional).

###### Inherited from

`OutboundCall.lengthTimer`

###### Defined in

[voice/lib/classes/OutboundCall.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L49)

##### ~~machineDetection?~~

```ts
optional machineDetection: MachineDetectionBehavior;
```

The machine detection behavior (optional).

###### Inherited from

`OutboundCall.machineDetection`

###### Defined in

[voice/lib/classes/OutboundCall.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L44)

##### ~~ncco~~

```ts
ncco: NCCOAction[];
```

The list of NCCO actions.

###### Defined in

[voice/lib/classes/OutboundCallWithNCCO.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCallWithNCCO.ts#L21)

##### ~~randomFromNumber?~~

```ts
optional randomFromNumber: boolean;
```

Indicates whether to use a random from number (optional).

###### Inherited from

`OutboundCall.randomFromNumber`

###### Defined in

[voice/lib/classes/OutboundCall.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L29)

##### ~~ringingTimer?~~

```ts
optional ringingTimer: number;
```

The ringing timer for the call (optional).

###### Inherited from

`OutboundCall.ringingTimer`

###### Defined in

[voice/lib/classes/OutboundCall.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L54)

##### ~~to~~

```ts
to: CallEndpoint[];
```

The list of call endpoints to which the outbound call will be made.

###### Inherited from

`OutboundCall.to`

###### Defined in

[voice/lib/classes/OutboundCall.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/OutboundCall.ts#L19)

***

### Record

Represents a Record action in an NCCO.

#### Implements

- `RecordAction`

#### Constructors

##### new Record()

```ts
new Record(
   format?, 
   split?, 
   channels?, 
   endOnSilence?, 
   endOnKey?, 
   timeout?, 
   beepStart?, 
   eventUrl?, 
   eventMethod?): Record
```

Creates a new Record action.

###### Parameters

###### format?

[`RecordingFormat`](./Vonage-Voice.md)

The recording format (e.g., "mp3", "wav").

###### split?

`string`

The split type for recording (should be "conversation").

###### channels?

`number`

The number of audio channels (1 to 32).

###### endOnSilence?

`number`

The duration of silence (in seconds) to end the recording (3 to 10 seconds).

###### endOnKey?

`string`

The DTMF key that ends the recording (e.g., "0", "*", "#").

###### timeout?

`number`

The maximum recording duration in seconds (3 to 7200 seconds).

###### beepStart?

`boolean`

Whether to play a beep before recording starts.

###### eventUrl?

`string`

The URL where recording events will be sent.

###### eventMethod?

`string`

The HTTP method for sending recording events (e.g., "POST").

###### Returns

[`Record`](./Vonage-Voice.md)

###### Defined in

[voice/lib/classes/NCCO/Record.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L72)

#### Properties

##### action

```ts
action: RECORD = NCCOActions.RECORD;
```

The action type for the Record action.

###### Implementation of

`RecordAction.action`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L12)

##### beepStart?

```ts
optional beepStart: boolean;
```

Whether to play a beep before recording starts.

###### Implementation of

`RecordAction.beepStart`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L47)

##### eventMethod?

```ts
optional eventMethod: string;
```

The HTTP method for sending recording events (e.g., "POST").

###### Implementation of

`RecordAction.eventMethod`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L57)

##### eventUrl?

```ts
optional eventUrl: string[];
```

The URL where recording events will be sent.

###### Implementation of

`RecordAction.eventUrl`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L52)

##### format?

```ts
optional format: RecordingFormat;
```

The recording format (e.g., "mp3", "wav").

###### Implementation of

`RecordAction.format`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L17)

##### wrappedChannels?

```ts
protected optional wrappedChannels: number;
```

The number of audio channels (1 to 32).

###### Defined in

[voice/lib/classes/NCCO/Record.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L27)

##### wrappedEndOnKey?

```ts
protected optional wrappedEndOnKey: string;
```

The DTMF key that ends the recording (e.g., "0", "*", "#").

###### Defined in

[voice/lib/classes/NCCO/Record.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L37)

##### wrappedEndOnSilence?

```ts
protected optional wrappedEndOnSilence: number;
```

The duration of silence (in seconds) to end the recording (3 to 10 seconds).

###### Defined in

[voice/lib/classes/NCCO/Record.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L32)

##### wrappedSplit?

```ts
protected optional wrappedSplit: string;
```

The split type for recording (always "conversation").

###### Defined in

[voice/lib/classes/NCCO/Record.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L22)

##### wrappedTimeOut?

```ts
protected optional wrappedTimeOut: number;
```

The maximum recording duration in seconds (3 to 7200 seconds).

###### Defined in

[voice/lib/classes/NCCO/Record.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L42)

#### Accessors

##### channels

###### Get Signature

```ts
get channels(): undefined | number
```

Getter for the number of audio channels.

###### Returns

`undefined` \| `number`

- The current number of audio channels.

###### Set Signature

```ts
set channels(channels): void
```

Setter for the number of audio channels.

###### Throws

- If the channel value is invalid or split is not set to "conversation."

###### Parameters

###### channels

`number`

The number of audio channels (1 to 32).

###### Returns

`void`

###### Implementation of

`RecordAction.channels`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:117](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L117)

##### endOnKey

###### Get Signature

```ts
get endOnKey(): undefined | string
```

Getter for the character that signals the end of recording.

###### Returns

`undefined` \| `string`

- The character that signals the end of recording.

###### Set Signature

```ts
set endOnKey(character): void
```

Setter for the DTMF key that ends the recording.

###### Throws

- If the character is not a valid DTMF key.

###### Parameters

###### character

`string`

The DTMF key that ends the recording (e.g., "0", "*", "#").

###### Returns

`void`

###### Implementation of

`RecordAction.endOnKey`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:146](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L146)

##### endOnSilence

###### Get Signature

```ts
get endOnSilence(): undefined | number
```

Getter for the duration of silence (in seconds) that signals the end of recording.

###### Returns

`undefined` \| `number`

- The duration of silence (in seconds) that signals the end of recording.

###### Set Signature

```ts
set endOnSilence(numSeconds): void
```

Setter for the duration of silence to end the recording.

###### Throws

- If the duration value is out of the valid range.

###### Parameters

###### numSeconds

`number`

The duration of silence in seconds (3 to 10 seconds).

###### Returns

`void`

###### Implementation of

`RecordAction.endOnSilence`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:170](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L170)

##### split

###### Get Signature

```ts
get split(): "conversation"
```

Getter for the recording split type.

###### Returns

`"conversation"`

- The recording split type, which is always 'conversation'.

###### Set Signature

```ts
set split(splitType): void
```

Setter for the recording split type.

###### Throws

- Throws an error if the splitType is not 'conversation'.

###### Parameters

###### splitType

`string`

The recording split type. Must be set to 'conversation'.

###### Returns

`void`

###### Implementation of

`RecordAction.split`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:195](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L195)

##### timeout

###### Get Signature

```ts
get timeout(): undefined | number
```

Getter for the recording timeout duration in seconds.

###### Returns

`undefined` \| `number`

- The recording timeout duration in seconds.

###### Set Signature

```ts
set timeout(seconds): void
```

Setter for the recording timeout.

###### Throws

- If the timeout value is out of the valid range.

###### Parameters

###### seconds

`number`

The maximum recording duration in seconds (3 to 7200 seconds).

###### Returns

`void`

###### Defined in

[voice/lib/classes/NCCO/Record.ts:218](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L218)

#### Methods

##### serializeToNCCO()

```ts
serializeToNCCO(): RecordAction
```

Serializes the Record action to NCCO format.

###### Returns

`RecordAction`

- The serialized Record action.

###### Defined in

[voice/lib/classes/NCCO/Record.ts:243](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Record.ts#L243)

***

### Stream

Represents a Stream action in a Nexmo Call Control Object (NCCO).

This action allows streaming audio into the call.

#### Implements

- `StreamAction`
- `Serializable`

#### Constructors

##### new Stream()

```ts
new Stream(
   streamUrl, 
   level?, 
   bargeIn?, 
   loop?): Stream
```

Creates a new Stream action.

###### Parameters

###### streamUrl

`string`

The URL of the audio stream.

###### level?

`number`

The audio level at which to play the stream (optional).

###### bargeIn?

`boolean`

Indicates whether the stream should allow barge-in (optional).

###### loop?

`number`

The number of times to loop the audio (optional).

###### Returns

[`Stream`](./Vonage-Voice.md)

###### Defined in

[voice/lib/classes/NCCO/Stream.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Stream.ts#L44)

#### Properties

##### action

```ts
action: STREAM = NCCOActions.STREAM;
```

The action type for this NCCO action.

###### Implementation of

`StreamAction.action`

###### Defined in

[voice/lib/classes/NCCO/Stream.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Stream.ts#L14)

##### bargeIn?

```ts
optional bargeIn: boolean;
```

Indicates whether the stream should allow barge-in (optional).

###### Implementation of

`StreamAction.bargeIn`

###### Defined in

[voice/lib/classes/NCCO/Stream.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Stream.ts#L29)

##### level?

```ts
optional level: number;
```

The audio level at which to play the stream (optional).

###### Implementation of

`StreamAction.level`

###### Defined in

[voice/lib/classes/NCCO/Stream.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Stream.ts#L24)

##### loop?

```ts
optional loop: number;
```

The number of times to loop the audio (optional).

###### Implementation of

`StreamAction.loop`

###### Defined in

[voice/lib/classes/NCCO/Stream.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Stream.ts#L34)

##### streamUrl

```ts
streamUrl: string[];
```

An array of stream URLs to play audio from.

###### Implementation of

`StreamAction.streamUrl`

###### Defined in

[voice/lib/classes/NCCO/Stream.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Stream.ts#L19)

#### Methods

##### serializeToNCCO()

```ts
serializeToNCCO(): StreamAction
```

Serializes the Stream action to a Nexmo Call Control Object (NCCO).

###### Returns

`StreamAction`

- The serialized Stream action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Defined in

[voice/lib/classes/NCCO/Stream.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Stream.ts#L68)

***

### Talk

Represents a Talk action in a Nexmo Call Control Object (NCCO).

This action allows the text-to-speech (TTS) synthesis of spoken words in the call.

#### Implements

- `TalkAction`
- `Serializable`

#### Constructors

##### new Talk()

```ts
new Talk(
   text, 
   bargeIn?, 
   loop?, 
   level?, 
   language?, 
   style?, 
   premium?): Talk
```

Creates a new Talk action.

###### Parameters

###### text

`string`

The text to be spoken during the call.

###### bargeIn?

`boolean`

Indicates whether the talk action allows barge-in (optional).

###### loop?

`number`

The number of times to loop the speech (optional).

###### level?

`string`

The audio level at which to play the speech (optional).

###### language?

`string`

The language for the text-to-speech synthesis (optional).

###### style?

`string`

The speech style (optional).

###### premium?

`boolean`

Indicates whether to use premium text-to-speech (optional).

###### Returns

[`Talk`](./Vonage-Voice.md)

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L62)

#### Properties

##### action

```ts
action: TALK = NCCOActions.TALK;
```

The action type for this NCCO action.

###### Implementation of

`TalkAction.action`

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L14)

##### bargeIn?

```ts
optional bargeIn: boolean;
```

Indicates whether the talk action allows barge-in (optional).

###### Implementation of

`TalkAction.bargeIn`

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L24)

##### language?

```ts
optional language: string;
```

The language for the text-to-speech synthesis (optional).

###### Implementation of

`TalkAction.language`

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L39)

##### level?

```ts
optional level: string;
```

The audio level at which to play the speech (optional).

###### Implementation of

`TalkAction.level`

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L34)

##### loop?

```ts
optional loop: number;
```

The number of times to loop the speech (optional).

###### Implementation of

`TalkAction.loop`

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L29)

##### premium?

```ts
optional premium: boolean;
```

Indicates whether to use premium text-to-speech (optional).

###### Implementation of

`TalkAction.premium`

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L49)

##### style?

```ts
optional style: string;
```

The speech style (optional).

###### Implementation of

`TalkAction.style`

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L44)

##### text

```ts
text: string;
```

The text to be spoken during the call.

###### Implementation of

`TalkAction.text`

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L19)

#### Methods

##### serializeToNCCO()

```ts
serializeToNCCO(): TalkAction
```

Serializes the Talk action to a Nexmo Call Control Object (NCCO).

###### Returns

`TalkAction`

- The serialized Talk action.

###### Implementation of

`Serializable.serializeToNCCO`

###### Defined in

[voice/lib/classes/NCCO/Talk.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/classes/NCCO/Talk.ts#L98)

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

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Voice()

```ts
new Voice(credentials, options?): Voice
```

Creates a new instance of the Client.

###### Parameters

###### credentials

The authentication credentials or an authentication instance.

[`AuthInterface`](./Vonage%20Auth/globals.md#authinterface) | [`AuthParams`](../Vonage%20Auth#authparams)

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`Voice`](./Vonage-Voice.md)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

###### Defined in

server-client/dist/lib/client.d.ts:35

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

###### Defined in

server-client/dist/lib/client.d.ts:24

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.JWT;
```

The type of authentication used for the client's requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

###### Defined in

[voice/lib/voice.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L73)

##### config

```ts
protected config: ConfigParams;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

###### Defined in

server-client/dist/lib/client.d.ts:28

##### transformers

```ts
static transformers: object;
```

Static property containing utility transformers.

###### camelCaseObjectKeys

```ts
camelCaseObjectKeys: PartialTransformFunction;
```

###### kebabCaseObjectKeys

```ts
kebabCaseObjectKeys: PartialTransformFunction;
```

###### omit()

```ts
omit: (keys, obj) => TransformedObject;
```

###### Parameters

###### keys

`string`[]

###### obj

[`ObjectToTransform`](./Vonage%20Server%20Client#objecttotransform)

###### Returns

[`TransformedObject`](./Vonage%20Server%20Client#transformedobject)

###### snakeCaseObjectKeys

```ts
snakeCaseObjectKeys: PartialTransformFunction;
```

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client#transformers)

###### Defined in

server-client/dist/lib/client.d.ts:11

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client#addauthenticationtorequest)

###### Defined in

server-client/dist/lib/client.d.ts:43

##### addBasicAuthToRequest()

```ts
protected addBasicAuthToRequest(request): Promise<VetchOptions>
```

Adds basic authentication headers to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addBasicAuthToRequest`](../Vonage%20Server%20Client#addbasicauthtorequest)

###### Defined in

server-client/dist/lib/client.d.ts:71

##### addJWTToRequest()

```ts
protected addJWTToRequest(request): Promise<VetchOptions>
```

Adds a JWT to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addJWTToRequest`](../Vonage%20Server%20Client#addjwttorequest)

###### Defined in

server-client/dist/lib/client.d.ts:64

##### addQueryKeySecretToRequest()

```ts
protected addQueryKeySecretToRequest(request): Promise<VetchOptions>
```

Adds API key and secret to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequest`](../Vonage%20Server%20Client#addquerykeysecrettorequest)

###### Defined in

server-client/dist/lib/client.d.ts:57

##### addQueryKeySecretToRequestBody()

```ts
protected addQueryKeySecretToRequestBody(request): Promise<VetchOptions>
```

Adds API key and secret to the request body.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequestBody`](../Vonage%20Server%20Client#addquerykeysecrettorequestbody)

###### Defined in

server-client/dist/lib/client.d.ts:50

##### callAction()

```ts
protected callAction(
   uuid, 
   action, 
destination?): Promise<void>
```

Send a call action to a specific call identified by its UUID.

###### Parameters

###### uuid

`string`

The UUID of the call to which the action should be applied.

###### action

`string`

The action to perform on the call (e.g., 'hangup', 'mute', 'unmute').

###### destination?

`NCCODestination`

The destination details for transfer actions.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call action has been successfully executed.

###### Example

```ts
await voiceClient.callAction(CALL_UUID, 'mute');
```

###### Defined in

[voice/lib/voice.ts:601](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L601)

##### createOutboundCall()

```ts
createOutboundCall(call): Promise<CallResult>
```

Initiates an outbound call with the specified configuration.

###### Parameters

###### call

[`OutboundCall`](./Vonage-Voice.md)

The configuration for the outbound call.

###### Returns

`Promise`\<[`CallResult`](./Vonage-Voice.md)\>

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

###### Defined in

[voice/lib/voice.ts:239](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L239)

##### downloadRecording()

```ts
downloadRecording(file, path): Promise<void>
```

Download the recording of a call to the specified file path.

###### Parameters

###### file

`string`

The name of the recording file to download.

###### path

`string`

The local file path where the recording will be saved.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the recording has been successfully downloaded.

###### Example

```ts
await voiceClient.downloadRecording(RECORDING_UUID, './recording.mp3');
```

###### Defined in

[voice/lib/voice.ts:560](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L560)

##### downloadTranscription()

```ts
downloadTranscription(file, path): Promise<void>
```

Download the transcription of a call to the specified file path.

###### Parameters

###### file

`string`

The name of the transcription file to download.

###### path

`string`

The local file path where the transcription will be saved.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the transcription has been successfully downloaded.

###### Example

```ts
await voiceClient.downloadTranscription(TRANSCRIPTION_UUID, './transcription.txt');
```

###### Defined in

[voice/lib/voice.ts:580](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L580)

##### earmuffCall()

```ts
earmuffCall(uuid): Promise<void>
```

Places a call on earmuff, muting the audio for all participants except the user.

###### Parameters

###### uuid

`string`

The UUID of the call to earmuff.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully earmuffed.

###### Example

```ts
await voiceClient.earmuffCall(CALL_UUID);
```

###### Defined in

[voice/lib/voice.ts:529](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L529)

##### getAllCalls()

```ts
getAllCalls(params): AsyncGenerator<CallDetail, void & CommonCallFields & BasicCallDetail & object, undefined>
```

Retrieves details of all calls using pagination.

###### Parameters

###### params

[`GetCallDetailsParameters`](./Vonage-Voice.md) = `{}`

Optional parameters for filtering and pagination.

###### Returns

`AsyncGenerator`\<[`CallDetail`](./Vonage-Voice.md) & `object`, `undefined`\>

An async generator that yields call details or void when there are no more results.

###### Example

```ts
for await (const call of voiceClient.getAllCalls()) {
  console.log(call.startTime);
}
```

###### Defined in

[voice/lib/voice.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L88)

##### getCall()

```ts
getCall(uuid): Promise<CallDetail>
```

Retrieves detailed information about a specific call using its UUID.

###### Parameters

###### uuid

`string`

The UUID of the call to retrieve details for.

###### Returns

`Promise`\<[`CallDetail`](./Vonage-Voice.md)\>

A promise that resolves to detailed information about the call.

###### Example

```ts
const call = await voiceClient.getCall('CALL_UUID');
console.log(call.startTime);
```

###### Defined in

[voice/lib/voice.ts:195](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L195)

##### getCallsPage()

```ts
getCallsPage(params): Promise<CallPageResponse>
```

Retrieves a page of call details based on the specified parameters.

###### Parameters

###### params

[`GetCallDetailsParameters`](./Vonage-Voice.md)

Optional parameters for filtering and pagination.

###### Returns

`Promise`\<[`CallPageResponse`](./Vonage-Voice.md)\>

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

###### Defined in

[voice/lib/voice.ts:147](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L147)

##### getConfig()

```ts
getConfig(): ConfigParams
```

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

###### Defined in

server-client/dist/lib/client.d.ts:36

##### hangupCall()

```ts
hangupCall(uuid): Promise<void>
```

Hang up an active call.

###### Parameters

###### uuid

`string`

The UUID of the call to hang up.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully hung up.

###### Example

```ts
await voiceClient.hangupCall(CALL_UUID);
```

###### Defined in

[voice/lib/voice.ts:484](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L484)

##### muteCall()

```ts
muteCall(uuid): Promise<void>
```

Mute an active call.

###### Parameters

###### uuid

`string`

The UUID of the call to mute.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully muted.

###### Example

```ts
await voiceClient.muteCall(CALL_UUID);
```

###### Defined in

[voice/lib/voice.ts:499](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L499)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Parses the response based on its content type.

###### Type Parameters

• **T**

The expected type of the parsed response data.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

###### response

`Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`parseResponse`](../Vonage%20Server%20Client#parseresponse)

###### Defined in

server-client/dist/lib/client.d.ts:168

##### playDTMF()

```ts
playDTMF(uuid, digits): Promise<CallUpdateResult>
```

Plays DTMF (Dual-Tone Multi-Frequency) tones on an active call.

###### Parameters

###### uuid

`string`

The UUID of the call on which to play DTMF tones.

###### digits

`string`

The DTMF tones to play.

###### Returns

`Promise`\<[`CallUpdateResult`](./Vonage-Voice.md)\>

A promise that resolves to the result of playing DTMF tones on the call.

###### Example

```ts
const result = await voiceClient.playDTMF('CALL_UUID', '1234');
console.log(result.status);
```

###### Defined in

[voice/lib/voice.ts:292](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L292)

##### playTTS()

```ts
playTTS(uuid, action): Promise<CallUpdateResult>
```

Plays text-to-speech (TTS) audio on an active call.

###### Parameters

###### uuid

`string`

The UUID of the call on which to play TTS audio.

###### action

`TalkAction`

The TTS action configuration.

###### Returns

`Promise`\<[`CallUpdateResult`](./Vonage-Voice.md)\>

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

###### Defined in

[voice/lib/voice.ts:323](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L323)

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

Prepares the body for the request based on the content type.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareBody`](../Vonage%20Server%20Client#preparebody)

###### Defined in

server-client/dist/lib/client.d.ts:158

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareRequest`](../Vonage%20Server%20Client#preparerequest)

###### Defined in

server-client/dist/lib/client.d.ts:151

##### search()

```ts
search(filter?): Promise<CallPageResponse>
```

Searches for call details based on the provided filter.

###### Parameters

###### filter?

[`GetCallDetailsParameters`](./Vonage-Voice.md)

Optional filter criteria to narrow down the search.

###### Returns

`Promise`\<[`CallPageResponse`](./Vonage-Voice.md)\>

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

###### Defined in

[voice/lib/voice.ts:179](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L179)

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Sends a DELETE request to the specified URL.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client#senddeleterequest)

###### Defined in

server-client/dist/lib/client.d.ts:78

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request with form data to the specified URL.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the POST request.

###### payload?

`Record`\<`string`, `undefined` \| `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client#sendformsubmitrequest)

###### Defined in

server-client/dist/lib/client.d.ts:86

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Sends a GET request to the specified URL with optional query parameters.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the GET request.

###### queryParams?

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendGetRequest`](../Vonage%20Server%20Client#sendgetrequest)

###### Defined in

server-client/dist/lib/client.d.ts:94

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PATCH request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the PATCH request.

###### payload?

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client#sendpatchrequest)

###### Defined in

server-client/dist/lib/client.d.ts:104

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the POST request.

###### payload?

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPostRequest`](../Vonage%20Server%20Client#sendpostrequest)

###### Defined in

server-client/dist/lib/client.d.ts:114

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PUT request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the PUT request.

###### payload?

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPutRequest`](../Vonage%20Server%20Client#sendputrequest)

###### Defined in

server-client/dist/lib/client.d.ts:124

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type Parameters

• **T**

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequest`](../Vonage%20Server%20Client#sendrequest)

###### Defined in

server-client/dist/lib/client.d.ts:144

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type Parameters

• **T**

###### Parameters

###### method

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

`POST` | `PUT` | `PATCH`

###### url

`string`

The URL endpoint for the request.

###### payload?

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client#sendrequestwithdata)

###### Defined in

server-client/dist/lib/client.d.ts:135

##### stopStreamAudio()

```ts
stopStreamAudio(uuid): Promise<CallUpdateResult>
```

Stop streaming audio to an active call.

###### Parameters

###### uuid

`string`

The UUID of the call from which to stop streaming audio.

###### Returns

`Promise`\<[`CallUpdateResult`](./Vonage-Voice.md)\>

A promise that resolves to the result of stopping audio streaming to the call.

###### Example

```ts
const result = await voiceClient.stopStreamAudio(CALL_UUID);
console.log(result.message);
```

###### Defined in

[voice/lib/voice.ts:416](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L416)

##### stopTTS()

```ts
stopTTS(uuid): Promise<CallUpdateResult>
```

Stops any ongoing text-to-speech (TTS) audio playback on an active call.

###### Parameters

###### uuid

`string`

The UUID of the call on which to stop TTS audio playback.

###### Returns

`Promise`\<[`CallUpdateResult`](./Vonage-Voice.md)\>

A promise that resolves to the result of stopping TTS audio playback on the call.

###### Example

```ts
const result = await voiceClient.stopTTS(CALL_UUID);
console.log(result.status);
```

###### Defined in

[voice/lib/voice.ts:356](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L356)

##### streamAudio()

```ts
streamAudio(
   uuid, 
   url, 
   loop?, 
volumeLevel?): Promise<UpdateCallResponse>
```

Stream audio to an active call, allowing you to play audio files or live audio streams.

###### Parameters

###### uuid

`string`

The UUID of the call to which to stream audio.

###### url

`string`

The URL of the audio stream to play.

###### loop?

`number` = `1`

The number of times to loop the audio stream (default is 1).

###### volumeLevel?

`number` = `0.0`

The volume level of the audio stream (0.0 to 1.0, default is 0.0).

###### Returns

`Promise`\<[`UpdateCallResponse`](./Vonage-Voice.md)\>

A promise that resolves to the result of streaming audio to the call.

###### Example

```ts
const result = await voiceClient.streamAudio(CALL_UUID, 'https://example.com/audio.mp3');
console.log(result.message);
```

###### Defined in

[voice/lib/voice.ts:383](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L383)

##### transferCallWithNCCO()

```ts
transferCallWithNCCO(uuid, ncco): Promise<void>
```

Transfer an active call to a new destination using a Nexmo Call Control Object (NCCO).

###### Parameters

###### uuid

`string`

The UUID of the call to transfer.

###### ncco

[`NCCOAction`](./Vonage-Voice.md)[]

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

###### Defined in

[voice/lib/voice.ts:445](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L445)

##### transferCallWithURL()

```ts
transferCallWithURL(uuid, url): Promise<void>
```

Transfer an active call to a new destination using a URL.

###### Parameters

###### uuid

`string`

The UUID of the call to transfer.

###### url

`string`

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

###### Defined in

[voice/lib/voice.ts:467](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L467)

##### unearmuffCall()

```ts
unearmuffCall(uuid): Promise<void>
```

Remove an earmuff from a call, allowing all participants to hear each other again.

###### Parameters

###### uuid

`string`

The UUID of the call to unearmuff.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully unearmuffed.

###### Example

```ts
await voiceClient.unearmuffCall(CALL_UUID);
```

###### Defined in

[voice/lib/voice.ts:544](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L544)

##### unmuteCall()

```ts
unmuteCall(uuid): Promise<void>
```

Unmute a muted call, allowing audio to be transmitted again.

###### Parameters

###### uuid

`string`

The UUID of the call to unmute.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully unmuted.

###### Example

```ts
await voiceClient.unmuteCall(CALL_UUID);
```

###### Defined in

[voice/lib/voice.ts:514](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/voice.ts#L514)

## Interfaces

### NCCOTransfer

Represents a Nexmo Call Control Object (NCCO) transfer action.

#### Properties

##### action

```ts
action: string;
```

The action type, which is 'transfer'.

###### Defined in

[voice/lib/interfaces/NCCO/Transfer.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/Transfer.ts#L10)

##### destination

```ts
destination: object;
```

The destination of the transfer, including the type and NCCO actions.

###### ncco

```ts
ncco: NCCOAction[];
```

The NCCO actions to be executed at the destination.

###### type

```ts
type: string;
```

The type of destination, which is 'ncco'.

###### Defined in

[voice/lib/interfaces/NCCO/Transfer.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/Transfer.ts#L15)

***

### URLTransfer

Represents a Nexmo Call Control Object (NCCO) URL transfer action.

#### Properties

##### action

```ts
action: string;
```

The action type, which is 'transfer'.

###### Defined in

[voice/lib/interfaces/NCCO/Transfer.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/Transfer.ts#L35)

##### destination

```ts
destination: object;
```

The destination of the transfer, including the type and URL.

###### type

```ts
type: string;
```

The type of destination, which is 'url'.

###### url

```ts
url: string[];
```

The URL to which the call will be transferred.

###### Defined in

[voice/lib/interfaces/NCCO/Transfer.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/Transfer.ts#L40)

## Type Aliases

### Action

```ts
type Action: NCCOAction;
```

Represents a Nexmo Call Control Object (NCCO) action that defines the behavior of a call.
This type is an alias for the `NCCOAction` type.

#### Defined in

[voice/lib/types/NCCO/Action.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/NCCO/Action.ts#L7)

***

### AdvancedMachineDetection

```ts
type AdvancedMachineDetection: object;
```

Represents advanced settings for machine detection during a call, including
behavior, mode, and optional beep timeout.

#### Type declaration

##### beepTimeout?

```ts
optional beepTimeout: number;
```

(Optional) The timeout duration (in seconds) for detecting a beep during
machine detection.

##### behavior

```ts
behavior: MachineDetectionBehavior;
```

The behavior to follow when machine detection occurs.

##### mode

```ts
mode: AdvancedMachineDetectionMode;
```

The mode of advanced machine detection.

#### Defined in

[voice/lib/types/AdvancedMachineDetection.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/AdvancedMachineDetection.ts#L10)

***

### BasicCallDetail

```ts
type BasicCallDetail: object;
```

Represents basic details of a call, including its UUID, conversation UUID, duration, and status.

#### Type declaration

##### conversationUUID

```ts
conversationUUID: string;
```

The UUID of the conversation associated with the call.

##### duration

```ts
duration: string;
```

The duration of the call in a string format.

##### status

```ts
status: CallStatus;
```

The status of the call, indicating its current state.

##### uuid

```ts
uuid: string;
```

The UUID of the call.

#### Defined in

[voice/lib/types/BasicCallDetail.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/BasicCallDetail.ts#L6)

***

### CallDetail

```ts
type CallDetail: CommonCallFields & BasicCallDetail & object;
```

Represents detailed information about a call, including common call fields, call direction, rate, price, start time,
end time, and network information.

#### Type declaration

##### direction

```ts
direction: CallDirection;
```

The direction of the call, indicating whether it is inbound or outbound.

##### endTime

```ts
endTime: string;
```

The end time of the call in a string format.

##### network

```ts
network: string;
```

The network information related to the call.

##### price

```ts
price: string;
```

The price of the call in a string format.

##### rate

```ts
rate: string;
```

The rate associated with the call in a string format.

##### startTime

```ts
startTime: string;
```

The start time of the call in a string format.

#### Defined in

[voice/lib/types/CallDetail.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/CallDetail.ts#L9)

***

### CallDetailResponse

```ts
type CallDetailResponse: object & Omit<CallDetail, 
  | "conversationUUID"
  | "startTime"
  | "endTime"
  | "to"
  | "from"> & APILinks;
```

Represents the response for retrieving call details.

#### Type declaration

##### conversation\_uuid

```ts
conversation_uuid: string;
```

The UUID of the conversation associated with the call.

##### end\_time

```ts
end_time: string;
```

The end time of the call.

##### start\_time

```ts
start_time: string;
```

The start time of the call.

##### to

```ts
to: CallEndpointResponse;
```

Information about the recipient (callee) of the call.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Responses/CallDetailResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Responses/CallDetailResponse.ts#L12)

***

### CallEndpoint

```ts
type CallEndpoint: WebsocketEndpoint | PhoneEndpoint | SIPEndpoint | VBCEndpoint;
```

Represents a call endpoint, which can be of different types such as Phone, SIP, VBC, or Websocket.
This type can be used to specify the destination for an outbound call.

#### Defined in

[voice/lib/types/Endpoint/CallEndpoint.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Endpoint/CallEndpoint.ts#L10)

***

### ~~CallEndpointObject~~

```ts
type CallEndpointObject: CallEndpoint;
```

#### Deprecated

This interface is deprecated. Please update to use the CallEndpoint type

#### Defined in

[voice/lib/interfaces/Endpoint/CallEndpointObject.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/Endpoint/CallEndpointObject.ts#L11)

***

### CallEndpointResponse

```ts
type CallEndpointResponse: PhoneEndpoint | WebsocketEndpoint | SIPEndpoint | VBCEndpoint;
```

Represents the response for a call endpoint, which can be one of the following:
- Phone endpoint
- Websocket endpoint
- SIP endpoint
- VBC (Vonage Business Cloud) endpoint

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Responses/CallEndpointResponse.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Responses/CallEndpointResponse.ts#L19)

***

### ~~CallListFilter~~

```ts
type CallListFilter: object & GetCallDetailsParameters;
```

#### Type declaration

##### ~~conversation\_uuid?~~

```ts
optional conversation_uuid: string;
```

##### ~~date\_end?~~

```ts
optional date_end: string;
```

##### ~~date\_start?~~

```ts
optional date_start: string;
```

##### ~~page\_size?~~

```ts
optional page_size: string;
```

##### ~~record\_index?~~

```ts
optional record_index: string;
```

#### Deprecated

Pelease use GetCallDetailsParameters instead

#### Defined in

[voice/lib/types/Parameters/CallListFilter.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/CallListFilter.ts#L6)

***

### CallPageResponse

```ts
type CallPageResponse: object & APILinks;
```

Represents the response for a page of call details, including information
about the page itself and an array of call details.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

An embedded object containing an array of call details.

###### \_embedded.calls

```ts
_embedded.calls: CallDetailResponse[];
```

An array of call details.

##### count

```ts
count: number;
```

The total count of call details in the response.

##### page\_size

```ts
page_size: number;
```

The number of call details per page.

##### record\_index

```ts
record_index: number;
```

The index of the first call detail in the current page.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Responses/CallPageResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Responses/CallPageResponse.ts#L12)

***

### CallResult

```ts
type CallResult: object;
```

Represents the result of a call, including the UUID, status, direction (inbound or outbound), and conversation UUID.

#### Type declaration

##### conversationUUID

```ts
conversationUUID: string;
```

The UUID associated with the conversation related to the call.

##### direction

```ts
direction: "inbound" | "outbound";
```

The direction of the call, specifying whether it is inbound or outbound.

##### status

```ts
status: CallStatus;
```

The status of the call, indicating its current state or outcome.

##### uuid

```ts
uuid: string;
```

The universally unique identifier (UUID) associated with the call.

#### Defined in

[voice/lib/types/CallResult.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/CallResult.ts#L6)

***

### CallUpdateResult

```ts
type CallUpdateResult: object;
```

Represents the result of updating a call, including the UUID and a message describing the update.

#### Type declaration

##### message

```ts
message: string;
```

A message describing the update or the result of the call update operation.

##### uuid

```ts
uuid: string;
```

The universally unique identifier (UUID) associated with the call.

#### Defined in

[voice/lib/types/CallUpdateResult.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/CallUpdateResult.ts#L4)

***

### CallWithAnswerURL

```ts
type CallWithAnswerURL: CommonOutboundCall & object;
```

Represents an outbound call with an answer URL, including common call properties and the answer URL information.

#### Type declaration

##### answerMethod?

```ts
optional answerMethod: HttpMethod;
```

The HTTP method used to send events to the answer URL(s), typically "GET" or "POST."

##### answerUrl

```ts
answerUrl: string[];
```

The URL(s) to which call events should be sent when the call is answered.

#### Defined in

[voice/lib/types/CallWithAnswerURL.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/CallWithAnswerURL.ts#L7)

***

### CallWithNCCO

```ts
type CallWithNCCO: CommonOutboundCall & object;
```

Represents an outbound call with associated Nexmo Call Control Objects (NCCO) actions.

#### Type declaration

##### ncco

```ts
ncco: NCCOAction[];
```

An array of NCCO actions to be executed during the call.

#### Defined in

[voice/lib/types/CallWithNCCO.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/CallWithNCCO.ts#L7)

***

### CommonCallFields

```ts
type CommonCallFields: object;
```

Represents common fields for defining an outbound call, including the caller (from) and recipient (to) endpoints.

#### Type declaration

##### from

```ts
from: Omit<PSTNEndpoint, "dtmfAnswer">;
```

The caller's endpoint information, excluding DTMF answer details.

##### to

```ts
to: CallEndpoint;
```

The recipient's endpoint information for the call.

#### Defined in

[voice/lib/types/CommonCallFields.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/CommonCallFields.ts#L6)

***

### CommonOutboundCall

```ts
type CommonOutboundCall: Omit<CommonCallFields, "to"> & object;
```

Represents common fields for defining an outbound call, including the caller (from) and recipient (to) endpoints,
along with additional call parameters.

#### Type declaration

##### advancedMachineDetection?

```ts
optional advancedMachineDetection: AdvancedMachineDetection;
```

Advanced machine detection settings for the call.

##### eventMethod?

```ts
optional eventMethod: HttpMethod;
```

The HTTP method to use when sending events to the specified event URLs.

##### eventUrl?

```ts
optional eventUrl: string[];
```

An array of URLs to notify with call events.

##### lengthTimer?

```ts
optional lengthTimer: number;
```

The length of time to wait for call answer, in seconds.

##### machineDetection?

```ts
optional machineDetection: MachineDetectionBehavior;
```

Specifies the behavior for machine detection during the call.

##### ringingTimer?

```ts
optional ringingTimer: number;
```

The length of time to wait for the call to ring before considering it unanswered, in seconds.

##### to

```ts
to: CallEndpoint[];
```

An array of recipient endpoints for the call.

#### Defined in

[voice/lib/types/CommonOutboundCall.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/CommonOutboundCall.ts#L10)

***

### ~~ConnectAction~~

```ts
type ConnectAction: ConnectActionType;
```

#### Deprecated

This interface is deprecated. Please update to use the ConnectActionType type

#### Defined in

[voice/lib/interfaces/NCCO/ConnectAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/ConnectAction.ts#L12)

***

### ~~ConversationAction~~

```ts
type ConversationAction: ConnectionActionType;
```

#### Deprecated

This interface is deprecated. Please update to use the ConnectionActionType type

#### Defined in

[voice/lib/interfaces/NCCO/ConversationAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/ConversationAction.ts#L12)

***

### CreateCallParameters

```ts
type CreateCallParameters: OutboundCall;
```

#### Defined in

[voice/lib/types/Parameters/CreateCallParameters.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/CreateCallParameters.ts#L3)

***

### CreateCallRequest

```ts
type CreateCallRequest: object & Omit<OutboundCall, 
  | "randomFromNumber"
  | "eventUrl"
  | "machineDetection"
  | "advancedMachineDetection"
  | "lengthTimer"
| "ringingTimer">;
```

Represents the request payload for creating a call, including various call settings.

#### Type declaration

##### advanced\_machine\_detection

```ts
advanced_machine_detection: object & Omit<AdvancedMachineDetection, "beepTimeout">;
```

Advanced machine detection settings, including beep timeout.

###### Type declaration

###### beep\_timeout?

```ts
optional beep_timeout: number;
```

The beep timeout setting for advanced machine detection.

##### event\_url?

```ts
optional event_url: string[];
```

An array of URLs for event callbacks during the call's lifecycle.

##### length\_timer?

```ts
optional length_timer: number;
```

The length timer setting for the call.

##### machine\_detection?

```ts
optional machine_detection: MachineDetection;
```

The type of machine detection to use for the call.

##### random\_from\_number?

```ts
optional random_from_number: boolean;
```

Specifies whether to use a random caller number for the call.

##### ringing\_timer?

```ts
optional ringing_timer: number;
```

The ringing timer setting for the call.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Requests/CreateCallRequest.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Requests/CreateCallRequest.ts#L12)

***

### CreateCallResponse

```ts
type CreateCallResponse: object;
```

Represents the response for creating a call, including the call's UUID, status, direction, and conversation UUID.

#### Type declaration

##### conversation\_uuid

```ts
conversation_uuid: string;
```

The UUID of the conversation associated with the call.

##### direction

```ts
direction: string;
```

The direction of the call (e.g., "outbound" or "inbound").

##### status

```ts
status: string;
```

The status of the created call.

##### uuid

```ts
uuid: string;
```

The UUID of the created call.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Responses/CreateCallResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Responses/CreateCallResponse.ts#L8)

***

### CreateOutboundCallResponse

```ts
type CreateOutboundCallResponse: object & Omit<BasicCallDetail, "conversationUUID">;
```

Represents the response for creating an outbound call, including the conversation UUID and basic call details.

#### Type declaration

##### conversation\_uuid

```ts
conversation_uuid: string;
```

The UUID of the conversation associated with the outbound call.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Responses/CreateOutboundCallResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Responses/CreateOutboundCallResponse.ts#L10)

***

### ~~DTMFSettings~~

```ts
type DTMFSettings: DTMFSettingsType;
```

#### Deprecated

This interface is deprecated. Please update to use the DTMFSettingsType type

#### Defined in

[voice/lib/interfaces/NCCO/DTMFSettings.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/DTMFSettings.ts#L12)

***

### EarmuffCallParameters

```ts
type EarmuffCallParameters: object;
```

Represents parameters for an "earmuff" action in a call.

#### Type declaration

##### action

```ts
action: "earmuff";
```

The action to earmuff the call.

#### Defined in

[voice/lib/types/Parameters/EarmuffCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/EarmuffCallParameters.ts#L4)

***

### GetCallDetailsParameters

```ts
type GetCallDetailsParameters: object;
```

Represents parameters for retrieving call details.

#### Type declaration

##### conversationUuid?

```ts
optional conversationUuid: string;
```

Optional: The conversation UUID for filtering calls.

##### dateEnd?

```ts
optional dateEnd: string;
```

Optional: The end date for filtering calls.

##### dateStart?

```ts
optional dateStart: string;
```

Optional: The start date for filtering calls.

##### order?

```ts
optional order: "asc" | "desc";
```

Optional: The order in which calls are retrieved (ascending or descending).

##### pageSize?

```ts
optional pageSize: number;
```

Optional: The page size for pagination.

##### recordIndex?

```ts
optional recordIndex: number;
```

Optional: The record index for pagination.

##### status?

```ts
optional status: CallStatus;
```

Optional: The status of the calls to retrieve.

#### Defined in

[voice/lib/types/Parameters/GetCallsDetailsParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/GetCallsDetailsParameters.ts#L6)

***

### GetCallDetailsRequest

```ts
type GetCallDetailsRequest: object & Omit<GetCallDetailsParameters, 
  | "dateEnd"
  | "dateStart"
  | "pageSize"
  | "recordIndex"
| "conversationUuid">;
```

Represents the request payload for retrieving call details with various filtering options.

#### Type declaration

##### conversation\_uuid?

```ts
optional conversation_uuid: string;
```

The UUID of the conversation to filter call records by.

##### date\_end?

```ts
optional date_end: string;
```

The end date for filtering call records.

##### date\_start?

```ts
optional date_start: string;
```

The start date for filtering call records.

##### page\_size?

```ts
optional page_size: number;
```

The maximum number of records to return per page.

##### record\_index?

```ts
optional record_index: number;
```

The record index for pagination.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Requests/GetCallsDetailsRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Requests/GetCallsDetailsRequest.ts#L10)

***

### HangupCallParameters

```ts
type HangupCallParameters: object;
```

Represents parameters for hanging up a call.

#### Type declaration

##### action

```ts
action: "hangup";
```

The action indicating that the call should be hung up.

#### Defined in

[voice/lib/types/Parameters/HangupCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/HangupCallParameters.ts#L4)

***

### ~~InputAction~~

```ts
type InputAction: InputActionType;
```

#### Deprecated

This interface is deprecated. Please update to use the InputActionType type

#### Defined in

[voice/lib/interfaces/NCCO/InputAction.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/InputAction.ts#L11)

***

### ~~IOutboundCallWithAnswerURL~~

```ts
type IOutboundCallWithAnswerURL: CallWithAnswerURL;
```

#### Deprecated

This interface is deprecated. Please update to use the CallWithAnswerURL type

#### Defined in

[voice/lib/interfaces/OutboundCallWithAnswerURL.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/OutboundCallWithAnswerURL.ts#L12)

***

### ~~IOutboundCallWithNCCO~~

```ts
type IOutboundCallWithNCCO: CallWithNCCO;
```

#### Deprecated

This interface is deprecated. Please update to use the CallWithNCCO type

#### Defined in

[voice/lib/interfaces/OutboundCallWithNCCO.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/OutboundCallWithNCCO.ts#L11)

***

### ModifyCallRequestParameters

```ts
type ModifyCallRequestParameters: 
  | EarmuffCallParameters
  | HangupCallParameters
  | MuteCallParameters
  | TransferCallParameters
  | UnearmuffCallParameters
  | UnmuteCallParameters;
```

Represents the parameters for modifying a call, including actions like
earmuff, hangup, mute, transfer, unearmuff, and unmute.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Requests/ModifyCallRequest.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Requests/ModifyCallRequest.ts#L18)

***

### MuteCallParameters

```ts
type MuteCallParameters: object;
```

Represents parameters for muting a call.

#### Type declaration

##### action

```ts
action: "mute";
```

The action indicating that the call should be muted.

#### Defined in

[voice/lib/types/Parameters/MuteCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/MuteCallParameters.ts#L4)

***

### NCCOAction

```ts
type NCCOAction: 
  | ConnectAction
  | ConversationAction
  | InputAction
  | NotifyAction
  | RecordAction
  | StreamAction
  | TalkAction;
```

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

#### Defined in

[voice/lib/types/NCCO/NCCOActions.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/NCCO/NCCOActions.ts#L22)

***

### ~~NotifyAction~~

```ts
type NotifyAction: NotifyActionType;
```

#### Deprecated

This interface is deprecated. Please update to use the NotifyActionType type

#### Defined in

[voice/lib/interfaces/NCCO/NotifyAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/NotifyAction.ts#L12)

***

### OutboundCall

```ts
type OutboundCall: CallWithNCCO | CallWithAnswerURL;
```

Represents an outbound call, which can either include an answer URL (for simple call scenarios)
or an NCCO (Nexmo Call Control Object) for more complex call scenarios. Depending on the use case,
it can be either a `CallWithAnswerURL` or a `CallWithNCCO`.

#### Defined in

[voice/lib/types/OutboundCall.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/OutboundCall.ts#L9)

***

### PhoneEndpoint

```ts
type PhoneEndpoint: object;
```

Represents a phone endpoint, which can be used as a call destination.

#### Type declaration

##### number

```ts
number: string;
```

The phone number associated with the endpoint.

##### type

```ts
type: "phone";
```

Specifies the type of endpoint, which is 'phone' for phone numbers.

#### Defined in

[voice/lib/types/Endpoint/PhoneEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Endpoint/PhoneEndpoint.ts#L4)

***

### ~~PhoneEndpointObject~~

```ts
type PhoneEndpointObject: PhoneEndpoint;
```

#### Deprecated

This interface is deprecated. Please update to use the PhoneEndpoint type

#### Defined in

[voice/lib/interfaces/Endpoint/PhoneEndpointObject.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/Endpoint/PhoneEndpointObject.ts#L11)

***

### PlayDTMFRequest

```ts
type PlayDTMFRequest: PlayDTMFParameters;
```

Represents the parameters for playing DTMF (Dual-Tone Multi-Frequency) tones during a call.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Requests/PlayDTMFRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Requests/PlayDTMFRequest.ts#L10)

***

### PlayTTSParameters

```ts
type PlayTTSParameters: object;
```

Represents parameters for playing Text-to-Speech (TTS) in a call.

#### Type declaration

##### language?

```ts
optional language: TTSLanguages | string;
```

The language in which the text should be spoken. Optional.

##### level?

```ts
optional level: string;
```

The audio level for the TTS playback. Optional.

##### loop?

```ts
optional loop: number;
```

The number of times to loop the TTS playback. Optional.

##### premium?

```ts
optional premium: boolean;
```

Indicates if premium TTS features should be used. Optional.

##### style?

```ts
optional style: number;
```

The style or voice variant for the TTS. Optional.

##### text

```ts
text: string;
```

The text to be converted to speech and played in the call.

##### voiceName?

```ts
optional voiceName: TTSVoices;
```

The name of the specific TTS voice to use. Optional.

#### Defined in

[voice/lib/types/Parameters/PlayTTSParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/PlayTTSParameters.ts#L6)

***

### PlayTTSRequest

```ts
type PlayTTSRequest: object & Omit<PlayTTSParameters, "voiceName">;
```

Represents the parameters for playing text-to-speech (TTS) during a call.

#### Type declaration

##### voice\_name?

```ts
optional voice_name: TTSVoices;
```

The name of the TTS voice to use for speech synthesis.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Requests/PlayTTSRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Requests/PlayTTSRequest.ts#L11)

***

### PSTNEndpoint

```ts
type PSTNEndpoint: object;
```

Represents a PSTN (Public Switched Telephone Network) endpoint, which can be used as a call destination.

#### Type declaration

##### dtmfAnswer?

```ts
optional dtmfAnswer: string;
```

An optional DTMF (Dual-Tone Multi-Frequency) answer string. When provided,
it enables automated call answering by sending DTMF tones.

##### number

```ts
number: string;
```

The phone number associated with the endpoint.

##### type

```ts
type: "phone";
```

Specifies the type of endpoint, which is 'phone' for phone numbers.

#### Defined in

[voice/lib/types/Endpoint/PSTNEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Endpoint/PSTNEndpoint.ts#L4)

***

### ~~RecordAction~~

```ts
type RecordAction: RecordActionType;
```

#### Deprecated

This interface is deprecated. Please update to use the RecordActionType type

#### Defined in

[voice/lib/interfaces/NCCO/RecordAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/RecordAction.ts#L12)

***

### SIPEndpoint

```ts
type SIPEndpoint: object;
```

Represents a SIP (Session Initiation Protocol) endpoint, which can be used as a call destination.

#### Type declaration

##### headers?

```ts
optional headers: Record<string, unknown>;
```

An optional array of headers as key-value pairs. These headers can be included in the SIP request.

##### standardHeaders?

```ts
optional standardHeaders: object;
```

Standard SIP INVITE headers. Unlike the headers property, these are not
prepended with X-.

###### standardHeaders.userToUser

```ts
standardHeaders.userToUser: string;
```

Transmit user-to-user information if supported by the CC / PBX vendor,
as per RFC 7433.

###### Link

https://tools.ietf.org/html/rfc7433

##### type

```ts
type: "sip";
```

Specifies the type of endpoint, which is 'sip' for SIP URIs.

##### uri

```ts
uri: string;
```

The SIP URI associated with the endpoint.

#### Defined in

[voice/lib/types/Endpoint/SIPEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Endpoint/SIPEndpoint.ts#L4)

***

### ~~SIPEndpointObject~~

```ts
type SIPEndpointObject: SIPEndpoint;
```

#### Deprecated

This interface is deprecated. Please update to use the SIPEndpoint type

#### Defined in

[voice/lib/interfaces/Endpoint/SIPEndpointObject.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/Endpoint/SIPEndpointObject.ts#L11)

***

### ~~SpeechSettings~~

```ts
type SpeechSettings: SpeechSettingsType;
```

#### Deprecated

This interface is deprecated. Please update to use the SpeechSettingsType type

#### Defined in

[voice/lib/interfaces/NCCO/SpeechSettings.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/SpeechSettings.ts#L12)

***

### ~~StreamAction~~

```ts
type StreamAction: StreamActionType;
```

#### Deprecated

This interface is deprecated. Please update to use the StreamActionType type

#### Defined in

[voice/lib/interfaces/NCCO/StreamAction.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/StreamAction.ts#L12)

***

### StreamAudioRequest

```ts
type StreamAudioRequest: object & Omit<StreamAudioParameters, "streamUrl">;
```

Represents the parameters for streaming audio during a call.

#### Type declaration

##### stream\_url

```ts
stream_url: string[];
```

An array of stream URLs for the audio source.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Requests/StreamAudioRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Requests/StreamAudioRequest.ts#L10)

***

### ~~TalkAction~~

```ts
type TalkAction: TalkActionType;
```

#### Deprecated

This interface is deprecated. Please update to use the TalkActionType type

#### Defined in

[voice/lib/interfaces/NCCO/TalkAction.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/NCCO/TalkAction.ts#L11)

***

### TransferCallParameters

```ts
type TransferCallParameters: object;
```

Represents parameters for transferring a call to another destination.

#### Type declaration

##### action

```ts
action: "transfer";
```

The action type indicating a call transfer.

##### destination

```ts
destination: object & XOR<TransferWithURL, TransferWithNCCO>;
```

The destination of the transfer, which can be specified using NCCO or a URL.

###### Type declaration

###### type

```ts
type: "ncco";
```

The type of destination, either 'ncco' for NCCO-based transfer or 'url' for URL-based transfer.

#### Defined in

[voice/lib/types/Parameters/TransferCallParameters.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/TransferCallParameters.ts#L21)

***

### UnearmuffCallParameters

```ts
type UnearmuffCallParameters: object;
```

Represents parameters for unearmuffing a call, allowing the call audio to be heard again.

#### Type declaration

##### action

```ts
action: "unearmuff";
```

The action type indicating unearmuffing of a call.

#### Defined in

[voice/lib/types/Parameters/UnearmuffCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/UnearmuffCallParameters.ts#L4)

***

### UnmuteCallParameters

```ts
type UnmuteCallParameters: object;
```

Represents parameters for unmuting a call, allowing audio to be transmitted and received again.

#### Type declaration

##### action

```ts
action: "unmute";
```

The action type indicating unmuting of a call.

#### Defined in

[voice/lib/types/Parameters/UnmuteCallParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Parameters/UnmuteCallParameters.ts#L4)

***

### UpdateCallResponse

```ts
type UpdateCallResponse: object;
```

Represents the response for updating a call, including a message and the UUID of the call.

#### Type declaration

##### message

```ts
message: string;
```

A message associated with the call update response.

##### uuid

```ts
uuid: string;
```

The UUID of the call that was updated.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[voice/lib/types/Responses/UpdateCallResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Responses/UpdateCallResponse.ts#L8)

***

### VBCEndpoint

```ts
type VBCEndpoint: object;
```

Represents a Vonage Business Cloud (VBC) endpoint, which can be used as a call destination.

#### Type declaration

##### extension?

```ts
optional extension: string;
```

An optional extension associated with the VBC endpoint. If provided, the call will be directed to this extension.

##### type

```ts
type: "vbc";
```

Specifies the type of endpoint, which is 'vbc' for Vonage Business Cloud.

#### Defined in

[voice/lib/types/Endpoint/VBCEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Endpoint/VBCEndpoint.ts#L4)

***

### ~~VBCEndpointObject~~

```ts
type VBCEndpointObject: VBCEndpoint;
```

#### Deprecated

This interface is deprecated. Please update to use the VBCEndpoint type

#### Defined in

[voice/lib/interfaces/Endpoint/VBCEndpointObject.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/Endpoint/VBCEndpointObject.ts#L11)

***

### WebsocketEndpoint

```ts
type WebsocketEndpoint: object;
```

Represents a WebSocket endpoint, which can be used as a call destination.

#### Type declaration

##### contentType?

```ts
optional contentType: string;
```

An optional content type to specify the format of the data sent to the WebSocket endpoint.

##### headers?

```ts
optional headers: Record<string, unknown>;
```

Optional headers to include when connecting to the WebSocket endpoint.

##### type

```ts
type: "websocket";
```

Specifies the type of endpoint, which is 'websocket' for WebSocket.

##### uri

```ts
uri: string;
```

The URI (Uniform Resource Identifier) of the WebSocket endpoint.

#### Defined in

[voice/lib/types/Endpoint/WebsocketEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/types/Endpoint/WebsocketEndpoint.ts#L4)

***

### ~~WebsocketEndpointObject~~

```ts
type WebsocketEndpointObject: WebsocketEndpoint;
```

#### Deprecated

This interface is deprecated. Please update to use the WebsocketEndpoint type

#### Defined in

[voice/lib/interfaces/Endpoint/WebsocketEndpointObject.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/voice/lib/interfaces/Endpoint/WebsocketEndpointObject.ts#L12)
