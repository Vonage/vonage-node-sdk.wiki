[**Vonage Verify**](index.md)

***

[Documentation](./HOME) / Vonage Verify

# Vonage Verify

## Enumerations

### CheckStatus

Defined in: [verify/lib/enums/CheckStatus.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L4)

Enum representing the status of a verification check.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="barred_api_key"></a> `BARRED_API_KEY` | `"8"` | The API key used in the verification request is barred. | [verify/lib/enums/CheckStatus.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L43) |
| <a id="code_mismatch"></a> `CODE_MISMATCH` | `"16"` | Code mismatch in the verification request. | [verify/lib/enums/CheckStatus.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L63) |
| <a id="concurrent_verifications"></a> `CONCURRENT_VERIFICATIONS` | `"10"` | Concurrent verifications not allowed. | [verify/lib/enums/CheckStatus.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L53) |
| <a id="delivery_failed"></a> `DELIVERY_FAILED` | `"19"` | Delivery of the verification failed. | [verify/lib/enums/CheckStatus.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L73) |
| <a id="failed_to_process"></a> `FAILED_TO_PROCESS` | `"6"` | Failed to process the verification request. | [verify/lib/enums/CheckStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L38) |
| <a id="internal_error"></a> `INTERNAL_ERROR` | `"5"` | An internal error occurred during the verification process. | [verify/lib/enums/CheckStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L33) |
| <a id="invalid_code"></a> `INVALID_CODE` | `"17"` | Invalid verification code provided. | [verify/lib/enums/CheckStatus.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L68) |
| <a id="invalid_credentials"></a> `INVALID_CREDENTIALS` | `"4"` | Invalid credentials were used in the verification request. | [verify/lib/enums/CheckStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L28) |
| <a id="invalid_param"></a> `INVALID_PARAM` | `"3"` | An invalid parameter was provided in the verification request. | [verify/lib/enums/CheckStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L23) |
| <a id="missing_required_param"></a> `MISSING_REQUIRED_PARAM` | `"2"` | A required parameter was missing in the verification request. | [verify/lib/enums/CheckStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L18) |
| <a id="non_permitted_destination"></a> `NON_PERMITTED_DESTINATION` | `"29"` | Destination not permitted for verification. | [verify/lib/enums/CheckStatus.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L83) |
| <a id="partner_quota_exceeded"></a> `PARTNER_QUOTA_EXCEEDED` | `"9"` | Partner quota for verifications exceeded. | [verify/lib/enums/CheckStatus.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L48) |
| <a id="pin_not_supported"></a> `PIN_NOT_SUPPORTED` | `"20"` | PIN not supported for verification. | [verify/lib/enums/CheckStatus.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L78) |
| <a id="success"></a> `SUCCESS` | `"0"` | The verification check was successful. | [verify/lib/enums/CheckStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L8) |
| <a id="throttled"></a> `THROTTLED` | `"1"` | The verification request was throttled. | [verify/lib/enums/CheckStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L13) |
| <a id="unsupported_network"></a> `UNSUPPORTED_NETWORK` | `"15"` | The network is not supported for verification. | [verify/lib/enums/CheckStatus.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/CheckStatus.ts#L58) |

***

### Command

Defined in: [verify/lib/enums/Command.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Command.ts#L4)

Enum representing commands for controlling Verify requests.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="cancel"></a> `CANCEL` | `"cancel"` | Command to request cancellation of the verification process. | [verify/lib/enums/Command.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Command.ts#L8) |
| <a id="trigger_next_event"></a> `TRIGGER_NEXT_EVENT` | `"trigger_next_event"` | Command to trigger the next verification event (if any). | [verify/lib/enums/Command.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Command.ts#L13) |

***

### SearchCheckStatus

Defined in: [verify/lib/enums/SearchCheckStatus.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchCheckStatus.ts#L4)

Enum representing the status of a verification check during Verify search.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="invalid"></a> `INVALID` | `"INVALID"` | The verification check is invalid. | [verify/lib/enums/SearchCheckStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchCheckStatus.ts#L8) |
| <a id="valid"></a> `VALID` | `"VALID"` | The verification check is valid. | [verify/lib/enums/SearchCheckStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchCheckStatus.ts#L13) |

***

### SearchEventTypes

Defined in: [verify/lib/enums/SearchEventTypes.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchEventTypes.ts#L4)

Enum representing the types of events that can occur during Verify search.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="sms"></a> `SMS` | `"SMS"` | Short Message Service (SMS) event. | [verify/lib/enums/SearchEventTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchEventTypes.ts#L13) |
| <a id="tts"></a> `TTS` | `"TTS"` | Text-to-Speech event. | [verify/lib/enums/SearchEventTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchEventTypes.ts#L8) |

***

### SearchStatus

Defined in: [verify/lib/enums/SearchStatus.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchStatus.ts#L4)

Enum representing the status of a Verify search request.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="cancelled"></a> `CANCELLED` | `"CANCELLED"` | The verification process was canceled by a Verify control request. | [verify/lib/enums/SearchStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchStatus.ts#L28) |
| <a id="expired"></a> `EXPIRED` | `"EXPIRED"` | Your user did not enter a code before the pin_expiry time elapsed. | [verify/lib/enums/SearchStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchStatus.ts#L23) |
| <a id="failed"></a> `FAILED` | `"FAILED"` | Your user entered an incorrect code more than three times. | [verify/lib/enums/SearchStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchStatus.ts#L18) |
| <a id="in_progress"></a> `IN_PROGRESS` | `"IN PROGRESS"` | The search is still in progress. | [verify/lib/enums/SearchStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchStatus.ts#L8) |
| <a id="success-1"></a> `SUCCESS` | `"SUCCESS"` | Your user entered a correct verification code. | [verify/lib/enums/SearchStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/SearchStatus.ts#L13) |

***

### VerifyLanguages

Defined in: [verify/lib/enums/VerifyLanguages.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L4)

Enum representing supported languages for Verify requests.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="arabic"></a> `ARABIC` | `"ar-xa"` | Arabic language (ar-xa). | [verify/lib/enums/VerifyLanguages.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L8) |
| <a id="chinese_mainland"></a> `CHINESE_MAINLAND` | `"zh-cn"` | Chinese language, Mainland (zh-cn). | [verify/lib/enums/VerifyLanguages.ts:193](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L193) |
| <a id="chinese_taiwan"></a> `CHINESE_TAIWAN` | `"zh-tw"` | Chinese language, Taiwan (zh-tw). | [verify/lib/enums/VerifyLanguages.ts:198](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L198) |
| <a id="czech"></a> `CZECH` | `"cs-cz"` | Czech language (cs-cz). | [verify/lib/enums/VerifyLanguages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L13) |
| <a id="danish"></a> `DANISH` | `"da-dk"` | Danish language (da-dk). | [verify/lib/enums/VerifyLanguages.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L28) |
| <a id="dutch"></a> `DUTCH` | `"nl-nl"` | Dutch language (nl-nl). | [verify/lib/enums/VerifyLanguages.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L138) |
| <a id="english_australia"></a> `ENGLISH_AUSTRALIA` | `"en-au"` | English language, Australia (en-au). | [verify/lib/enums/VerifyLanguages.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L43) |
| <a id="english_india"></a> `ENGLISH_INDIA` | `"en-in"` | English language, India (en-in). | [verify/lib/enums/VerifyLanguages.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L53) |
| <a id="english_uk"></a> `ENGLISH_UK` | `"en-gb"` | English language, United Kingdom (en-gb). | [verify/lib/enums/VerifyLanguages.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L48) |
| <a id="english_us"></a> `ENGLISH_US` | `"en-us"` | English language, United States (en-us). | [verify/lib/enums/VerifyLanguages.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L58) |
| <a id="filipino"></a> `FILIPINO` | `"fil-ph"` | Filipino language (fil-ph). | [verify/lib/enums/VerifyLanguages.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L83) |
| <a id="finnish"></a> `FINNISH` | `"fi-fi"` | Finnish language (fi-fi). | [verify/lib/enums/VerifyLanguages.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L78) |
| <a id="french_canada"></a> `FRENCH_CANADA` | `"fr-ca"` | French language, Canada (fr-ca). | [verify/lib/enums/VerifyLanguages.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L88) |
| <a id="french_france"></a> `FRENCH_FRANCE` | `"fr-fr"` | French language, France (fr-fr). | [verify/lib/enums/VerifyLanguages.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L93) |
| <a id="german"></a> `GERMAN` | `"de-de"` | German language (de-de). | [verify/lib/enums/VerifyLanguages.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L33) |
| <a id="greek"></a> `GREEK` | `"el-gr"` | Greek language (el-gr). | [verify/lib/enums/VerifyLanguages.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L38) |
| <a id="hindi"></a> `HINDI` | `"hi-in"` | Hindi language (hi-in). | [verify/lib/enums/VerifyLanguages.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L98) |
| <a id="hungarian"></a> `HUNGARIAN` | `"hu-hu"` | Hungarian language (hu-hu). | [verify/lib/enums/VerifyLanguages.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L103) |
| <a id="icelandic"></a> `ICELANDIC` | `"is-is"` | Icelandic language (is-is). | [verify/lib/enums/VerifyLanguages.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L113) |
| <a id="indonesian"></a> `INDONESIAN` | `"id-id"` | Indonesian language (id-id). | [verify/lib/enums/VerifyLanguages.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L108) |
| <a id="italian"></a> `ITALIAN` | `"it-it"` | Italian language (it-it). | [verify/lib/enums/VerifyLanguages.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L118) |
| <a id="japanese"></a> `JAPANESE` | `"ja-jp"` | Japanese language (ja-jp). | [verify/lib/enums/VerifyLanguages.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L123) |
| <a id="korean"></a> `KOREAN` | `"ko-kr"` | Korean language (ko-kr). | [verify/lib/enums/VerifyLanguages.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L128) |
| <a id="norwegian"></a> `NORWEGIAN` | `"nb-no"` | Norwegian language (nb-no). | [verify/lib/enums/VerifyLanguages.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L133) |
| <a id="polish"></a> `POLISH` | `"pl-pl"` | Polish language (pl-pl). | [verify/lib/enums/VerifyLanguages.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L143) |
| <a id="portuguese_brazil"></a> `PORTUGUESE_BRAZIL` | `"pt-br"` | Portuguese language, Brazil (pt-br). | [verify/lib/enums/VerifyLanguages.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L148) |
| <a id="portuguese_portugal"></a> `PORTUGUESE_PORTUGAL` | `"pt-pt"` | Portuguese language, Portugal (pt-pt). | [verify/lib/enums/VerifyLanguages.ts:153](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L153) |
| <a id="romanian"></a> `ROMANIAN` | `"ro-ro"` | Romanian language (ro-ro). | [verify/lib/enums/VerifyLanguages.ts:158](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L158) |
| <a id="russian"></a> `RUSSIAN` | `"ru-ru"` | Russian language (ru-ru). | [verify/lib/enums/VerifyLanguages.ts:163](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L163) |
| <a id="spanish_mexico"></a> `SPANISH_MEXICO` | `"es-mx"` | Spanish language, Mexico (es-mx). | [verify/lib/enums/VerifyLanguages.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L68) |
| <a id="spanish_spain"></a> `SPANISH_SPAIN` | `"es-es"` | Spanish language, Spain (es-es). | [verify/lib/enums/VerifyLanguages.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L63) |
| <a id="spanish_us"></a> `SPANISH_US` | `"es-us"` | Spanish language, United States (es-us). | [verify/lib/enums/VerifyLanguages.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L73) |
| <a id="swedish"></a> `SWEDISH` | `"sv-se"` | Swedish language (sv-se). | [verify/lib/enums/VerifyLanguages.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L168) |
| <a id="thai"></a> `THAI` | `"th-th"` | Thai language (th-th). | [verify/lib/enums/VerifyLanguages.ts:173](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L173) |
| <a id="turkish"></a> `TURKISH` | `"tr-tr"` | Turkish language (tr-tr). | [verify/lib/enums/VerifyLanguages.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L178) |
| <a id="vietnamese"></a> `VIETNAMESE` | `"vi-vn"` | Vietnamese language (vi-vn). | [verify/lib/enums/VerifyLanguages.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L183) |
| <a id="welsh"></a> `WELSH` | `"cy-cy"` | Welsh language (cy-cy). | [verify/lib/enums/VerifyLanguages.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L18) |
| <a id="welsh_uk"></a> `WELSH_UK` | `"cy-gb"` | Welsh language, United Kingdom (cy-gb). | [verify/lib/enums/VerifyLanguages.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L23) |
| <a id="yue_chinese_cantonese"></a> `YUE_CHINESE_CANTONESE` | `"yue-cn"` | Yue Chinese Cantonese language (yue-cn). | [verify/lib/enums/VerifyLanguages.ts:188](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/VerifyLanguages.ts#L188) |

***

### VerifyWorkflows

Defined in: [verify/lib/enums/Workflows.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Workflows.ts#L4)

Enum representing predefined Verify workflows.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="sms-1"></a> `SMS` | `"6"` | Workflow: SMS | [verify/lib/enums/Workflows.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Workflows.ts#L33) |
| <a id="sms_sms"></a> `SMS_SMS` | `"4"` | Workflow: SMS - SMS | [verify/lib/enums/Workflows.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Workflows.ts#L23) |
| <a id="sms_sms_tts"></a> `SMS_SMS_TTS` | `"2"` | Workflow: SMS - SMS - TTS | [verify/lib/enums/Workflows.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Workflows.ts#L13) |
| <a id="sms_tts"></a> `SMS_TTS` | `"5"` | Workflow: SMS - TTS | [verify/lib/enums/Workflows.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Workflows.ts#L28) |
| <a id="sms_tts_tts"></a> `SMS_TTS_TTS` | `"1"` | Workflow: SMS - TTS - TTS | [verify/lib/enums/Workflows.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Workflows.ts#L8) |
| <a id="tts-1"></a> `TTS` | `"7"` | Workflow: TTS | [verify/lib/enums/Workflows.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Workflows.ts#L38) |
| <a id="tts_tts"></a> `TTS_TTS` | `"3"` | Workflow: TTS - TTS | [verify/lib/enums/Workflows.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/enums/Workflows.ts#L18) |

## Classes

### PSD2

Defined in: [verify/lib/classes/PSD2.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L8)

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

Defined in: [verify/lib/classes/PSD2.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L59)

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

#### Properties

##### amount

```ts
amount: number;
```

Defined in: [verify/lib/classes/PSD2.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L22)

The decimal amount of the payment to be confirmed, in Euros.

###### Implementation of

```ts
PSD2Parameters.amount
```

##### codeLength?

```ts
optional codeLength: number;
```

Defined in: [verify/lib/classes/PSD2.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L32)

The desired length of the verification code (optional).

###### Implementation of

```ts
PSD2Parameters.codeLength
```

##### country?

```ts
optional country: string;
```

Defined in: [verify/lib/classes/PSD2.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L27)

The country code associated with the phone number (optional).

###### Implementation of

```ts
PSD2Parameters.country
```

##### ~~language?~~

```ts
optional language: string;
```

Defined in: [verify/lib/classes/PSD2.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L37)

###### Deprecated

This property is deprecated. Use `lg` instead.

##### lg?

```ts
optional lg: VerifyLanguages;
```

Defined in: [verify/lib/classes/PSD2.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L42)

The language for sending verification messages (optional).

###### Implementation of

```ts
PSD2Parameters.lg
```

##### nextEventWait?

```ts
optional nextEventWait: number;
```

Defined in: [verify/lib/classes/PSD2.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L52)

The duration in seconds to wait before sending the next verification event.

###### Implementation of

```ts
PSD2Parameters.nextEventWait
```

##### number

```ts
number: string;
```

Defined in: [verify/lib/classes/PSD2.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L12)

The phone number to be verified.

###### Implementation of

```ts
PSD2Parameters.number
```

##### payee

```ts
payee: string;
```

Defined in: [verify/lib/classes/PSD2.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L17)

The payee's name or identifier for the payment confirmation.

###### Implementation of

```ts
PSD2Parameters.payee
```

##### pinExpiry?

```ts
optional pinExpiry: number;
```

Defined in: [verify/lib/classes/PSD2.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L47)

The duration in seconds for which the verification code will be valid.

###### Implementation of

```ts
PSD2Parameters.pinExpiry
```

##### workflowId?

```ts
optional workflowId: VerifyWorkflows;
```

Defined in: [verify/lib/classes/PSD2.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/PSD2.ts#L57)

The workflow ID for customizing the verification process (optional).

###### Implementation of

```ts
PSD2Parameters.workflowId
```

***

### Verification

Defined in: [verify/lib/classes/Verification.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L7)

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

Defined in: [verify/lib/classes/Verification.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L59)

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

#### Properties

##### brand

```ts
brand: string;
```

Defined in: [verify/lib/classes/Verification.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L16)

The brand or application name associated with the verification request.

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

##### codeLength?

```ts
optional codeLength: number;
```

Defined in: [verify/lib/classes/Verification.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L32)

The desired length of the verification code (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

##### country?

```ts
optional country: string;
```

Defined in: [verify/lib/classes/Verification.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L21)

The country code associated with the phone number (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

##### ~~language?~~

```ts
optional language: string;
```

Defined in: [verify/lib/classes/Verification.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L37)

###### Deprecated

This property is deprecated. Use `lg` instead.

##### lg?

```ts
optional lg: VerifyLanguages;
```

Defined in: [verify/lib/classes/Verification.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L42)

The language for sending verification messages (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

##### nextEventWait?

```ts
optional nextEventWait: number;
```

Defined in: [verify/lib/classes/Verification.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L52)

The duration in seconds to wait before sending the next verification event.

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

##### number

```ts
number: string;
```

Defined in: [verify/lib/classes/Verification.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L11)

The phone number to be verified.

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

##### pinExpiry?

```ts
optional pinExpiry: number;
```

Defined in: [verify/lib/classes/Verification.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L47)

The duration in seconds for which the verification code will be valid.

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

##### senderId?

```ts
optional senderId: string;
```

Defined in: [verify/lib/classes/Verification.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L27)

The sender ID or phone number that will be used to send verification
messages (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

##### workflowId?

```ts
optional workflowId: VerifyWorkflows;
```

Defined in: [verify/lib/classes/Verification.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/classes/Verification.ts#L57)

The workflow ID for customizing the verification process (optional).

###### Implementation of

[`VerificationParameters`](./Vonage-Verify.md)

***

### Verify

Defined in: [verify/lib/verify.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/verify.ts#L55)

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

Defined in: server-client/dist/lib/client.d.ts:35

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

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

Defined in: server-client/dist/lib/client.d.ts:24

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

##### authType?

```ts
protected optional authType: AuthenticationType = AuthenticationType.KEY_SECRET;
```

Defined in: [verify/lib/verify.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/verify.ts#L57)

The type of authentication used for the client's requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

##### config

```ts
protected config: ConfigParams;
```

Defined in: server-client/dist/lib/client.d.ts:28

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

##### transformers

```ts
static transformers: object;
```

Defined in: server-client/dist/lib/client.d.ts:11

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

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:43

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

##### addBasicAuthToRequest()

```ts
protected addBasicAuthToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:71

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

##### addJWTToRequest()

```ts
protected addJWTToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:64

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

##### addQueryKeySecretToRequest()

```ts
protected addQueryKeySecretToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:57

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

##### addQueryKeySecretToRequestBody()

```ts
protected addQueryKeySecretToRequestBody(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:50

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

##### cancel()

```ts
cancel(requestId): Promise<
  | VerifyControlResponse
| VerifyControlError>
```

Defined in: [verify/lib/verify.ts:140](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/verify.ts#L140)

Cancels a specific verification request.

###### Parameters

###### requestId

`string`

The request ID of the verification to cancel.

###### Returns

`Promise`\<
  \| [`VerifyControlResponse`](./Vonage-Verify.md)
  \| [`VerifyControlError`](./Vonage-Verify.md)\>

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

##### check()

```ts
check(requestId, code): Promise<
  | VerifyCheck
| VerifyCheckError>
```

Defined in: [verify/lib/verify.ts:194](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/verify.ts#L194)

Checks the verification code for a specific verification request.

###### Parameters

###### requestId

`string`

The request ID of the verification to check.

###### code

`string`

The verification code to check against.

###### Returns

`Promise`\<
  \| [`VerifyCheck`](./Vonage-Verify.md)
  \| [`VerifyCheckError`](./Vonage-Verify.md)\>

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

##### getConfig()

```ts
getConfig(): ConfigParams
```

Defined in: server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:168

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

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

Defined in: server-client/dist/lib/client.d.ts:158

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

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:151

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

##### search()

```ts
search(requestId): Promise<
  | VerifySearch
| VerifySearchError>
```

Defined in: [verify/lib/verify.ts:229](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/verify.ts#L229)

Searches for the status of a verification request by its request ID.

###### Parameters

###### requestId

`string`

The request ID of the verification to search for.

###### Returns

`Promise`\<
  \| [`VerifySearch`](./Vonage-Verify.md)
  \| [`VerifySearchError`](./Vonage-Verify.md)\>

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

##### sendControl()

```ts
sendControl(command, requestId): Promise<
  | VerifyControlResponse
| VerifyControlError>
```

Defined in: [verify/lib/verify.ts:97](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/verify.ts#L97)

Sends a control command for a specific verification request.

###### Parameters

###### command

[`Command`](./Vonage-Verify.md)

The control command to send, either "cancel" or "trigger_next_event".

###### requestId

`string`

The request ID of the verification to control.

###### Returns

`Promise`\<
  \| [`VerifyControlResponse`](./Vonage-Verify.md)
  \| [`VerifyControlError`](./Vonage-Verify.md)\>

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

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:78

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

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:86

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

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:94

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

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:104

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

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:114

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

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:124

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

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:144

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

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:135

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type Parameters

• **T**

###### Parameters

###### method

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

[`POST`](./Vonage%20Vetch/globals.md#post) | [`PUT`](../Vonage%20Vetch/globals.md#put) | [`PATCH`](../Vonage%20Vetch#patch)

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

##### start()

```ts
start(request): Promise<
  | VerifyRequest
| VerifyError>
```

Defined in: [verify/lib/verify.ts:281](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/verify.ts#L281)

Starts a verification request.

###### Parameters

###### request

The verification parameters for the request.

[`VerificationParameters`](./Vonage-Verify.md)

###### Returns

`Promise`\<
  \| [`VerifyRequest`](./Vonage-Verify.md)
  \| [`VerifyError`](./Vonage-Verify.md)\>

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

##### trigger()

```ts
trigger(requestId): Promise<
  | VerifyControlResponse
| VerifyControlError>
```

Defined in: [verify/lib/verify.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/verify.ts#L168)

Triggers the next verification event for a specific verification request.

###### Parameters

###### requestId

`string`

The request ID of the verification to trigger the next event for.

###### Returns

`Promise`\<
  \| [`VerifyControlResponse`](./Vonage-Verify.md)
  \| [`VerifyControlError`](./Vonage-Verify.md)\>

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

## Interfaces

### VerificationParameters

Defined in: [verify/lib/types/VerificationParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L6)

Represents parameters for a verification request.

#### Properties

##### brand

```ts
brand: string;
```

Defined in: [verify/lib/types/VerificationParams.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L18)

An 18-character alphanumeric string you can use to personalize the
verification request SMS body, to help users identify your company or
application name. For example: "Your Acme Inc PIN is ..."

##### codeLength?

```ts
optional codeLength: number;
```

Defined in: [verify/lib/types/VerificationParams.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L38)

(Optional) The length of the verification code.

##### country?

```ts
optional country: string;
```

Defined in: [verify/lib/types/VerificationParams.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L25)

(Optional) The two-character country code if the number is not provided in
international format or if you are not sure if the number is correctly
formatted. Verify will then format the number for you.

##### lg?

```ts
optional lg: VerifyLanguages;
```

Defined in: [verify/lib/types/VerificationParams.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L43)

(Optional) The language used for the Verify request.

##### nextEventWait?

```ts
optional nextEventWait: number;
```

Defined in: [verify/lib/types/VerificationParams.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L55)

(Optional) The wait time in seconds between attempts to deliver the
verification code.

##### number

```ts
number: string;
```

Defined in: [verify/lib/types/VerificationParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L11)

The mobile or landline phone number to verify. Unless you are setting
country explicitly, this number must be in E.164 format.

##### pinCode?

```ts
optional pinCode: string;
```

Defined in: [verify/lib/types/VerificationParams.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L70)

(Optional) A custom PIN to send to the user. If a PIN is not provided,
Verify will generate a random PIN for you. This feature is not enabled by
default - please discuss with your Account Manager if you would like it
enabled. If this feature is not enabled on your account, error status 20
will be returned.

##### pinExpiry?

```ts
optional pinExpiry: number;
```

Defined in: [verify/lib/types/VerificationParams.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L49)

(Optional) How long the generated verification code is valid for,
in seconds.

##### senderId?

```ts
optional senderId: string;
```

Defined in: [verify/lib/types/VerificationParams.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L33)

(Optional) An 11-character alphanumeric string that represents the identity
of the sender of the verification request. Depending on the destination of
the phone number you are sending the verification SMS to, restrictions
might apply.

##### workflowId?

```ts
optional workflowId: VerifyWorkflows;
```

Defined in: [verify/lib/types/VerificationParams.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationParams.ts#L61)

(Optional) Selects the predefined sequence of SMS and TTS (Text To Speech)
actions to use in order to convey the PIN to your user.

## Type Aliases

### ~~CheckInformation~~

```ts
type CheckInformation = SearchEventInformationResponse;
```

Defined in: [verify/lib/types/Response/CheckInformation.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/CheckInformation.ts#L8)

Represents the information of a check event response.

#### Deprecated

Please use SearchEventInformation instead

***

### ~~EventInformation~~

```ts
type EventInformation = SearchEventInformationResponse;
```

Defined in: [verify/lib/types/Response/EventInformation.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/EventInformation.ts#L7)

Represents the event information for a response.

#### Deprecated

please use SearchEventInformation instead

***

### PSD2Parameters

```ts
type PSD2Parameters = Omit<VerificationParameters, "brand" | "senderId" | "pinCode"> & object;
```

Defined in: [verify/lib/types/PSD2Parameters.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/PSD2Parameters.ts#L7)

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

***

### ~~PSD2Request~~

```ts
type PSD2Request = PSD2Parameters;
```

Defined in: [verify/lib/types/PSD2Request.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/PSD2Request.ts#L6)

#### Deprecated

please use PSD2Parameters

***

### SearchCheckInformationResponse

```ts
type SearchCheckInformationResponse = object;
```

Defined in: [verify/lib/types/Response/SearchCheckInformationResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/SearchCheckInformationResponse.ts#L6)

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

***

### SearchEventInformationResponse

```ts
type SearchEventInformationResponse = object;
```

Defined in: [verify/lib/types/Response/SearchEventInformationResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/SearchEventInformationResponse.ts#L6)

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

***

### UblockRequestResponse

```ts
type UblockRequestResponse = object;
```

Defined in: [verify/lib/types/Response/UnblockRequestResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/UnblockRequestResponse.ts#L7)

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

***

### ~~VerificationRequest~~

```ts
type VerificationRequest = VerificationParameters;
```

Defined in: [verify/lib/types/VerificationRequest.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerificationRequest.ts#L8)

Represents a verification request.

#### Deprecated

please use VerificationParameters

***

### ~~VerifyCancelResponse~~

```ts
type VerifyCancelResponse = VerifyControlResponse & object;
```

Defined in: [verify/lib/types/Response/VerifyCancelResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifyCancelResponse.ts#L9)

Represents the response for cancelling a verification request.

#### Type declaration

##### ~~command~~

```ts
command: CANCEL;
```

The command type for the response, which is "CANCEL".

#### Deprecated

Please use VerifyControlResponse instead

***

### VerifyCheck

```ts
type VerifyCheck = VerifyRequestResponse & object;
```

Defined in: [verify/lib/types/VerifyCheck.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifyCheck.ts#L6)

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

***

### VerifyCheckError

```ts
type VerifyCheckError = VerifyCheckErrorResponse & object;
```

Defined in: [verify/lib/types/VerifyCheckError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifyCheckError.ts#L6)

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

***

### VerifyCheckErrorResponse

```ts
type VerifyCheckErrorResponse = object;
```

Defined in: [verify/lib/types/Response/VerifyCheckErrorResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifyCheckErrorResponse.ts#L6)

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

***

### VerifyCheckResponse

```ts
type VerifyCheckResponse = object;
```

Defined in: [verify/lib/types/Response/VerifyCheckResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifyCheckResponse.ts#L6)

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

***

### ~~VerifyClassParameters~~

```ts
type VerifyClassParameters = AuthParams & VetchOptions & object;
```

Defined in: [verify/lib/types/VerifyClassParameters.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifyClassParameters.ts#L9)

Represents parameters for configuring the VerifyClass.

#### Type declaration

##### ~~auth?~~

```ts
optional auth: AuthInterface;
```

(Optional) An authentication interface to use for authentication.

#### Deprecated

The class will set the correct type

***

### VerifyControl

```ts
type VerifyControl = VerifyControlResponse;
```

Defined in: [verify/lib/types/VerifyControl.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifyControl.ts#L6)

Represents the VerifyControl type.

***

### VerifyControlError

```ts
type VerifyControlError = object;
```

Defined in: [verify/lib/types/VerifyControlError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifyControlError.ts#L6)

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

***

### VerifyControlErrorResponse

```ts
type VerifyControlErrorResponse = object;
```

Defined in: [verify/lib/types/Response/VerifyControlError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifyControlError.ts#L6)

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

***

### VerifyControlResponse

```ts
type VerifyControlResponse = object;
```

Defined in: [verify/lib/types/Response/VerifyControlResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifyControlResponse.ts#L6)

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

***

### VerifyError

```ts
type VerifyError = VerifyRequest & object;
```

Defined in: [verify/lib/types/VerifyError.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifyError.ts#L7)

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

***

### VerifyPDS2Response

```ts
type VerifyPDS2Response = VerifyRequestResponse;
```

Defined in: [verify/lib/types/Response/PSD2RequestResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/PSD2RequestResponse.ts#L6)

Represents the response for a PSD2 verification request.

***

### VerifyRequest

```ts
type VerifyRequest = VerifyRequestResponse & object;
```

Defined in: [verify/lib/types/VerifyRequest.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifyRequest.ts#L6)

Represents a Verify request with an additional requestId property.

#### Type declaration

##### requestId

```ts
requestId: string;
```

The unique identifier for the Verify request.

***

### ~~VerifyRequestError~~

```ts
type VerifyRequestError = VerifyCheckResponse;
```

Defined in: [verify/lib/types/Response/VerifyCheckError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifyCheckError.ts#L6)

#### Deprecated

Please use VerifyCheckResponse instead

***

### VerifyRequestErrorResponse

```ts
type VerifyRequestErrorResponse = object;
```

Defined in: [verify/lib/types/Response/VerifyRequestError.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifyRequestError.ts#L4)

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

***

### VerifyRequestResponse

```ts
type VerifyRequestResponse = object;
```

Defined in: [verify/lib/types/Response/VerifyRequestResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifyRequestResponse.ts#L4)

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

***

### VerifyResponse

```ts
type VerifyResponse = object;
```

Defined in: [verify/lib/types/Response/VerifyResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifyResponse.ts#L6)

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

***

### VerifySearch

```ts
type VerifySearch = Omit<VerifySearchResponse, "checks"> & object;
```

Defined in: [verify/lib/types/VerifySearch.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifySearch.ts#L7)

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

***

### VerifySearchCheck

```ts
type VerifySearchCheck = VerifyCheckResponse & object;
```

Defined in: [verify/lib/types/VerifySearchCheck.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifySearchCheck.ts#L6)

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

***

### VerifySearchError

```ts
type VerifySearchError = VerifySearchErrorResponse & object;
```

Defined in: [verify/lib/types/VerifySearchError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/VerifySearchError.ts#L6)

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

***

### VerifySearchErrorResponse

```ts
type VerifySearchErrorResponse = object;
```

Defined in: [verify/lib/types/Response/VerifySearchErrorResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifySearchErrorResponse.ts#L6)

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

***

### VerifySearchResponse

```ts
type VerifySearchResponse = object;
```

Defined in: [verify/lib/types/Response/VerifySearchResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/verify/lib/types/Response/VerifySearchResponse.ts#L8)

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
