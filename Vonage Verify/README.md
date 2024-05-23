**Vonage Verify** • **Docs**

***

[Documentation](../README.md) / Vonage Verify

# Vonage Verify SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/verify?label=%40vonage%2Fverify&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Verify (for version 1) SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

Note: This package is only compatible with verify V1.

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

If you are updating from V2 to V3, please check the migration guide found [here](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/verify/v2_TO_v3_MIGRATION_GUIDE.md)

-   [Installation](#installation)
-   [Usage](#usage)
-   [Promises](#promises)
-   [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Verify API.

### With NPM

```bash
npm install @vonage/verify
```

### With Yarn

```bash
yarn add @vonage/verify
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `verify` property off of the client that you instantiate.

```js
const { Vonage } = require('@vonage/server-sdk')

const credentials = { 
  apiKey: API_KEY,
  apiSecret: API_SECRET,
}
const options = {}
const vonage = new Vonage(credentials, options)

vonage.verify
  .check(VERIFY_REQUEST_ID, CODE)
  .then((resp) => console.log(resp))
  .catch((err) => console.error(err))
```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if you only need to use the Verify API. All you need to do is `require('@vonage/verify')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/auth')
const { Verify } = require('@vonage/verify')

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET,
})
const options = {}
const verifyClient = new Verify(credentials, options)
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.vrify.check(VERIFY_REQUEST_ID, CODE)

vonage.verify
  .check(VERIFY_REQUEST_ID, CODE)
  .then((resp) => console.log(resp))
  .catch((err) => console.error(err))
```

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: ../../LICENSE.txt

## Enumerations

### CheckStatus

Enum representing the status of a verification check.

#### Enumeration Members

##### BARRED\_API\_KEY

> **BARRED\_API\_KEY**: `"8"`

The API key used in the verification request is barred.

###### Source

[verify/lib/enums/CheckStatus.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L43)

##### CODE\_MISMATCH

> **CODE\_MISMATCH**: `"16"`

Code mismatch in the verification request.

###### Source

[verify/lib/enums/CheckStatus.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L63)

##### CONCURRENT\_VERIFICATIONS

> **CONCURRENT\_VERIFICATIONS**: `"10"`

Concurrent verifications not allowed.

###### Source

[verify/lib/enums/CheckStatus.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L53)

##### DELIVERY\_FAILED

> **DELIVERY\_FAILED**: `"19"`

Delivery of the verification failed.

###### Source

[verify/lib/enums/CheckStatus.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L73)

##### FAILED\_TO\_PROCESS

> **FAILED\_TO\_PROCESS**: `"6"`

Failed to process the verification request.

###### Source

[verify/lib/enums/CheckStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L38)

##### INTERNAL\_ERROR

> **INTERNAL\_ERROR**: `"5"`

An internal error occurred during the verification process.

###### Source

[verify/lib/enums/CheckStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L33)

##### INVALID\_CODE

> **INVALID\_CODE**: `"17"`

Invalid verification code provided.

###### Source

[verify/lib/enums/CheckStatus.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L68)

##### INVALID\_CREDENTIALS

> **INVALID\_CREDENTIALS**: `"4"`

Invalid credentials were used in the verification request.

###### Source

[verify/lib/enums/CheckStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L28)

##### INVALID\_PARAM

> **INVALID\_PARAM**: `"3"`

An invalid parameter was provided in the verification request.

###### Source

[verify/lib/enums/CheckStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L23)

##### MISSING\_REQUIRED\_PARAM

> **MISSING\_REQUIRED\_PARAM**: `"2"`

A required parameter was missing in the verification request.

###### Source

[verify/lib/enums/CheckStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L18)

##### NON\_PERMITTED\_DESTINATION

> **NON\_PERMITTED\_DESTINATION**: `"29"`

Destination not permitted for verification.

###### Source

[verify/lib/enums/CheckStatus.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L83)

##### PARTNER\_QUOTA\_EXCEEDED

> **PARTNER\_QUOTA\_EXCEEDED**: `"9"`

Partner quota for verifications exceeded.

###### Source

[verify/lib/enums/CheckStatus.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L48)

##### PIN\_NOT\_SUPPORTED

> **PIN\_NOT\_SUPPORTED**: `"20"`

PIN not supported for verification.

###### Source

[verify/lib/enums/CheckStatus.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L78)

##### SUCCESS

> **SUCCESS**: `"0"`

The verification check was successful.

###### Source

[verify/lib/enums/CheckStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L8)

##### THROTTLED

> **THROTTLED**: `"1"`

The verification request was throttled.

###### Source

[verify/lib/enums/CheckStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L13)

##### UNSUPPORTED\_NETWORK

> **UNSUPPORTED\_NETWORK**: `"15"`

The network is not supported for verification.

###### Source

[verify/lib/enums/CheckStatus.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/CheckStatus.ts#L58)

***

### Command

Enum representing commands for controlling Verify requests.

#### Enumeration Members

##### CANCEL

> **CANCEL**: `"cancel"`

Command to request cancellation of the verification process.

###### Source

[verify/lib/enums/Command.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/Command.ts#L8)

##### TRIGGER\_NEXT\_EVENT

> **TRIGGER\_NEXT\_EVENT**: `"trigger_next_event"`

Command to trigger the next verification event (if any).

###### Source

[verify/lib/enums/Command.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/Command.ts#L13)

***

### SearchCheckStatus

Enum representing the status of a verification check during Verify search.

#### Enumeration Members

##### INVALID

> **INVALID**: `"INVALID"`

The verification check is invalid.

###### Source

[verify/lib/enums/SearchCheckStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/SearchCheckStatus.ts#L8)

##### VALID

> **VALID**: `"VALID"`

The verification check is valid.

###### Source

[verify/lib/enums/SearchCheckStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/SearchCheckStatus.ts#L13)

***

### SearchEventTypes

Enum representing the types of events that can occur during Verify search.

#### Enumeration Members

##### SMS

> **SMS**: `"SMS"`

Short Message Service (SMS) event.

###### Source

[verify/lib/enums/SearchEventTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/SearchEventTypes.ts#L13)

##### TTS

> **TTS**: `"TTS"`

Text-to-Speech event.

###### Source

[verify/lib/enums/SearchEventTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/SearchEventTypes.ts#L8)

***

### SearchStatus

Enum representing the status of a Verify search request.

#### Enumeration Members

##### CANCELLED

> **CANCELLED**: `"CANCELLED"`

The verification process was canceled by a Verify control request.

###### Source

[verify/lib/enums/SearchStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/SearchStatus.ts#L28)

##### EXPIRED

> **EXPIRED**: `"EXPIRED"`

Your user did not enter a code before the pin_expiry time elapsed.

###### Source

[verify/lib/enums/SearchStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/SearchStatus.ts#L23)

##### FAILED

> **FAILED**: `"FAILED"`

Your user entered an incorrect code more than three times.

###### Source

[verify/lib/enums/SearchStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/SearchStatus.ts#L18)

##### IN\_PROGRESS

> **IN\_PROGRESS**: `"IN PROGRESS"`

The search is still in progress.

###### Source

[verify/lib/enums/SearchStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/SearchStatus.ts#L8)

##### SUCCESS

> **SUCCESS**: `"SUCCESS"`

Your user entered a correct verification code.

###### Source

[verify/lib/enums/SearchStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/SearchStatus.ts#L13)

***

### VerifyLanguages

Enum representing supported languages for Verify requests.

#### Enumeration Members

##### ARABIC

> **ARABIC**: `"ar-xa"`

Arabic language (ar-xa).

###### Source

[verify/lib/enums/VerifyLanguages.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L8)

##### CHINESE\_MAINLAND

> **CHINESE\_MAINLAND**: `"zh-cn"`

Chinese language, Mainland (zh-cn).

###### Source

[verify/lib/enums/VerifyLanguages.ts:193](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L193)

##### CHINESE\_TAIWAN

> **CHINESE\_TAIWAN**: `"zh-tw"`

Chinese language, Taiwan (zh-tw).

###### Source

[verify/lib/enums/VerifyLanguages.ts:198](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L198)

##### CZECH

> **CZECH**: `"cs-cz"`

Czech language (cs-cz).

###### Source

[verify/lib/enums/VerifyLanguages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L13)

##### DANISH

> **DANISH**: `"da-dk"`

Danish language (da-dk).

###### Source

[verify/lib/enums/VerifyLanguages.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L28)

##### DUTCH

> **DUTCH**: `"nl-nl"`

Dutch language (nl-nl).

###### Source

[verify/lib/enums/VerifyLanguages.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L138)

##### ENGLISH\_AUSTRALIA

> **ENGLISH\_AUSTRALIA**: `"en-au"`

English language, Australia (en-au).

###### Source

[verify/lib/enums/VerifyLanguages.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L43)

##### ENGLISH\_INDIA

> **ENGLISH\_INDIA**: `"en-in"`

English language, India (en-in).

###### Source

[verify/lib/enums/VerifyLanguages.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L53)

##### ENGLISH\_UK

> **ENGLISH\_UK**: `"en-gb"`

English language, United Kingdom (en-gb).

###### Source

[verify/lib/enums/VerifyLanguages.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L48)

##### ENGLISH\_US

> **ENGLISH\_US**: `"en-us"`

English language, United States (en-us).

###### Source

[verify/lib/enums/VerifyLanguages.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L58)

##### FILIPINO

> **FILIPINO**: `"fil-ph"`

Filipino language (fil-ph).

###### Source

[verify/lib/enums/VerifyLanguages.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L83)

##### FINNISH

> **FINNISH**: `"fi-fi"`

Finnish language (fi-fi).

###### Source

[verify/lib/enums/VerifyLanguages.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L78)

##### FRENCH\_CANADA

> **FRENCH\_CANADA**: `"fr-ca"`

French language, Canada (fr-ca).

###### Source

[verify/lib/enums/VerifyLanguages.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L88)

##### FRENCH\_FRANCE

> **FRENCH\_FRANCE**: `"fr-fr"`

French language, France (fr-fr).

###### Source

[verify/lib/enums/VerifyLanguages.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L93)

##### GERMAN

> **GERMAN**: `"de-de"`

German language (de-de).

###### Source

[verify/lib/enums/VerifyLanguages.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L33)

##### GREEK

> **GREEK**: `"el-gr"`

Greek language (el-gr).

###### Source

[verify/lib/enums/VerifyLanguages.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L38)

##### HINDI

> **HINDI**: `"hi-in"`

Hindi language (hi-in).

###### Source

[verify/lib/enums/VerifyLanguages.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L98)

##### HUNGARIAN

> **HUNGARIAN**: `"hu-hu"`

Hungarian language (hu-hu).

###### Source

[verify/lib/enums/VerifyLanguages.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L103)

##### ICELANDIC

> **ICELANDIC**: `"is-is"`

Icelandic language (is-is).

###### Source

[verify/lib/enums/VerifyLanguages.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L113)

##### INDONESIAN

> **INDONESIAN**: `"id-id"`

Indonesian language (id-id).

###### Source

[verify/lib/enums/VerifyLanguages.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L108)

##### ITALIAN

> **ITALIAN**: `"it-it"`

Italian language (it-it).

###### Source

[verify/lib/enums/VerifyLanguages.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L118)

##### JAPANESE

> **JAPANESE**: `"ja-jp"`

Japanese language (ja-jp).

###### Source

[verify/lib/enums/VerifyLanguages.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L123)

##### KOREAN

> **KOREAN**: `"ko-kr"`

Korean language (ko-kr).

###### Source

[verify/lib/enums/VerifyLanguages.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L128)

##### NORWEGIAN

> **NORWEGIAN**: `"nb-no"`

Norwegian language (nb-no).

###### Source

[verify/lib/enums/VerifyLanguages.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L133)

##### POLISH

> **POLISH**: `"pl-pl"`

Polish language (pl-pl).

###### Source

[verify/lib/enums/VerifyLanguages.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L143)

##### PORTUGUESE\_BRAZIL

> **PORTUGUESE\_BRAZIL**: `"pt-br"`

Portuguese language, Brazil (pt-br).

###### Source

[verify/lib/enums/VerifyLanguages.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L148)

##### PORTUGUESE\_PORTUGAL

> **PORTUGUESE\_PORTUGAL**: `"pt-pt"`

Portuguese language, Portugal (pt-pt).

###### Source

[verify/lib/enums/VerifyLanguages.ts:153](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L153)

##### ROMANIAN

> **ROMANIAN**: `"ro-ro"`

Romanian language (ro-ro).

###### Source

[verify/lib/enums/VerifyLanguages.ts:158](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L158)

##### RUSSIAN

> **RUSSIAN**: `"ru-ru"`

Russian language (ru-ru).

###### Source

[verify/lib/enums/VerifyLanguages.ts:163](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L163)

##### SPANISH\_MEXICO

> **SPANISH\_MEXICO**: `"es-mx"`

Spanish language, Mexico (es-mx).

###### Source

[verify/lib/enums/VerifyLanguages.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L68)

##### SPANISH\_SPAIN

> **SPANISH\_SPAIN**: `"es-es"`

Spanish language, Spain (es-es).

###### Source

[verify/lib/enums/VerifyLanguages.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L63)

##### SPANISH\_US

> **SPANISH\_US**: `"es-us"`

Spanish language, United States (es-us).

###### Source

[verify/lib/enums/VerifyLanguages.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L73)

##### SWEDISH

> **SWEDISH**: `"sv-se"`

Swedish language (sv-se).

###### Source

[verify/lib/enums/VerifyLanguages.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L168)

##### THAI

> **THAI**: `"th-th"`

Thai language (th-th).

###### Source

[verify/lib/enums/VerifyLanguages.ts:173](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L173)

##### TURKISH

> **TURKISH**: `"tr-tr"`

Turkish language (tr-tr).

###### Source

[verify/lib/enums/VerifyLanguages.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L178)

##### VIETNAMESE

> **VIETNAMESE**: `"vi-vn"`

Vietnamese language (vi-vn).

###### Source

[verify/lib/enums/VerifyLanguages.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L183)

##### WELSH

> **WELSH**: `"cy-cy"`

Welsh language (cy-cy).

###### Source

[verify/lib/enums/VerifyLanguages.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L18)

##### WELSH\_UK

> **WELSH\_UK**: `"cy-gb"`

Welsh language, United Kingdom (cy-gb).

###### Source

[verify/lib/enums/VerifyLanguages.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L23)

##### YUE\_CHINESE\_CANTONESE

> **YUE\_CHINESE\_CANTONESE**: `"yue-cn"`

Yue Chinese Cantonese language (yue-cn).

###### Source

[verify/lib/enums/VerifyLanguages.ts:188](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/VerifyLanguages.ts#L188)

***

### VerifyWorkflows

Enum representing predefined Verify workflows.

#### Enumeration Members

##### SMS

> **SMS**: `"6"`

Workflow: SMS

###### Source

[verify/lib/enums/Workflows.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/Workflows.ts#L33)

##### SMS\_SMS

> **SMS\_SMS**: `"4"`

Workflow: SMS - SMS

###### Source

[verify/lib/enums/Workflows.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/Workflows.ts#L23)

##### SMS\_SMS\_TTS

> **SMS\_SMS\_TTS**: `"2"`

Workflow: SMS - SMS - TTS

###### Source

[verify/lib/enums/Workflows.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/Workflows.ts#L13)

##### SMS\_TTS

> **SMS\_TTS**: `"5"`

Workflow: SMS - TTS

###### Source

[verify/lib/enums/Workflows.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/Workflows.ts#L28)

##### SMS\_TTS\_TTS

> **SMS\_TTS\_TTS**: `"1"`

Workflow: SMS - TTS - TTS

###### Source

[verify/lib/enums/Workflows.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/Workflows.ts#L8)

##### TTS

> **TTS**: `"7"`

Workflow: TTS

###### Source

[verify/lib/enums/Workflows.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/Workflows.ts#L38)

##### TTS\_TTS

> **TTS\_TTS**: `"3"`

Workflow: TTS - TTS

###### Source

[verify/lib/enums/Workflows.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/enums/Workflows.ts#L18)

## Classes

### PSD2

Represents parameters for a PSD2 (Payment Services Directive 2) verification
request.

#### Implements

- [`PSD2Parameters`](README.md#psd2parameters)

#### Constructors

##### new PSD2()

> **new PSD2**(`phoneNumber`, `payee`, `amount`, `country`?, `codeLength`?, `language`?, `lg`?, `pinExpiry`?, `nextEventWait`?, `workflowId`?): [`PSD2`](README.md#psd2)

###### Parameters

• **phoneNumber**: `string`

• **payee**: `string`

• **amount**: `number`

• **country?**: `string`

• **codeLength?**: `number`

• **language?**: [`VerifyLanguages`](README.md#verifylanguages)

• **lg?**: [`VerifyLanguages`](README.md#verifylanguages)

• **pinExpiry?**: `number`

• **nextEventWait?**: `number`

• **workflowId?**: [`VerifyWorkflows`](README.md#verifyworkflows)

###### Returns

[`PSD2`](README.md#psd2)

###### Source

[verify/lib/classes/PSD2.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L59)

#### Properties

##### amount

> **amount**: `number`

The decimal amount of the payment to be confirmed, in Euros.

###### Implementation of

`PSD2Parameters.amount`

###### Source

[verify/lib/classes/PSD2.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L22)

##### codeLength?

> `optional` **codeLength**: `number`

The desired length of the verification code (optional).

###### Implementation of

`PSD2Parameters.codeLength`

###### Source

[verify/lib/classes/PSD2.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L32)

##### country?

> `optional` **country**: `string`

The country code associated with the phone number (optional).

###### Implementation of

`PSD2Parameters.country`

###### Source

[verify/lib/classes/PSD2.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L27)

##### ~~language?~~

> `optional` **language**: `string`

###### Deprecated

This property is deprecated. Use `lg` instead.

###### Source

[verify/lib/classes/PSD2.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L37)

##### lg?

> `optional` **lg**: [`VerifyLanguages`](README.md#verifylanguages)

The language for sending verification messages (optional).

###### Implementation of

`PSD2Parameters.lg`

###### Source

[verify/lib/classes/PSD2.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L42)

##### nextEventWait?

> `optional` **nextEventWait**: `number`

The duration in seconds to wait before sending the next verification event.

###### Implementation of

`PSD2Parameters.nextEventWait`

###### Source

[verify/lib/classes/PSD2.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L52)

##### number

> **number**: `string`

The phone number to be verified.

###### Implementation of

`PSD2Parameters.number`

###### Source

[verify/lib/classes/PSD2.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L12)

##### payee

> **payee**: `string`

The payee's name or identifier for the payment confirmation.

###### Implementation of

`PSD2Parameters.payee`

###### Source

[verify/lib/classes/PSD2.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L17)

##### pinExpiry?

> `optional` **pinExpiry**: `number`

The duration in seconds for which the verification code will be valid.

###### Implementation of

`PSD2Parameters.pinExpiry`

###### Source

[verify/lib/classes/PSD2.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L47)

##### workflowId?

> `optional` **workflowId**: [`VerifyWorkflows`](README.md#verifyworkflows)

The workflow ID for customizing the verification process (optional).

###### Implementation of

`PSD2Parameters.workflowId`

###### Source

[verify/lib/classes/PSD2.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/PSD2.ts#L57)

***

### Verification

Represents parameters for a verification request.

#### Implements

- [`VerificationParameters`](README.md#verificationparameters)

#### Constructors

##### new Verification()

> **new Verification**(`phoneNumber`, `brand`, `country`?, `senderId`?, `codeLength`?, `language`?, `lg`?, `pinExpiry`?, `nextEventWait`?, `workflowId`?): [`Verification`](README.md#verification)

###### Parameters

• **phoneNumber**: `string`

• **brand**: `string`

• **country?**: `string`

• **senderId?**: `string`

• **codeLength?**: `number`

• **language?**: [`VerifyLanguages`](README.md#verifylanguages)

• **lg?**: [`VerifyLanguages`](README.md#verifylanguages)

• **pinExpiry?**: `number`

• **nextEventWait?**: `number`

• **workflowId?**: [`VerifyWorkflows`](README.md#verifyworkflows)

###### Returns

[`Verification`](README.md#verification)

###### Source

[verify/lib/classes/Verification.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L59)

#### Properties

##### brand

> **brand**: `string`

The brand or application name associated with the verification request.

###### Implementation of

[`VerificationParameters`](README.md#verificationparameters).[`brand`](README.md#brand-1)

###### Source

[verify/lib/classes/Verification.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L16)

##### codeLength?

> `optional` **codeLength**: `number`

The desired length of the verification code (optional).

###### Implementation of

[`VerificationParameters`](README.md#verificationparameters).[`codeLength`](README.md#codelength-2)

###### Source

[verify/lib/classes/Verification.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L32)

##### country?

> `optional` **country**: `string`

The country code associated with the phone number (optional).

###### Implementation of

[`VerificationParameters`](README.md#verificationparameters).[`country`](README.md#country-2)

###### Source

[verify/lib/classes/Verification.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L21)

##### ~~language?~~

> `optional` **language**: `string`

###### Deprecated

This property is deprecated. Use `lg` instead.

###### Source

[verify/lib/classes/Verification.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L37)

##### lg?

> `optional` **lg**: [`VerifyLanguages`](README.md#verifylanguages)

The language for sending verification messages (optional).

###### Implementation of

[`VerificationParameters`](README.md#verificationparameters).[`lg`](README.md#lg-2)

###### Source

[verify/lib/classes/Verification.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L42)

##### nextEventWait?

> `optional` **nextEventWait**: `number`

The duration in seconds to wait before sending the next verification event.

###### Implementation of

[`VerificationParameters`](README.md#verificationparameters).[`nextEventWait`](README.md#nexteventwait-2)

###### Source

[verify/lib/classes/Verification.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L52)

##### number

> **number**: `string`

The phone number to be verified.

###### Implementation of

[`VerificationParameters`](README.md#verificationparameters).[`number`](README.md#number-2)

###### Source

[verify/lib/classes/Verification.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L11)

##### pinExpiry?

> `optional` **pinExpiry**: `number`

The duration in seconds for which the verification code will be valid.

###### Implementation of

[`VerificationParameters`](README.md#verificationparameters).[`pinExpiry`](README.md#pinexpiry-2)

###### Source

[verify/lib/classes/Verification.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L47)

##### senderId?

> `optional` **senderId**: `string`

The sender ID or phone number that will be used to send verification
messages (optional).

###### Implementation of

[`VerificationParameters`](README.md#verificationparameters).[`senderId`](README.md#senderid-1)

###### Source

[verify/lib/classes/Verification.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L27)

##### workflowId?

> `optional` **workflowId**: [`VerifyWorkflows`](README.md#verifyworkflows)

The workflow ID for customizing the verification process (optional).

###### Implementation of

[`VerificationParameters`](README.md#verificationparameters).[`workflowId`](README.md#workflowid-2)

###### Source

[verify/lib/classes/Verification.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/classes/Verification.ts#L57)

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

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Verify()

> **new Verify**(`credentials`, `options`?): [`Verify`](README.md#verify)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthParams`](../Vonage%20Auth/README.md#authparams) \| [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Verify`](README.md#verify)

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

##### authType?

> `protected` `optional` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.KEY_SECRET`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[verify/lib/verify.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/verify.ts#L57)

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

##### cancel()

> **cancel**(`requestId`): `Promise`\<[`VerifyControlResponse`](README.md#verifycontrolresponse) \| [`VerifyControlError`](README.md#verifycontrolerror)\>

Cancels a specific verification request.

###### Parameters

• **requestId**: `string`

The request ID of the verification to cancel.

###### Returns

`Promise`\<[`VerifyControlResponse`](README.md#verifycontrolresponse) \| [`VerifyControlError`](README.md#verifycontrolerror)\>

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

###### Source

[verify/lib/verify.ts:140](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/verify.ts#L140)

##### check()

> **check**(`requestId`, `code`): `Promise`\<[`VerifyCheck`](README.md#verifycheck) \| [`VerifyCheckError`](README.md#verifycheckerror)\>

Checks the verification code for a specific verification request.

###### Parameters

• **requestId**: `string`

The request ID of the verification to check.

• **code**: `string`

The verification code to check against.

###### Returns

`Promise`\<[`VerifyCheck`](README.md#verifycheck) \| [`VerifyCheckError`](README.md#verifycheckerror)\>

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

###### Source

[verify/lib/verify.ts:194](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/verify.ts#L194)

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

##### search()

> **search**(`requestId`): `Promise`\<[`VerifySearch`](README.md#verifysearch) \| [`VerifySearchError`](README.md#verifysearcherror)\>

Searches for the status of a verification request by its request ID.

###### Parameters

• **requestId**: `string`

The request ID of the verification to search for.

###### Returns

`Promise`\<[`VerifySearch`](README.md#verifysearch) \| [`VerifySearchError`](README.md#verifysearcherror)\>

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

###### Source

[verify/lib/verify.ts:229](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/verify.ts#L229)

##### sendControl()

> **sendControl**(`command`, `requestId`): `Promise`\<[`VerifyControlResponse`](README.md#verifycontrolresponse) \| [`VerifyControlError`](README.md#verifycontrolerror)\>

Sends a control command for a specific verification request.

###### Parameters

• **command**: [`Command`](README.md#command)

The control command to send, either "cancel" or "trigger_next_event".

• **requestId**: `string`

The request ID of the verification to control.

###### Returns

`Promise`\<[`VerifyControlResponse`](README.md#verifycontrolresponse) \| [`VerifyControlError`](README.md#verifycontrolerror)\>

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

###### Source

[verify/lib/verify.ts:97](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/verify.ts#L97)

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

##### start()

> **start**(`request`): `Promise`\<[`VerifyRequest`](README.md#verifyrequest) \| [`VerifyError`](README.md#verifyerror)\>

Starts a verification request.

###### Parameters

• **request**: [`VerificationParameters`](README.md#verificationparameters) \| [`PSD2Parameters`](README.md#psd2parameters)

The verification parameters for the request.

###### Returns

`Promise`\<[`VerifyRequest`](README.md#verifyrequest) \| [`VerifyError`](README.md#verifyerror)\>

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

###### Source

[verify/lib/verify.ts:281](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/verify.ts#L281)

##### trigger()

> **trigger**(`requestId`): `Promise`\<[`VerifyControlResponse`](README.md#verifycontrolresponse) \| [`VerifyControlError`](README.md#verifycontrolerror)\>

Triggers the next verification event for a specific verification request.

###### Parameters

• **requestId**: `string`

The request ID of the verification to trigger the next event for.

###### Returns

`Promise`\<[`VerifyControlResponse`](README.md#verifycontrolresponse) \| [`VerifyControlError`](README.md#verifycontrolerror)\>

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

###### Source

[verify/lib/verify.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/verify.ts#L168)

## Interfaces

### VerificationParameters

Represents parameters for a verification request.

#### Properties

##### brand

> **brand**: `string`

An 18-character alphanumeric string you can use to personalize the
verification request SMS body, to help users identify your company or
application name. For example: "Your Acme Inc PIN is ..."

###### Source

[verify/lib/types/VerificationParams.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L18)

##### codeLength?

> `optional` **codeLength**: `number`

(Optional) The length of the verification code.

###### Source

[verify/lib/types/VerificationParams.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L38)

##### country?

> `optional` **country**: `string`

(Optional) The two-character country code if the number is not provided in
international format or if you are not sure if the number is correctly
formatted. Verify will then format the number for you.

###### Source

[verify/lib/types/VerificationParams.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L25)

##### lg?

> `optional` **lg**: [`VerifyLanguages`](README.md#verifylanguages)

(Optional) The language used for the Verify request.

###### Source

[verify/lib/types/VerificationParams.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L43)

##### nextEventWait?

> `optional` **nextEventWait**: `number`

(Optional) The wait time in seconds between attempts to deliver the
verification code.

###### Source

[verify/lib/types/VerificationParams.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L55)

##### number

> **number**: `string`

The mobile or landline phone number to verify. Unless you are setting
country explicitly, this number must be in E.164 format.

###### Source

[verify/lib/types/VerificationParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L11)

##### pinCode?

> `optional` **pinCode**: `string`

(Optional) A custom PIN to send to the user. If a PIN is not provided,
Verify will generate a random PIN for you. This feature is not enabled by
default - please discuss with your Account Manager if you would like it
enabled. If this feature is not enabled on your account, error status 20
will be returned.

###### Source

[verify/lib/types/VerificationParams.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L70)

##### pinExpiry?

> `optional` **pinExpiry**: `number`

(Optional) How long the generated verification code is valid for,
in seconds.

###### Source

[verify/lib/types/VerificationParams.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L49)

##### senderId?

> `optional` **senderId**: `string`

(Optional) An 11-character alphanumeric string that represents the identity
of the sender of the verification request. Depending on the destination of
the phone number you are sending the verification SMS to, restrictions
might apply.

###### Source

[verify/lib/types/VerificationParams.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L33)

##### workflowId?

> `optional` **workflowId**: [`VerifyWorkflows`](README.md#verifyworkflows)

(Optional) Selects the predefined sequence of SMS and TTS (Text To Speech)
actions to use in order to convey the PIN to your user.

###### Source

[verify/lib/types/VerificationParams.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationParams.ts#L61)

## Type Aliases

### ~~CheckInformation~~

> **CheckInformation**: [`SearchEventInformationResponse`](README.md#searcheventinformationresponse)

Represents the information of a check event response.

#### Deprecated

Please use SearchEventInformation instead

#### Source

[verify/lib/types/Response/CheckInformation.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/CheckInformation.ts#L8)

***

### ~~EventInformation~~

> **EventInformation**: [`SearchEventInformationResponse`](README.md#searcheventinformationresponse)

Represents the event information for a response.

#### Deprecated

please use SearchEventInformation instead

#### Source

[verify/lib/types/Response/EventInformation.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/EventInformation.ts#L7)

***

### PSD2Parameters

> **PSD2Parameters**: `Omit`\<[`VerificationParameters`](README.md#verificationparameters), `"brand"` \| `"senderId"` \| `"pinCode"`\> & `object`

Represents parameters for a PSD2 (Payment Services Directive 2)
verification request.

#### Type declaration

##### amount

> **amount**: `number`

The decimal amount of the payment to be confirmed, in Euros.

##### payee

> **payee**: `string`

The payee's name or identifier for the payment confirmation.

#### Source

[verify/lib/types/PSD2Parameters.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/PSD2Parameters.ts#L7)

***

### ~~PSD2Request~~

> **PSD2Request**: [`PSD2Parameters`](README.md#psd2parameters)

#### Deprecated

please use PSD2Parameters

#### Source

[verify/lib/types/PSD2Request.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/PSD2Request.ts#L6)

***

### SearchCheckInformationResponse

> **SearchCheckInformationResponse**: `object`

Represents the response data for searching check information.

#### Type declaration

##### code

> **code**: `string`

The code associated with the check information.

##### date\_received

> **date\_received**: `string`

The date when the check information was received.

##### ip\_address

> **ip\_address**: `string`

The IP address associated with the check information.

##### status

> **status**: [`SearchCheckStatus`](README.md#searchcheckstatus)

The status of the search check.

#### Source

[verify/lib/types/Response/SearchCheckInformationResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/SearchCheckInformationResponse.ts#L6)

***

### SearchEventInformationResponse

> **SearchEventInformationResponse**: `object`

Represents the response for searching event information.

#### Type declaration

##### id

> **id**: `string`

The ID of the event.

##### type

> **type**: [`SearchEventTypes`](README.md#searcheventtypes)

The type of the event.

#### Source

[verify/lib/types/Response/SearchEventInformationResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/SearchEventInformationResponse.ts#L6)

***

### UblockRequestResponse

> **UblockRequestResponse**: `object`

Represents the response of an unblock request.

#### Type declaration

##### network

> **network**: `string`

The network associated with the unblock request.

##### unblocked\_until

> **unblocked\_until**: `string`

The date and time until which the unblock is valid.

#### Source

[verify/lib/types/Response/UnblockRequestResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/UnblockRequestResponse.ts#L7)

***

### ~~VerificationRequest~~

> **VerificationRequest**: [`VerificationParameters`](README.md#verificationparameters)

Represents a verification request.

#### Deprecated

please use VerificationParameters

#### Source

[verify/lib/types/VerificationRequest.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerificationRequest.ts#L8)

***

### ~~VerifyCancelResponse~~

> **VerifyCancelResponse**: [`VerifyControlResponse`](README.md#verifycontrolresponse) & `object`

Represents the response for cancelling a verification request.

#### Deprecated

Please use VerifyControlResponse instead

#### Type declaration

##### ~~command~~

> **command**: [`CANCEL`](README.md#cancel)

The command type for the response, which is "CANCEL".

#### Source

[verify/lib/types/Response/VerifyCancelResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifyCancelResponse.ts#L9)

***

### VerifyCheck

> **VerifyCheck**: [`VerifyRequestResponse`](README.md#verifyrequestresponse) & `object`

Represents a Verify Check response.

#### Type declaration

##### errorText?

> `optional` **errorText**: `string`

The error message, if any, associated with the Verify Check.

##### estimatedPriceMessagesSent?

> `optional` **estimatedPriceMessagesSent**: `string`

The estimated price for the messages sent during the Verify Check.

##### eventId?

> `optional` **eventId**: `string`

The unique identifier for the Verify event.

##### requestId

> **requestId**: `string`

The unique identifier for the Verify request.

#### Source

[verify/lib/types/VerifyCheck.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifyCheck.ts#L6)

***

### VerifyCheckError

> **VerifyCheckError**: [`VerifyCheckErrorResponse`](README.md#verifycheckerrorresponse) & `object`

Represents an error that occurred during the verification check process.

#### Type declaration

##### errorId

> **errorId**: `string`

The unique identifier of the error.

##### requestId

> **requestId**: `string`

The unique identifier of the request.

#### Source

[verify/lib/types/VerifyCheckError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifyCheckError.ts#L6)

***

### VerifyCheckErrorResponse

> **VerifyCheckErrorResponse**: `object`

Represents the response object for a failed verification check.

#### Type declaration

##### error\_text

> **error\_text**: `string`

The error message associated with the failed verification check.

##### request\_id

> **request\_id**: `string`

The unique identifier for the verification request.

##### status

> **status**: [`CheckStatus`](README.md#checkstatus)

The status of the verification check.

#### Source

[verify/lib/types/Response/VerifyCheckErrorResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifyCheckErrorResponse.ts#L6)

***

### VerifyCheckResponse

> **VerifyCheckResponse**: `object`

Represents the response object for the Verify Check API.

#### Type declaration

##### currency?

> `optional` **currency**: `string`

The currency of the price.

##### event\_id?

> `optional` **event\_id**: `string`

The unique identifier for the verification event.

##### price?

> `optional` **price**: `string`

The price of the verification check.

##### request\_id

> **request\_id**: `string`

The unique identifier for the verification request.

##### status

> **status**: [`CheckStatus`](README.md#checkstatus)

The status of the verification check.

#### Source

[verify/lib/types/Response/VerifyCheckResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifyCheckResponse.ts#L6)

***

### ~~VerifyClassParameters~~

> **VerifyClassParameters**: [`AuthParams`](../Vonage%20Auth/README.md#authparams) & [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions) & `object`

Represents parameters for configuring the VerifyClass.

#### Deprecated

The class will set the correct type

#### Type declaration

##### ~~auth?~~

> `optional` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

(Optional) An authentication interface to use for authentication.

#### Source

[verify/lib/types/VerifyClassParameters.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifyClassParameters.ts#L9)

***

### VerifyControl

> **VerifyControl**: [`VerifyControlResponse`](README.md#verifycontrolresponse)

Represents the VerifyControl type.

#### Source

[verify/lib/types/VerifyControl.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifyControl.ts#L6)

***

### VerifyControlError

> **VerifyControlError**: `object`

Represents an error that occurred during the verification control process.

#### Type declaration

##### errorText

> **errorText**: `string`

The error message associated with the verification control error.

##### status

> **status**: [`CheckStatus`](README.md#checkstatus)

The status of the verification control.

#### Source

[verify/lib/types/VerifyControlError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifyControlError.ts#L6)

***

### VerifyControlErrorResponse

> **VerifyControlErrorResponse**: `object`

Represents an error response for a Verify control operation.

#### Type declaration

##### error\_text

> **error\_text**: `string`

The error text providing more information about the error.

##### status

> **status**: [`CheckStatus`](README.md#checkstatus)

The status code indicating the outcome of the operation.

#### Source

[verify/lib/types/Response/VerifyControlError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifyControlError.ts#L6)

***

### VerifyControlResponse

> **VerifyControlResponse**: `object`

Represents the response for a Verify control operation.

#### Type declaration

##### command

> **command**: [`Command`](README.md#command)

The command associated with the Verify control operation.

##### status

> **status**: `string`

The status code indicating the outcome of the operation.

#### Source

[verify/lib/types/Response/VerifyControlResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifyControlResponse.ts#L6)

***

### VerifyError

> **VerifyError**: [`VerifyRequest`](README.md#verifyrequest) & `object`

Represents an error response for a Verify operation with additional
error-related properties.

#### Type declaration

##### errorText

> **errorText**: `string`

The error text providing more information about the error

##### error\_text

> **error\_text**: `string`

The error text providing more information about the error.

##### network?

> `optional` **network**: `string`

(Optional) The network associated with the error.

#### Source

[verify/lib/types/VerifyError.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifyError.ts#L7)

***

### VerifyPDS2Response

> **VerifyPDS2Response**: [`VerifyRequestResponse`](README.md#verifyrequestresponse)

Represents the response for a PSD2 verification request.

#### Source

[verify/lib/types/Response/PSD2RequestResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/PSD2RequestResponse.ts#L6)

***

### VerifyRequest

> **VerifyRequest**: [`VerifyRequestResponse`](README.md#verifyrequestresponse) & `object`

Represents a Verify request with an additional requestId property.

#### Type declaration

##### requestId

> **requestId**: `string`

The unique identifier for the Verify request.

#### Source

[verify/lib/types/VerifyRequest.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifyRequest.ts#L6)

***

### ~~VerifyRequestError~~

> **VerifyRequestError**: [`VerifyCheckResponse`](README.md#verifycheckresponse)

#### Deprecated

Please use VerifyCheckResponse instead

#### Source

[verify/lib/types/Response/VerifyCheckError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifyCheckError.ts#L6)

***

### VerifyRequestErrorResponse

> **VerifyRequestErrorResponse**: `object`

Represents an error response for a Verify request operation.

#### Type declaration

##### error\_text

> **error\_text**: `string`

The error text providing more information about the error.

##### network?

> `optional` **network**: `string`

(Optional) The network associated with the error.

##### request\_id?

> `optional` **request\_id**: `string`

(Optional) The unique identifier for the Verify request.

##### status

> **status**: `string`

The status code indicating the outcome of the operation.

#### Source

[verify/lib/types/Response/VerifyRequestError.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifyRequestError.ts#L4)

***

### VerifyRequestResponse

> **VerifyRequestResponse**: `object`

Represents the response for a Verify request operation.

#### Type declaration

##### request\_id

> **request\_id**: `string`

The unique identifier for the Verify request.

##### status

> **status**: `string`

The status code indicating the outcome of the operation.

#### Source

[verify/lib/types/Response/VerifyRequestResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifyRequestResponse.ts#L4)

***

### VerifyResponse

> **VerifyResponse**: `object`

Represents the response for a Verify operation.

#### Type declaration

##### request\_id

> **request\_id**: `string`

The unique identifier for the Verify request.

##### status

> **status**: [`CheckStatus`](README.md#checkstatus)

The status code indicating the outcome of the operation.

#### Source

[verify/lib/types/Response/VerifyResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifyResponse.ts#L6)

***

### VerifySearch

> **VerifySearch**: `Omit`\<[`VerifySearchResponse`](README.md#verifysearchresponse), `"checks"`\> & `object`

Represents the response for a Verify search operation.

#### Type declaration

##### accountId

> **accountId**: `string`

The Vonage account ID associated with the request.

##### checks

> **checks**: [`VerifySearchCheck`](README.md#verifysearchcheck)[]

The list of verification checks made for this verification and
their outcomes.

##### dateFinalized

> **dateFinalized**: `string`

The date and time the verification request was completed in the
format 'YYYY-MM-DD HH:MM:SS'.

##### dateSubmitted

> **dateSubmitted**: `string`

The date and time the verification request was submitted in the
format 'YYYY-MM-DD HH:MM:SS'.

##### estimatedPriceMessagesSent

> **estimatedPriceMessagesSent**: `string`

The estimated cost of messages sent during the verification process.

##### firstEventDate?

> `optional` **firstEventDate**: `string`

(Optional) The time the first verification attempt was made in the
format 'YYYY-MM-DD HH:MM:SS'.

##### lastEventDate?

> `optional` **lastEventDate**: `string`

(Optional) The time the last verification attempt was made in the
format 'YYYY-MM-DD HH:MM:SS'.

##### requestId

> **requestId**: `string`

The unique identifier for the Verify request.

##### senderId

> **senderId**: `string`

The sender ID provided in the Verify request.

#### Source

[verify/lib/types/VerifySearch.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifySearch.ts#L7)

***

### VerifySearchCheck

> **VerifySearchCheck**: [`VerifyCheckResponse`](README.md#verifycheckresponse) & `object`

Represents a verification check result as part of a Verify search operation.

#### Type declaration

##### dateReceived

> **dateReceived**: `string`

The date and time this check was received in the format
'YYYY-MM-DD HH:MM:SS'.

##### ipAddress

> **ipAddress**: `string`

The IP address associated with this verification check.

#### Source

[verify/lib/types/VerifySearchCheck.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifySearchCheck.ts#L6)

***

### VerifySearchError

> **VerifySearchError**: [`VerifySearchErrorResponse`](README.md#verifysearcherrorresponse) & `object`

Represents an error response for a Verify search operation.

#### Type declaration

##### errorText

> **errorText**: `string`

A descriptive error message providing more information about the error.

##### requestId

> **requestId**: `string`

The unique identifier for the Verify request that resulted in an error.

#### Source

[verify/lib/types/VerifySearchError.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/VerifySearchError.ts#L6)

***

### VerifySearchErrorResponse

> **VerifySearchErrorResponse**: `object`

Represents an error response for a Verify search operation.

#### Type declaration

##### error\_text

> **error\_text**: `string`

The error text providing more information about the error.

##### request\_id

> **request\_id**: `string`

The unique identifier for the Verify request.

##### status

> **status**: [`SearchStatus`](README.md#searchstatus)

The status code indicating the outcome of the search operation.

#### Source

[verify/lib/types/Response/VerifySearchErrorResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifySearchErrorResponse.ts#L6)

***

### VerifySearchResponse

> **VerifySearchResponse**: `object`

Represents the response for a Verify search operation.

#### Type declaration

##### account\_id

> **account\_id**: `string`

The account ID associated with the request.

##### checks

> **checks**: [`SearchCheckInformationResponse`](README.md#searchcheckinformationresponse)[]

The list of checks made for this verification and their outcomes.

##### currency

> **currency**: `string`

The currency code.

##### date\_finalized

> **date\_finalized**: `string`

The date and time the verification request was completed.

##### date\_submitted

> **date\_submitted**: `string`

The date and time the verification request was submitted.

##### estimated\_price\_messages\_sent

> **estimated\_price\_messages\_sent**: `string`

The estimated cost of messages sent for the verification process.

##### events

> **events**: [`SearchEventInformationResponse`](README.md#searcheventinformationresponse)[]

The events that have taken place to verify this number, and their
unique identifiers.

##### first\_event\_date

> **first\_event\_date**: `string`

The time the first verification attempt was made.

##### last\_event\_date

> **last\_event\_date**: `string`

The time the last verification attempt was made.

##### number

> **number**: `string`

The phone number this verification request was used for.

##### price

> **price**: `string`

The cost incurred for this verification request.

##### request\_id

> **request\_id**: `string`

The unique identifier for the Verify request.

##### sender\_id

> **sender\_id**: `string`

The sender ID provided in the Verify request.

##### status

> **status**: [`SearchStatus`](README.md#searchstatus)

The status code indicating the outcome of the search operation.

#### Source

[verify/lib/types/Response/VerifySearchResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/verify/lib/types/Response/VerifySearchResponse.ts#L8)
