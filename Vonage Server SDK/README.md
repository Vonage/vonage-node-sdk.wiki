**Vonage Server SDK** • **Docs**

***

[Documentation](../README.md) / Vonage Server SDK

# Vonage Server SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/server-sdk?label=%40vonage%2Fserver-sdk&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Node.JS Server SDK for [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

* [Installation](#installation)
* [Constructor](#constructor)
* [Promises](#promises)
* [Testing](#testing)
* [Examples](#examples)
* [References](#references)

## Installation

### With NPM

```bash
npm install @vonage/server-sdk
```

### With Yarn

```bash
yarn add @vonage/server-sdk
```

## Constructor

```js
const { Vonage } = require('@vonage/server-sdk');

const vonage = new Vonage(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.sms.send({
    to: '15552220000',
    from: '15559992222',
    text: 'This is a test',
});
```

## Testing

Run:

```bash
npm run test
```

Or to continually watch and run tests as you change the code:

```bash
npm run test-watch
```

## Examples

See the [Vonage Node Quickstarts repo](https://github.com/Vonage/vonage-node-code-snippets).

## References

You can find more information for each product below:

* [Accounts][applications]
* [Applications](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/applications/README.md)
* [Audit](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/audit/README.md)
* [Auth][auth]
* [JWT][jwt]
* [Messages](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/messages/README.md)
* [Number Insight V2](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/number-insight-v2/README.md)
* [Number Insights](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/number-insights/README.md)
* [Numbers](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/numbers/README.md)
* [Pricing](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/pricing/README.md)
* [Server Client][server-client]
* [Server SDK](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-sdk/README.md)
* [SMS][sms]
* [Sub Accounts](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/subaccounts/README.md)
* [Verify](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/verify/README.md)
* [Verify V2](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/verify2/README.md)
* [Vetch](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/vetch/README.md)
* [Video](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/video/README.md)
* [Voice][voice]

## Supported APIs

The following is a list of Vonage APIs and whether the Node Server SDK provides support for them:

| API                   |  API Release Status  | Supported? |
|-----------------------|:--------------------:|:----------:|
| Account API           | General Availability |     ✅     |
| Alerts API            | General Availability |     ✅     |
| Application API       | General Availability |     ✅     |
| Audit API             |         Beta         |     ✅     |
| Conversation API      |         Beta         |     ❌     |
| Dispatch API          |         Beta         |     ❌     |
| External Accounts API |         Beta         |     ❌     |
| Media API             |         Beta         |     ❌     |
| Messages API          |         Beta         |     ✅     |
| Number Insight V2 API |         Beta         |     ✅     |
| Number Insights API   | General Availability |     ✅     |
| Number Management API | General Availability |     ✅     |
| Pricing API           | General Availability |     ✅     |
| Proactive Connect API |          Beta        |     ✅     |
| Redact API            |  Developer Preview   |     ✅     |
| Reports API           |         Beta         |     ❌     |
| SMS API               | General Availability |     ✅     |
| Sub Accounts          |         Beta         |     ✅     |
| Users                 | General Availability |     ✅     |
| Verify API            | General Availability |     ✅     |
| Verify v2 API         | General Availability |     ✅     |
| Video API             | General Availability |     ✅     |
| Voice API             | General Availability |     ✅     |

### V2 Migrations

While most of the V2 functions have been ported into their own package, some of the functions have not been ported or were removed. Below is a list of those changes:

| V2 Function                 | Status          | Note                                                   |
|-----------------------------|:---------------:|:------------------------------------------------------:|
| `vonage.conversion`         | _REMOVED_       |                                                        |
| `vonage.conversation`       | Not Implemented | This was only released as a beta package               |
| `vonage.app`                | Moved           | Moved to [Applications][applications]                  |
| `vonage.files`              | Moved           | Move to [ServerClient][server-client]                  |
| `vonage.message`            | Moved           | Moved to [SMS][sms]                                    |
| `vonage.generateJwt`        | Moved           | Was moved to [JWT][jwt]                                |
| `vonage.generateSignature`  | Moved           | Was moved to [SMS][sms] and [Voice][voice]             |
| `vonage.calls`              | Moved           | Was moved to [Voice][voice]                            |
| `vonage.credentials`        | Updated         | Options can be found in [Server Client][server-client] |
| `vonage.options`            | Updated         | Options can be found in [Server Client][server-client] |
| `vonage.options.httpClient` | _Removed_       |                                                        |
| `vonage.options.userAgent`  | Moved           | Options can be found in [Server Client][server-client] |

For more information, check out each packages migration guide.

[applications]: https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/applications/README.md
[auth]: https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md
[sms]: https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/sms/README.md
[server-client]: https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md
[jwt]: https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/jwt/README.md
[voice]: https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/voice/README.md
[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: LICENSE.txt

## Classes

### Vonage

Represents the Vonage SDK for interacting with Vonage APIs.

#### Constructors

##### new Vonage()

> **new Vonage**(`credentials`, `options`?): [`Vonage`](README.md#vonage)

The credentials used for authentication.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication credentials.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration parameters.

###### Returns

[`Vonage`](README.md#vonage)

###### Source

[vonage.ts:112](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L112)

#### Properties

##### accounts

> **accounts**: [`Accounts`](../Vonage%20Accounts/README.md#accounts)

Provides access to the Accounts API.

###### Source

[vonage.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L35)

##### applications

> **applications**: [`Applications`](../Vonage%20JWT/README.md#applications)

Provides access to the Applications API.

###### Source

[vonage.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L40)

##### conversations

> **conversations**: [`Conversations`](../Vonage%20Conversations/README.md#conversations)

Provides access to the Conversations API.

###### Source

[vonage.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L105)

##### credentials

> `protected` **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The credentials used for authentication.

###### Source

[vonage.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L25)

##### messages

> **messages**: [`Messages`](../Vonage%20Messages/README.md#messages)

Provides access to the Messages API.

###### Source

[vonage.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L45)

##### numberInsights

> **numberInsights**: [`NumberInsights`](../Vonage%20JWT/README.md#numberinsights)

Provides access to the Number Insights API.

###### Source

[vonage.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L50)

##### numbers

> **numbers**: [`Numbers`](../Vonage%20Numbers/README.md#numbers)

Provides access to the Numbers API.

###### Source

[vonage.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L55)

##### options

> `protected` **options**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration parameters.

###### Source

[vonage.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L30)

##### pricing

> **pricing**: [`Pricing`](../Vonage%20Pricing/README.md#pricing)

Provides access to the Pricing API.

###### Source

[vonage.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L60)

##### redact

> **redact**: [`Redact`](../Vonage%20Redact/README.md#redact)

Provides access to the Redact API.

###### Source

[vonage.ts:65](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L65)

##### secrets

> **secrets**: [`Secrets`](../Vonage%20Accounts/README.md#secrets)

Provides access to the Secrets API.

###### Source

[vonage.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L70)

##### sms

> **sms**: [`SMS`](../Vonage%20SMS/README.md#sms)

Provides access to the SMS API.

###### Source

[vonage.ts:75](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L75)

##### users

> **users**: [`Users`](../Vonage%20Users/README.md#users)

Provides access to the Users API.

###### Source

[vonage.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L80)

##### verify

> **verify**: [`Verify`](../Vonage%20Verify/README.md#verify)

Provides access to the Verify API.

###### Source

[vonage.ts:90](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L90)

##### verify2

> **verify2**: [`Verify2`](../Vonage%20Verify%20v2/README.md#verify2)

Provides access to the Verify V2 API.

###### Source

[vonage.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L85)

##### video

> **video**: [`Video`](../Vonage%20Video/README.md#video)

Provides access to the Video API.

###### Source

[vonage.ts:100](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L100)

##### voice

> **voice**: [`Voice`](../Vonage%20Voice/README.md#voice)

Provides access to the Voice API.

###### Source

[vonage.ts:95](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/server-sdk/lib/vonage.ts#L95)
