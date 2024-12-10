[**Vonage Verify**](index.md)

***

[Documentation](./HOME) / Vonage Verify

# Vonage Verify

## Enumerations

### CheckStatus

Enum representing the status of a verification check.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `BARRED_API_KEY` | `"8"` | The API key used in the verification request is barred. | [verify/lib/enums/CheckStatus.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L43) |
| `CODE_MISMATCH` | `"16"` | Code mismatch in the verification request. | [verify/lib/enums/CheckStatus.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L63) |
| `CONCURRENT_VERIFICATIONS` | `"10"` | Concurrent verifications not allowed. | [verify/lib/enums/CheckStatus.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L53) |
| `DELIVERY_FAILED` | `"19"` | Delivery of the verification failed. | [verify/lib/enums/CheckStatus.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L73) |
| `FAILED_TO_PROCESS` | `"6"` | Failed to process the verification request. | [verify/lib/enums/CheckStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L38) |
| `INTERNAL_ERROR` | `"5"` | An internal error occurred during the verification process. | [verify/lib/enums/CheckStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L33) |
| `INVALID_CODE` | `"17"` | Invalid verification code provided. | [verify/lib/enums/CheckStatus.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L68) |
| `INVALID_CREDENTIALS` | `"4"` | Invalid credentials were used in the verification request. | [verify/lib/enums/CheckStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L28) |
| `INVALID_PARAM` | `"3"` | An invalid parameter was provided in the verification request. | [verify/lib/enums/CheckStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L23) |
| `MISSING_REQUIRED_PARAM` | `"2"` | A required parameter was missing in the verification request. | [verify/lib/enums/CheckStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L18) |
| `NON_PERMITTED_DESTINATION` | `"29"` | Destination not permitted for verification. | [verify/lib/enums/CheckStatus.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L83) |
| `PARTNER_QUOTA_EXCEEDED` | `"9"` | Partner quota for verifications exceeded. | [verify/lib/enums/CheckStatus.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L48) |
| `PIN_NOT_SUPPORTED` | `"20"` | PIN not supported for verification. | [verify/lib/enums/CheckStatus.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L78) |
| `SUCCESS` | `"0"` | The verification check was successful. | [verify/lib/enums/CheckStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L8) |
| `THROTTLED` | `"1"` | The verification request was throttled. | [verify/lib/enums/CheckStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L13) |
| `UNSUPPORTED_NETWORK` | `"15"` | The network is not supported for verification. | [verify/lib/enums/CheckStatus.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/CheckStatus.ts#L58) |

***

### Command

Enum representing commands for controlling Verify requests.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `CANCEL` | `"cancel"` | Command to request cancellation of the verification process. | [verify/lib/enums/Command.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/Command.ts#L8) |
| `TRIGGER_NEXT_EVENT` | `"trigger_next_event"` | Command to trigger the next verification event (if any). | [verify/lib/enums/Command.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/Command.ts#L13) |

***

### SearchCheckStatus

Enum representing the status of a verification check during Verify search.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `INVALID` | `"INVALID"` | The verification check is invalid. | [verify/lib/enums/SearchCheckStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/SearchCheckStatus.ts#L8) |
| `VALID` | `"VALID"` | The verification check is valid. | [verify/lib/enums/SearchCheckStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/SearchCheckStatus.ts#L13) |

***

### SearchEventTypes

Enum representing the types of events that can occur during Verify search.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `SMS` | `"SMS"` | Short Message Service (SMS) event. | [verify/lib/enums/SearchEventTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/SearchEventTypes.ts#L13) |
| `TTS` | `"TTS"` | Text-to-Speech event. | [verify/lib/enums/SearchEventTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/SearchEventTypes.ts#L8) |

***

### SearchStatus

Enum representing the status of a Verify search request.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `CANCELLED` | `"CANCELLED"` | The verification process was canceled by a Verify control request. | [verify/lib/enums/SearchStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/SearchStatus.ts#L28) |
| `EXPIRED` | `"EXPIRED"` | Your user did not enter a code before the pin_expiry time elapsed. | [verify/lib/enums/SearchStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/SearchStatus.ts#L23) |
| `FAILED` | `"FAILED"` | Your user entered an incorrect code more than three times. | [verify/lib/enums/SearchStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/SearchStatus.ts#L18) |
| `IN_PROGRESS` | `"IN PROGRESS"` | The search is still in progress. | [verify/lib/enums/SearchStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/SearchStatus.ts#L8) |
| `SUCCESS` | `"SUCCESS"` | Your user entered a correct verification code. | [verify/lib/enums/SearchStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/SearchStatus.ts#L13) |

***

### VerifyLanguages

Enum representing supported languages for Verify requests.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `ARABIC` | `"ar-xa"` | Arabic language (ar-xa). | [verify/lib/enums/VerifyLanguages.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L8) |
| `CHINESE_MAINLAND` | `"zh-cn"` | Chinese language, Mainland (zh-cn). | [verify/lib/enums/VerifyLanguages.ts:193](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L193) |
| `CHINESE_TAIWAN` | `"zh-tw"` | Chinese language, Taiwan (zh-tw). | [verify/lib/enums/VerifyLanguages.ts:198](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L198) |
| `CZECH` | `"cs-cz"` | Czech language (cs-cz). | [verify/lib/enums/VerifyLanguages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L13) |
| `DANISH` | `"da-dk"` | Danish language (da-dk). | [verify/lib/enums/VerifyLanguages.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L28) |
| `DUTCH` | `"nl-nl"` | Dutch language (nl-nl). | [verify/lib/enums/VerifyLanguages.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L138) |
| `ENGLISH_AUSTRALIA` | `"en-au"` | English language, Australia (en-au). | [verify/lib/enums/VerifyLanguages.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L43) |
| `ENGLISH_INDIA` | `"en-in"` | English language, India (en-in). | [verify/lib/enums/VerifyLanguages.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L53) |
| `ENGLISH_UK` | `"en-gb"` | English language, United Kingdom (en-gb). | [verify/lib/enums/VerifyLanguages.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L48) |
| `ENGLISH_US` | `"en-us"` | English language, United States (en-us). | [verify/lib/enums/VerifyLanguages.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L58) |
| `FILIPINO` | `"fil-ph"` | Filipino language (fil-ph). | [verify/lib/enums/VerifyLanguages.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L83) |
| `FINNISH` | `"fi-fi"` | Finnish language (fi-fi). | [verify/lib/enums/VerifyLanguages.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L78) |
| `FRENCH_CANADA` | `"fr-ca"` | French language, Canada (fr-ca). | [verify/lib/enums/VerifyLanguages.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L88) |
| `FRENCH_FRANCE` | `"fr-fr"` | French language, France (fr-fr). | [verify/lib/enums/VerifyLanguages.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L93) |
| `GERMAN` | `"de-de"` | German language (de-de). | [verify/lib/enums/VerifyLanguages.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L33) |
| `GREEK` | `"el-gr"` | Greek language (el-gr). | [verify/lib/enums/VerifyLanguages.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L38) |
| `HINDI` | `"hi-in"` | Hindi language (hi-in). | [verify/lib/enums/VerifyLanguages.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L98) |
| `HUNGARIAN` | `"hu-hu"` | Hungarian language (hu-hu). | [verify/lib/enums/VerifyLanguages.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L103) |
| `ICELANDIC` | `"is-is"` | Icelandic language (is-is). | [verify/lib/enums/VerifyLanguages.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L113) |
| `INDONESIAN` | `"id-id"` | Indonesian language (id-id). | [verify/lib/enums/VerifyLanguages.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L108) |
| `ITALIAN` | `"it-it"` | Italian language (it-it). | [verify/lib/enums/VerifyLanguages.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L118) |
| `JAPANESE` | `"ja-jp"` | Japanese language (ja-jp). | [verify/lib/enums/VerifyLanguages.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L123) |
| `KOREAN` | `"ko-kr"` | Korean language (ko-kr). | [verify/lib/enums/VerifyLanguages.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L128) |
| `NORWEGIAN` | `"nb-no"` | Norwegian language (nb-no). | [verify/lib/enums/VerifyLanguages.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L133) |
| `POLISH` | `"pl-pl"` | Polish language (pl-pl). | [verify/lib/enums/VerifyLanguages.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L143) |
| `PORTUGUESE_BRAZIL` | `"pt-br"` | Portuguese language, Brazil (pt-br). | [verify/lib/enums/VerifyLanguages.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L148) |
| `PORTUGUESE_PORTUGAL` | `"pt-pt"` | Portuguese language, Portugal (pt-pt). | [verify/lib/enums/VerifyLanguages.ts:153](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L153) |
| `ROMANIAN` | `"ro-ro"` | Romanian language (ro-ro). | [verify/lib/enums/VerifyLanguages.ts:158](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L158) |
| `RUSSIAN` | `"ru-ru"` | Russian language (ru-ru). | [verify/lib/enums/VerifyLanguages.ts:163](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L163) |
| `SPANISH_MEXICO` | `"es-mx"` | Spanish language, Mexico (es-mx). | [verify/lib/enums/VerifyLanguages.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L68) |
| `SPANISH_SPAIN` | `"es-es"` | Spanish language, Spain (es-es). | [verify/lib/enums/VerifyLanguages.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L63) |
| `SPANISH_US` | `"es-us"` | Spanish language, United States (es-us). | [verify/lib/enums/VerifyLanguages.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L73) |
| `SWEDISH` | `"sv-se"` | Swedish language (sv-se). | [verify/lib/enums/VerifyLanguages.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L168) |
| `THAI` | `"th-th"` | Thai language (th-th). | [verify/lib/enums/VerifyLanguages.ts:173](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L173) |
| `TURKISH` | `"tr-tr"` | Turkish language (tr-tr). | [verify/lib/enums/VerifyLanguages.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L178) |
| `VIETNAMESE` | `"vi-vn"` | Vietnamese language (vi-vn). | [verify/lib/enums/VerifyLanguages.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L183) |
| `WELSH` | `"cy-cy"` | Welsh language (cy-cy). | [verify/lib/enums/VerifyLanguages.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L18) |
| `WELSH_UK` | `"cy-gb"` | Welsh language, United Kingdom (cy-gb). | [verify/lib/enums/VerifyLanguages.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L23) |
| `YUE_CHINESE_CANTONESE` | `"yue-cn"` | Yue Chinese Cantonese language (yue-cn). | [verify/lib/enums/VerifyLanguages.ts:188](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/VerifyLanguages.ts#L188) |

***

### VerifyWorkflows

Enum representing predefined Verify workflows.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `SMS` | `"6"` | Workflow: SMS | [verify/lib/enums/Workflows.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/Workflows.ts#L33) |
| `SMS_SMS` | `"4"` | Workflow: SMS - SMS | [verify/lib/enums/Workflows.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/Workflows.ts#L23) |
| `SMS_SMS_TTS` | `"2"` | Workflow: SMS - SMS - TTS | [verify/lib/enums/Workflows.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/Workflows.ts#L13) |
| `SMS_TTS` | `"5"` | Workflow: SMS - TTS | [verify/lib/enums/Workflows.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/Workflows.ts#L28) |
| `SMS_TTS_TTS` | `"1"` | Workflow: SMS - TTS - TTS | [verify/lib/enums/Workflows.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/Workflows.ts#L8) |
| `TTS` | `"7"` | Workflow: TTS | [verify/lib/enums/Workflows.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/Workflows.ts#L38) |
| `TTS_TTS` | `"3"` | Workflow: TTS - TTS | [verify/lib/enums/Workflows.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/enums/Workflows.ts#L18) |

## Classes

### PSD2

Represents parameters for a PSD2 (Payment Services Directive 2) verification
request.

#### Implements

- [`PSD2Parameters`](./Vonage-Verify.md)

#### Constructors

##### new PSD2()

```ts
new PSD2(
   phoneNumber, 
   payee, 
   amount, 
   country?, 
   codeLength?, 
   language?, 
   lg?, 
   pinExpiry?, 
   nextEventWait?, 
   workflowId?): PSD2
```

###### Parameters

###### phoneNumber

`string`

###### payee

`string`

###### amount

`number`

###### country?

`string`

###### codeLength?

`number`

###### language?

[`VerifyLanguages`](./Vonage-Verify.md)

###### lg?

[`VerifyLanguages`](./Vonage-Verify.md)

###### pinExpiry?

`number`

###### nextEventWait?

`number`

###### workflowId?

[`VerifyWorkflows`](./Vonage-Verify.md)

###### Returns

[`PSD2`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/PSD2.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L59)

#### Properties

##### amount

```ts
amount: number;
```

The decimal amount of the payment to be confirmed, in Euros.

###### Implementation of

`PSD2Parameters.amount`

###### Defined in

[verify/lib/classes/PSD2.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L22)

##### codeLength?

```ts
optional codeLength: number;
```

The desired length of the verification code (optional).

###### Implementation of

`PSD2Parameters.codeLength`

###### Defined in

[verify/lib/classes/PSD2.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L32)

##### country?

```ts
optional country: string;
```

The country code associated with the phone number (optional).

###### Implementation of

`PSD2Parameters.country`

###### Defined in

[verify/lib/classes/PSD2.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L27)

##### ~~language?~~

```ts
optional language: string;
```

###### Deprecated

This property is deprecated. Use `lg` instead.

###### Defined in

[verify/lib/classes/PSD2.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L37)

##### lg?

```ts
optional lg: VerifyLanguages;
```

The language for sending verification messages (optional).

###### Implementation of

`PSD2Parameters.lg`

###### Defined in

[verify/lib/classes/PSD2.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L42)

##### nextEventWait?

```ts
optional nextEventWait: number;
```

The duration in seconds to wait before sending the next verification event.

###### Implementation of

`PSD2Parameters.nextEventWait`

###### Defined in

[verify/lib/classes/PSD2.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L52)

##### number

```ts
number: string;
```

The phone number to be verified.

###### Implementation of

`PSD2Parameters.number`

###### Defined in

[verify/lib/classes/PSD2.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L12)

##### payee

```ts
payee: string;
```

The payee's name or identifier for the payment confirmation.

###### Implementation of

`PSD2Parameters.payee`

###### Defined in

[verify/lib/classes/PSD2.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L17)

##### pinExpiry?

```ts
optional pinExpiry: number;
```

The duration in seconds for which the verification code will be valid.

###### Implementation of

`PSD2Parameters.pinExpiry`

###### Defined in

[verify/lib/classes/PSD2.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L47)

##### workflowId?

```ts
optional workflowId: VerifyWorkflows;
```

The workflow ID for customizing the verification process (optional).

###### Implementation of

`PSD2Parameters.workflowId`

###### Defined in

[verify/lib/classes/PSD2.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/PSD2.ts#L57)

***

### Verification

Represents parameters for a verification request.

#### Implements

- [`VerificationParameters`](./Vonage-Verify.md)

#### Constructors

##### new Verification()

```ts
new Verification(
   phoneNumber, 
   brand, 
   country?, 
   senderId?, 
   codeLength?, 
   language?, 
   lg?, 
   pinExpiry?, 
   nextEventWait?, 
   workflowId?): Verification
```

###### Parameters

###### phoneNumber

`string`

###### brand

`string`

###### country?

`string`

###### senderId?

`string`

###### codeLength?

`number`

###### language?

[`VerifyLanguages`](./Vonage-Verify.md)

###### lg?

[`VerifyLanguages`](./Vonage-Verify.md)

###### pinExpiry?

`number`

###### nextEventWait?

`number`

###### workflowId?

[`VerifyWorkflows`](./Vonage-Verify.md)

###### Returns

[`Verification`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L59)

#### Properties

##### brand

```ts
brand: string;
```

The brand or application name associated with the verification request.

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L16)

##### codeLength?

```ts
optional codeLength: number;
```

The desired length of the verification code (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L32)

##### country?

```ts
optional country: string;
```

The country code associated with the phone number (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L21)

##### ~~language?~~

```ts
optional language: string;
```

###### Deprecated

This property is deprecated. Use `lg` instead.

###### Defined in

[verify/lib/classes/Verification.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L37)

##### lg?

```ts
optional lg: VerifyLanguages;
```

The language for sending verification messages (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L42)

##### nextEventWait?

```ts
optional nextEventWait: number;
```

The duration in seconds to wait before sending the next verification event.

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L52)

##### number

```ts
number: string;
```

The phone number to be verified.

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L11)

##### pinExpiry?

```ts
optional pinExpiry: number;
```

The duration in seconds for which the verification code will be valid.

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L47)

##### senderId?

```ts
optional senderId: string;
```

The sender ID or phone number that will be used to send verification
messages (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L27)

##### workflowId?

```ts
optional workflowId: VerifyWorkflows;
```

The workflow ID for customizing the verification process (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

###### Defined in

[verify/lib/classes/Verification.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/classes/Verification.ts#L57)

***

### Verify

The Verify class provides methods for managing and performing verification processes using the Vonage Verify API.

It allows you to initiate new verification requests, check verification codes, search for verification request
details, and perform control actions like canceling or triggering the next event for a verification process.

#### Examples

Create a standalone Verify client

```ts
import { Verify } from '@vonage/verify';

const verifyClient = new Verify({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Verify client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const verifyClient = vonage.verify;
```

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Verify()

```ts
new Verify(credentials, options?): Verify
```

Creates a new instance of the Client.

###### Parameters

###### credentials

The authentication credentials or an authentication instance.

[`AuthParams`](./Vonage%20Auth/globals.md#authparams) | [`AuthInterface`](../Vonage%20Auth#authinterface)

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`Verify`](./Vonage-Verify.md)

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

##### authType?

```ts
protected optional authType: AuthenticationType = AuthenticationType.KEY_SECRET;
```

The type of authentication used for the client's requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

###### Defined in

[verify/lib/verify.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/verify.ts#L57)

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

##### cancel()

```ts
cancel(requestId): Promise<VerifyControlResponse | VerifyControlError>
```

Cancels a specific verification request.

###### Parameters

###### requestId

`string`

The request ID of the verification to cancel.

###### Returns

`Promise`\<[`VerifyControlResponse`](./Vonage-Verify.md)\>

A Promise that resolves to a `VerifyControl` object containing the control response on success or a `VerifyControlError` object on error.

###### Throws

If an error occurs while canceling the verification request.

###### Example

```ts
import { CheckStatus } from '@vonage/verify';

const result = await verifyClient.cancel('REQUEST_ID')

if (result.status === CheckStatus.SUCCESS) {
  console.log('Verification request canceled.');
  console.log(result.status);
} else {
  console.log('Error canceling verification request.');
  console.log(result.errorText);
}
```

###### Defined in

[verify/lib/verify.ts:140](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/verify.ts#L140)

##### check()

```ts
check(requestId, code): Promise<VerifyCheck | VerifyCheckError>
```

Checks the verification code for a specific verification request.

###### Parameters

###### requestId

`string`

The request ID of the verification to check.

###### code

`string`

The verification code to check against.

###### Returns

`Promise`\<[`VerifyCheck`](./Vonage-Verify.md)\>

A Promise that resolves to a `VerifyCheck` object containing the verification result on success or a `VerifyCheckError` object on error.

###### Throws

If an error occurs during the verification check.

###### Example

```ts
import { CheckStatus } from '@vonage/verify';

const result = await verifyClient.check('REQUEST_ID', 'CODE')
if (result.status === CheckStatus.SUCCESS) {
  console.log('Verification code is valid.');
} else {
  console.log('Verification code is invalid.');
}
```

###### Defined in

[verify/lib/verify.ts:194](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/verify.ts#L194)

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
search(requestId): Promise<VerifySearch | VerifySearchError>
```

Searches for the status of a verification request by its request ID.

###### Parameters

###### requestId

`string`

The request ID of the verification to search for.

###### Returns

`Promise`\<[`VerifySearch`](./Vonage-Verify.md)\>

A `VerifySearch` object containing the verification details on success or a `VerifySearchError` object on error.

###### Example

```ts
const result = await verifyClient.search('REQUEST_ID')
if (result.errorText) {
  console.log(`Request found with error ${result.errorText}`);
} else {
  console.log(`Request found and submitted on ${result.dateSubmitted}`);
}
```

###### Defined in

[verify/lib/verify.ts:229](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/verify.ts#L229)

##### sendControl()

```ts
sendControl(command, requestId): Promise<VerifyControlResponse | VerifyControlError>
```

Sends a control command for a specific verification request.

###### Parameters

###### command

[`Command`](./Vonage-Verify.md)

The control command to send, either "cancel" or "trigger_next_event".

###### requestId

`string`

The request ID of the verification to control.

###### Returns

`Promise`\<[`VerifyControlResponse`](./Vonage-Verify.md)\>

A Promise that resolves to a `VerifyControl` object containing the control response on success or a `VerifyControlError` object on error.

###### Throws

If an error occurs while sending the control command.

###### Examples

Cancel a verification request
```ts
import { Command, CheckStatus } from '@vonage/verify';

const result = await verifyClient.sendControl(Command.CANCEL, 'REQUEST_ID')
if (result.status === CheckStatus.SUCCESS) {
  console.log('Verification request canceled.');
  console.log(result.status);
} else {
  console.log('Error canceling verification request.');
  console.log(result.errorText);
}
```

Trigger the next event for a verification request
```ts
import { Command, CheckStatus } from '@vonage/verify';

const result = await verifyClient.sendControl(Command.TRIGGER_NEXT_EVENT, 'REQUEST_ID')
if (result.status === CheckStatus.SUCCESS) {
  console.log('Next event triggered');
  console.log(result.status);
} else {
  console.log('Error triggering next event');
  console.log(result.errorText);
}
```

###### Defined in

[verify/lib/verify.ts:97](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/verify.ts#L97)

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

##### start()

```ts
start(request): Promise<VerifyRequest | VerifyError>
```

Starts a verification request.

###### Parameters

###### request

The verification parameters for the request.

[`VerificationParameters`](./Vonage-Verify.md)

###### Returns

`Promise`\<[`VerifyRequest`](./Vonage-Verify.md)\>

A `VerifyError` object on error or a `VerifyRequest` object on success.

###### Examples

```ts
const result = await verifyClient.start({
  number: TO_NUMBER,
  brand: BRAND_NAME
});

if (result.requestId) {
  console.log(`Request started with id ${result.requestId}`);
} else {
  console.log(`Request failed with error: ${result.errorText}`);
}
```

Start a request with PSD2 parameters
```ts
const result = await verifyClient.start({
  number: TO_NUMBER,
  payee: PAYEE,
  amount: AMOUNT,
})
if (result.requestId) {
  console.log(`Request started with id ${result.requestId}`);
} else {
  console.log(`Request failed with error: ${result.errorText}`);
}
```

###### Defined in

[verify/lib/verify.ts:281](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/verify.ts#L281)

##### trigger()

```ts
trigger(requestId): Promise<VerifyControlResponse | VerifyControlError>
```

Triggers the next verification event for a specific verification request.

###### Parameters

###### requestId

`string`

The request ID of the verification to trigger the next event for.

###### Returns

`Promise`\<[`VerifyControlResponse`](./Vonage-Verify.md)\>

A Promise that resolves to a `VerifyControl` object containing the control response on success or a `VerifyControlError` object on error.

###### Throws

If an error occurs while triggering the next verification event.

###### Example

```ts
import { CheckStatus } from '@vonage/verify';

const result = await verifyClient.trigger('REQUEST_ID')

if (result.status === CheckStatus.SUCCESS) {
  console.log('Verification request canceled.');
  console.log(result.status);
} else {
  console.log('Error canceling verification request.');
  console.log(result.errorText);
}
```

###### Defined in

[verify/lib/verify.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/verify.ts#L168)

## Interfaces

### VerificationParameters

Represents parameters for a verification request.

#### Properties

##### brand

```ts
brand: string;
```

An 18-character alphanumeric string you can use to personalize the
verification request SMS body, to help users identify your company or
application name. For example: "Your Acme Inc PIN is ..."

###### Defined in

[verify/lib/types/VerificationParams.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L18)

##### codeLength?

```ts
optional codeLength: number;
```

(Optional) The length of the verification code.

###### Defined in

[verify/lib/types/VerificationParams.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L38)

##### country?

```ts
optional country: string;
```

(Optional) The two-character country code if the number is not provided in
international format or if you are not sure if the number is correctly
formatted. Verify will then format the number for you.

###### Defined in

[verify/lib/types/VerificationParams.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L25)

##### lg?

```ts
optional lg: VerifyLanguages;
```

(Optional) The language used for the Verify request.

###### Defined in

[verify/lib/types/VerificationParams.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L43)

##### nextEventWait?

```ts
optional nextEventWait: number;
```

(Optional) The wait time in seconds between attempts to deliver the
verification code.

###### Defined in

[verify/lib/types/VerificationParams.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L55)

##### number

```ts
number: string;
```

The mobile or landline phone number to verify. Unless you are setting
country explicitly, this number must be in E.164 format.

###### Defined in

[verify/lib/types/VerificationParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L11)

##### pinCode?

```ts
optional pinCode: string;
```

(Optional) A custom PIN to send to the user. If a PIN is not provided,
Verify will generate a random PIN for you. This feature is not enabled by
default - please discuss with your Account Manager if you would like it
enabled. If this feature is not enabled on your account, error status 20
will be returned.

###### Defined in

[verify/lib/types/VerificationParams.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L70)

##### pinExpiry?

```ts
optional pinExpiry: number;
```

(Optional) How long the generated verification code is valid for,
in seconds.

###### Defined in

[verify/lib/types/VerificationParams.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L49)

##### senderId?

```ts
optional senderId: string;
```

(Optional) An 11-character alphanumeric string that represents the identity
of the sender of the verification request. Depending on the destination of
the phone number you are sending the verification SMS to, restrictions
might apply.

###### Defined in

[verify/lib/types/VerificationParams.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L33)

##### workflowId?

```ts
optional workflowId: VerifyWorkflows;
```

(Optional) Selects the predefined sequence of SMS and TTS (Text To Speech)
actions to use in order to convey the PIN to your user.

###### Defined in

[verify/lib/types/VerificationParams.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationParams.ts#L61)

## Type Aliases

### ~~CheckInformation~~

```ts
type CheckInformation: SearchEventInformationResponse;
```

Represents the information of a check event response.

#### Deprecated

Please use SearchEventInformation instead

#### Defined in

[verify/lib/types/Response/CheckInformation.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/CheckInformation.ts#L8)

***

### ~~EventInformation~~

```ts
type EventInformation: SearchEventInformationResponse;
```

Represents the event information for a response.

#### Deprecated

please use SearchEventInformation instead

#### Defined in

[verify/lib/types/Response/EventInformation.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/EventInformation.ts#L7)

***

### PSD2Parameters

```ts
type PSD2Parameters: Omit<VerificationParameters, "brand" | "senderId" | "pinCode"> & object;
```

Represents parameters for a PSD2 (Payment Services Directive 2)
verification request.

#### Type declaration

##### amount

```ts
amount: number;
```

The decimal amount of the payment to be confirmed, in Euros.

##### payee

```ts
payee: string;
```

The payee's name or identifier for the payment confirmation.

#### Defined in

[verify/lib/types/PSD2Parameters.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/PSD2Parameters.ts#L7)

***

### ~~PSD2Request~~

```ts
type PSD2Request: PSD2Parameters;
```

#### Deprecated

please use PSD2Parameters

#### Defined in

[verify/lib/types/PSD2Request.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/PSD2Request.ts#L6)

***

### SearchCheckInformationResponse

```ts
type SearchCheckInformationResponse: object;
```

Represents the response data for searching check information.

#### Type declaration

##### code

```ts
code: string;
```

The code associated with the check information.

##### date\_received

```ts
date_received: string;
```

The date when the check information was received.

##### ip\_address

```ts
ip_address: string;
```

The IP address associated with the check information.

##### status

```ts
status: SearchCheckStatus;
```

The status of the search check.

#### Defined in

[verify/lib/types/Response/SearchCheckInformationResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/SearchCheckInformationResponse.ts#L6)

***

### SearchEventInformationResponse

```ts
type SearchEventInformationResponse: object;
```

Represents the response for searching event information.

#### Type declaration

##### id

```ts
id: string;
```

The ID of the event.

##### type

```ts
type: SearchEventTypes;
```

The type of the event.

#### Defined in

[verify/lib/types/Response/SearchEventInformationResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/SearchEventInformationResponse.ts#L6)

***

### UblockRequestResponse

```ts
type UblockRequestResponse: object;
```

Represents the response of an unblock request.

#### Type declaration

##### network

```ts
network: string;
```

The network associated with the unblock request.

##### unblocked\_until

```ts
unblocked_until: string;
```

The date and time until which the unblock is valid.

#### Defined in

[verify/lib/types/Response/UnblockRequestResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/UnblockRequestResponse.ts#L7)

***

### ~~VerificationRequest~~

```ts
type VerificationRequest: VerificationParameters;
```

Represents a verification request.

#### Deprecated

please use VerificationParameters

#### Defined in

[verify/lib/types/VerificationRequest.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerificationRequest.ts#L8)

***

### ~~VerifyCancelResponse~~

```ts
type VerifyCancelResponse: VerifyControlResponse & object;
```

Represents the response for cancelling a verification request.

#### Type declaration

##### ~~command~~

```ts
command: Command.CANCEL;
```

The command type for the response, which is "CANCEL".

#### Deprecated

Please use VerifyControlResponse instead

#### Defined in

[verify/lib/types/Response/VerifyCancelResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifyCancelResponse.ts#L9)

***

### VerifyCheck

```ts
type VerifyCheck: VerifyRequestResponse & object;
```

Represents a Verify Check response.

#### Type declaration

##### errorText?

```ts
optional errorText: string;
```

The error message, if any, associated with the Verify Check.

##### estimatedPriceMessagesSent?

```ts
optional estimatedPriceMessagesSent: string;
```

The estimated price for the messages sent during the Verify Check.

##### eventId?

```ts
optional eventId: string;
```

The unique identifier for the Verify event.

##### requestId

```ts
requestId: string;
```

The unique identifier for the Verify request.

#### Defined in

[verify/lib/types/VerifyCheck.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifyCheck.ts#L6)

***

### VerifyCheckError

```ts
type VerifyCheckError: VerifyCheckErrorResponse & object;
```

Represents an error that occurred during the verification check process.

#### Type declaration

##### errorId

```ts
errorId: string;
```

The unique identifier of the error.

##### requestId

```ts
requestId: string;
```

The unique identifier of the request.

#### Defined in

[verify/lib/types/VerifyCheckError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifyCheckError.ts#L6)

***

### VerifyCheckErrorResponse

```ts
type VerifyCheckErrorResponse: object;
```

Represents the response object for a failed verification check.

#### Type declaration

##### error\_text

```ts
error_text: string;
```

The error message associated with the failed verification check.

##### request\_id

```ts
request_id: string;
```

The unique identifier for the verification request.

##### status

```ts
status: CheckStatus;
```

The status of the verification check.

#### Defined in

[verify/lib/types/Response/VerifyCheckErrorResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifyCheckErrorResponse.ts#L6)

***

### VerifyCheckResponse

```ts
type VerifyCheckResponse: object;
```

Represents the response object for the Verify Check API.

#### Type declaration

##### currency?

```ts
optional currency: string;
```

The currency of the price.

##### event\_id?

```ts
optional event_id: string;
```

The unique identifier for the verification event.

##### price?

```ts
optional price: string;
```

The price of the verification check.

##### request\_id

```ts
request_id: string;
```

The unique identifier for the verification request.

##### status

```ts
status: CheckStatus;
```

The status of the verification check.

#### Defined in

[verify/lib/types/Response/VerifyCheckResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifyCheckResponse.ts#L6)

***

### ~~VerifyClassParameters~~

```ts
type VerifyClassParameters: AuthParams & VetchOptions & object;
```

Represents parameters for configuring the VerifyClass.

#### Type declaration

##### ~~auth?~~

```ts
optional auth: AuthInterface;
```

(Optional) An authentication interface to use for authentication.

#### Deprecated

The class will set the correct type

#### Defined in

[verify/lib/types/VerifyClassParameters.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifyClassParameters.ts#L9)

***

### VerifyControl

```ts
type VerifyControl: VerifyControlResponse;
```

Represents the VerifyControl type.

#### Defined in

[verify/lib/types/VerifyControl.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifyControl.ts#L6)

***

### VerifyControlError

```ts
type VerifyControlError: object;
```

Represents an error that occurred during the verification control process.

#### Type declaration

##### errorText

```ts
errorText: string;
```

The error message associated with the verification control error.

##### status

```ts
status: CheckStatus;
```

The status of the verification control.

#### Defined in

[verify/lib/types/VerifyControlError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifyControlError.ts#L6)

***

### VerifyControlErrorResponse

```ts
type VerifyControlErrorResponse: object;
```

Represents an error response for a Verify control operation.

#### Type declaration

##### error\_text

```ts
error_text: string;
```

The error text providing more information about the error.

##### status

```ts
status: CheckStatus;
```

The status code indicating the outcome of the operation.

#### Defined in

[verify/lib/types/Response/VerifyControlError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifyControlError.ts#L6)

***

### VerifyControlResponse

```ts
type VerifyControlResponse: object;
```

Represents the response for a Verify control operation.

#### Type declaration

##### command

```ts
command: Command;
```

The command associated with the Verify control operation.

##### status

```ts
status: string;
```

The status code indicating the outcome of the operation.

#### Defined in

[verify/lib/types/Response/VerifyControlResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifyControlResponse.ts#L6)

***

### VerifyError

```ts
type VerifyError: VerifyRequest & object;
```

Represents an error response for a Verify operation with additional
error-related properties.

#### Type declaration

##### error\_text

```ts
error_text: string;
```

The error text providing more information about the error.

##### errorText

```ts
errorText: string;
```

The error text providing more information about the error

##### network?

```ts
optional network: string;
```

(Optional) The network associated with the error.

#### Defined in

[verify/lib/types/VerifyError.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifyError.ts#L7)

***

### VerifyPDS2Response

```ts
type VerifyPDS2Response: VerifyRequestResponse;
```

Represents the response for a PSD2 verification request.

#### Defined in

[verify/lib/types/Response/PSD2RequestResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/PSD2RequestResponse.ts#L6)

***

### VerifyRequest

```ts
type VerifyRequest: VerifyRequestResponse & object;
```

Represents a Verify request with an additional requestId property.

#### Type declaration

##### requestId

```ts
requestId: string;
```

The unique identifier for the Verify request.

#### Defined in

[verify/lib/types/VerifyRequest.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifyRequest.ts#L6)

***

### ~~VerifyRequestError~~

```ts
type VerifyRequestError: VerifyCheckResponse;
```

#### Deprecated

Please use VerifyCheckResponse instead

#### Defined in

[verify/lib/types/Response/VerifyCheckError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifyCheckError.ts#L6)

***

### VerifyRequestErrorResponse

```ts
type VerifyRequestErrorResponse: object;
```

Represents an error response for a Verify request operation.

#### Type declaration

##### error\_text

```ts
error_text: string;
```

The error text providing more information about the error.

##### network?

```ts
optional network: string;
```

(Optional) The network associated with the error.

##### request\_id?

```ts
optional request_id: string;
```

(Optional) The unique identifier for the Verify request.

##### status

```ts
status: string;
```

The status code indicating the outcome of the operation.

#### Defined in

[verify/lib/types/Response/VerifyRequestError.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifyRequestError.ts#L4)

***

### VerifyRequestResponse

```ts
type VerifyRequestResponse: object;
```

Represents the response for a Verify request operation.

#### Type declaration

##### request\_id

```ts
request_id: string;
```

The unique identifier for the Verify request.

##### status

```ts
status: string;
```

The status code indicating the outcome of the operation.

#### Defined in

[verify/lib/types/Response/VerifyRequestResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifyRequestResponse.ts#L4)

***

### VerifyResponse

```ts
type VerifyResponse: object;
```

Represents the response for a Verify operation.

#### Type declaration

##### request\_id

```ts
request_id: string;
```

The unique identifier for the Verify request.

##### status

```ts
status: CheckStatus;
```

The status code indicating the outcome of the operation.

#### Defined in

[verify/lib/types/Response/VerifyResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifyResponse.ts#L6)

***

### VerifySearch

```ts
type VerifySearch: Omit<VerifySearchResponse, "checks"> & object;
```

Represents the response for a Verify search operation.

#### Type declaration

##### accountId

```ts
accountId: string;
```

The Vonage account ID associated with the request.

##### checks

```ts
checks: VerifySearchCheck[];
```

The list of verification checks made for this verification and
their outcomes.

##### dateFinalized

```ts
dateFinalized: string;
```

The date and time the verification request was completed in the
format 'YYYY-MM-DD HH:MM:SS'.

##### dateSubmitted

```ts
dateSubmitted: string;
```

The date and time the verification request was submitted in the
format 'YYYY-MM-DD HH:MM:SS'.

##### estimatedPriceMessagesSent

```ts
estimatedPriceMessagesSent: string;
```

The estimated cost of messages sent during the verification process.

##### firstEventDate?

```ts
optional firstEventDate: string;
```

(Optional) The time the first verification attempt was made in the
format 'YYYY-MM-DD HH:MM:SS'.

##### lastEventDate?

```ts
optional lastEventDate: string;
```

(Optional) The time the last verification attempt was made in the
format 'YYYY-MM-DD HH:MM:SS'.

##### requestId

```ts
requestId: string;
```

The unique identifier for the Verify request.

##### senderId

```ts
senderId: string;
```

The sender ID provided in the Verify request.

#### Defined in

[verify/lib/types/VerifySearch.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifySearch.ts#L7)

***

### VerifySearchCheck

```ts
type VerifySearchCheck: VerifyCheckResponse & object;
```

Represents a verification check result as part of a Verify search operation.

#### Type declaration

##### dateReceived

```ts
dateReceived: string;
```

The date and time this check was received in the format
'YYYY-MM-DD HH:MM:SS'.

##### ipAddress

```ts
ipAddress: string;
```

The IP address associated with this verification check.

#### Defined in

[verify/lib/types/VerifySearchCheck.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifySearchCheck.ts#L6)

***

### VerifySearchError

```ts
type VerifySearchError: VerifySearchErrorResponse & object;
```

Represents an error response for a Verify search operation.

#### Type declaration

##### errorText

```ts
errorText: string;
```

A descriptive error message providing more information about the error.

##### requestId

```ts
requestId: string;
```

The unique identifier for the Verify request that resulted in an error.

#### Defined in

[verify/lib/types/VerifySearchError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/VerifySearchError.ts#L6)

***

### VerifySearchErrorResponse

```ts
type VerifySearchErrorResponse: object;
```

Represents an error response for a Verify search operation.

#### Type declaration

##### error\_text

```ts
error_text: string;
```

The error text providing more information about the error.

##### request\_id

```ts
request_id: string;
```

The unique identifier for the Verify request.

##### status

```ts
status: SearchStatus;
```

The status code indicating the outcome of the search operation.

#### Defined in

[verify/lib/types/Response/VerifySearchErrorResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifySearchErrorResponse.ts#L6)

***

### VerifySearchResponse

```ts
type VerifySearchResponse: object;
```

Represents the response for a Verify search operation.

#### Type declaration

##### account\_id

```ts
account_id: string;
```

The account ID associated with the request.

##### checks

```ts
checks: SearchCheckInformationResponse[];
```

The list of checks made for this verification and their outcomes.

##### currency

```ts
currency: string;
```

The currency code.

##### date\_finalized

```ts
date_finalized: string;
```

The date and time the verification request was completed.

##### date\_submitted

```ts
date_submitted: string;
```

The date and time the verification request was submitted.

##### estimated\_price\_messages\_sent

```ts
estimated_price_messages_sent: string;
```

The estimated cost of messages sent for the verification process.

##### events

```ts
events: SearchEventInformationResponse[];
```

The events that have taken place to verify this number, and their
unique identifiers.

##### first\_event\_date

```ts
first_event_date: string;
```

The time the first verification attempt was made.

##### last\_event\_date

```ts
last_event_date: string;
```

The time the last verification attempt was made.

##### number

```ts
number: string;
```

The phone number this verification request was used for.

##### price

```ts
price: string;
```

The cost incurred for this verification request.

##### request\_id

```ts
request_id: string;
```

The unique identifier for the Verify request.

##### sender\_id

```ts
sender_id: string;
```

The sender ID provided in the Verify request.

##### status

```ts
status: SearchStatus;
```

The status code indicating the outcome of the search operation.

#### Defined in

[verify/lib/types/Response/VerifySearchResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/verify/lib/types/Response/VerifySearchResponse.ts#L8)
