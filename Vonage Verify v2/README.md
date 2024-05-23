**Vonage Verify v2** • **Docs**

***

[Documentation](../README.md) / Vonage Verify v2

# Vonage Verify SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/verify2?label=%40vonage%2Fverify2&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Verify (for version 2) SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

-   [Installation](#installation)
-   [Usage](#usage)
-   [Promises](#promises)
-   [Testing](#testing)

## Installation

### With NPM

```bash
npm install @vonage/verify2
```

### With Yarn

```bash
yarn add @vonage/verify2
```

## Usage

Unlike the other SDK's this package is not include in the [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk)

```js
const { Auth } = require('@vonage/auth')
const { Verify2 } = require('@vonage/verify2')

const credentials = new Auth({
  applicationId: APP_ID,
  privateKey: PRIAVTE_KEY,
})
const options = {}
const verifyClient = new Verify2(credentials, options)
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await verifyClient.checkCode(VERIFY_REQUEST_ID, CODE)

vonage.verify2
  .checkCode(VERIFY_REQUEST_ID, CODE)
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

### Channels

Enum representing different communication channels for verification.

#### Enumeration Members

##### EMAIL

> **EMAIL**: `"email"`

Email channel for verification.

###### Source

[verify2/lib/enums/channels.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/channels.ts#L28)

##### SMS

> **SMS**: `"sms"`

SMS channel for verification.

###### Source

[verify2/lib/enums/channels.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/channels.ts#L8)

##### VOICE

> **VOICE**: `"voice"`

Voice channel for verification.

###### Source

[verify2/lib/enums/channels.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/channels.ts#L23)

##### WHATSAPP

> **WHATSAPP**: `"whatsapp"`

WhatsApp channel for verification.

###### Source

[verify2/lib/enums/channels.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/channels.ts#L13)

##### WHATSAPP\_INTERACTIVE

> **WHATSAPP\_INTERACTIVE**: `"whatsapp_interactive"`

Interactive WhatsApp channel for verification.

###### Source

[verify2/lib/enums/channels.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/channels.ts#L18)

***

### EventStatus

Enum representing the status of an event in the verification process.

#### Enumeration Members

##### COMPLETED

> **COMPLETED**: `"completed"`

The event has been completed successfully.

###### Source

[verify2/lib/enums/eventStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/eventStatus.ts#L8)

##### FAILED

> **FAILED**: `"failed"`

The event has failed.

###### Source

[verify2/lib/enums/eventStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/eventStatus.ts#L13)

##### REJECTED

> **REJECTED**: `"rejected"`

The event has been rejected.

###### Source

[verify2/lib/enums/eventStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/eventStatus.ts#L23)

##### USER\_REJECTED

> **USER\_REJECTED**: `"user_rejected"`

The user has rejected the event.

###### Source

[verify2/lib/enums/eventStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/eventStatus.ts#L18)

***

### RequestStatus

Enum representing the status of a verification request.

#### Enumeration Members

##### COMPLETED

> **COMPLETED**: `"completed"`

The verification request has been completed successfully.

###### Source

[verify2/lib/enums/requestStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/requestStatus.ts#L8)

##### EXPIRED

> **EXPIRED**: `"expired"`

The verification request has expired.

###### Source

[verify2/lib/enums/requestStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/requestStatus.ts#L18)

##### FAILED

> **FAILED**: `"failed"`

The verification request has failed.

###### Source

[verify2/lib/enums/requestStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/requestStatus.ts#L13)

***

### RequestWorkflowStatus

Enum representing the status of a verification request workflow step.

#### Enumeration Members

##### COMPLETED

> **COMPLETED**: `"completed"`

The workflow step has been completed successfully.

###### Source

[verify2/lib/enums/requestWorkflowsStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L13)

##### EXPIRED

> **EXPIRED**: `"expired"`

The workflow step has expired.

###### Source

[verify2/lib/enums/requestWorkflowsStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L23)

##### FAILED

> **FAILED**: `"failed"`

The workflow step has failed.

###### Source

[verify2/lib/enums/requestWorkflowsStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L18)

##### UNUSED

> **UNUSED**: `"unused"`

The workflow step is unused.

###### Source

[verify2/lib/enums/requestWorkflowsStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L8)

##### USER\_REJECTED

> **USER\_REJECTED**: `"user_rejected"`

The user has rejected the workflow step.

###### Source

[verify2/lib/enums/requestWorkflowsStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L28)

***

### SilenAuthStatus

Enum representing the status of Silent Authentication.

#### Enumeration Members

##### ACTION\_PENDING

> **ACTION\_PENDING**: `"action_pending"`

An action is pending for Silent Authentication.

###### Source

[verify2/lib/enums/silentAuthStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/silentAuthStatus.ts#L28)

##### COMPLETED

> **COMPLETED**: `"completed"`

Silent Authentication has been completed successfully.

###### Source

[verify2/lib/enums/silentAuthStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/silentAuthStatus.ts#L8)

##### EXPIRED

> **EXPIRED**: `"expired"`

Silent Authentication has expired.

###### Source

[verify2/lib/enums/silentAuthStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/silentAuthStatus.ts#L23)

##### FAILED

> **FAILED**: `"failed"`

Silent Authentication has failed.

###### Source

[verify2/lib/enums/silentAuthStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/silentAuthStatus.ts#L13)

##### USER\_REJECTED

> **USER\_REJECTED**: `"user_rejected"`

The user has rejected Silent Authentication.

###### Source

[verify2/lib/enums/silentAuthStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/silentAuthStatus.ts#L18)

***

### SilentAuthChannel

Enum representing the Silent Authentication channel.

#### Enumeration Members

##### SILENT\_AUTH

> **SILENT\_AUTH**: `"silent_auth"`

Silent Authentication channel for verification.

###### Source

[verify2/lib/enums/channels.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/channels.ts#L38)

***

### VerifyLocale

Enum representing different locales for verification.

#### Enumeration Members

##### DE\_DE

> **DE\_DE**: `"de-de"`

German (Germany) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L43)

##### EN\_GB

> **EN\_GB**: `"en-gb"`

English (United Kingdom) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L13)

##### EN\_US

> **EN\_US**: `"en-us"`

English (United States) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L8)

##### ES\_ES

> **ES\_ES**: `"es-es"`

Spanish (Spain) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L18)

##### ES\_MX

> **ES\_MX**: `"es-mx"`

Spanish (Mexico) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L23)

##### ES\_US

> **ES\_US**: `"es-us"`

Spanish (United States) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L28)

##### FR\_FR

> **FR\_FR**: `"fr-fr"`

French (France) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L38)

##### HI\_IN

> **HI\_IN**: `"hi-in"`

Hindi (India) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L53)

##### ID\_ID

> **ID\_ID**: `"id-id"`

Indonesian (Indonesia) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L68)

##### IT\_IT

> **IT\_IT**: `"it-it"`

Italian (Italy) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L33)

##### PT\_BR

> **PT\_BR**: `"pt-br"`

Portuguese (Brazil) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L58)

##### PT\_PT

> **PT\_PT**: `"pt-pt"`

Portuguese (Portugal) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L63)

##### RU\_RU

> **RU\_RU**: `"ru-ru"`

Russian (Russia) locale.

###### Source

[verify2/lib/enums/verifyLocale.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyLocale.ts#L48)

## Classes

### Verify2

A class for interacting with the Vonage Verify API (Version 2).

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Verify2()

> **new Verify2**(`credentials`, `options`?): [`Verify2`](README.md#verify2)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Verify2`](README.md#verify2)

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

The authentication type used for this client (JWT).

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[verify2/lib/verify2.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/verify2.ts#L16)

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

> **cancel**(`requestId`): `Promise`\<`boolean`\>

Cancels a verification request.

###### Parameters

• **requestId**: `string`

The ID of the verification request to cancel.

###### Returns

`Promise`\<`boolean`\>

`true` if the cancellation was successful.

###### Source

[verify2/lib/verify2.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/verify2.ts#L59)

##### checkCode()

> **checkCode**(`requestId`, `code`): `Promise`\<`string`\>

Checks a verification code against a verification request.

###### Parameters

• **requestId**: `string`

The ID of the verification request.

• **code**: `string`

The verification code to check.

###### Returns

`Promise`\<`string`\>

The status of the verification code check.

###### Source

[verify2/lib/verify2.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/verify2.ts#L43)

##### newRequest()

> **newRequest**(`params`): `Promise`\<[`Request`](README.md#request)\>

Creates a new verification request.

###### Parameters

• **params**: [`VerificationRequestParams`](README.md#verificationrequestparams)

The parameters for the
 verification request.

###### Returns

`Promise`\<[`Request`](README.md#request)\>

A `Request` object containing the request ID.

###### Source

[verify2/lib/verify2.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/verify2.ts#L25)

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

## Type Aliases

### CheckCodeRequest

> **CheckCodeRequest**: `object`

Represents a request to check a code against a verification request.

#### Type declaration

##### code

> **code**: `string`

The code to be checked against the verification request.

#### Source

[verify2/lib/types/checkCodeRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/checkCodeRequest.ts#L4)

***

### CheckRequestResponse

> **CheckRequestResponse**: `object`

Represents the response for checking a code against a verification request.

#### Type declaration

##### request\_id

> **request\_id**: `string`

The ID of the verification request.

##### status

> **status**: `string`

The status of the verification request.

#### Source

[verify2/lib/types/checkRequestResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/checkRequestResponse.ts#L4)

***

### EmailWorkflow

> **EmailWorkflow**: `object`

Represents a workflow for sending a verification code via email.

#### Type declaration

##### channel

> **channel**: [`EMAIL`](README.md#email)

The communication channel for sending the verification code.

##### from?

> `optional` **from**: `string`

(Optional) The sender's email address for the verification email.

##### to

> **to**: `string`

The recipient's email address where the verification code will be sent.

#### Source

[verify2/lib/types/emailWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/emailWorkflow.ts#L6)

***

### EventCallback

> **EventCallback**: `object`

Represents an event callback received for a verification request.

#### Type declaration

##### channel

> **channel**: [`Channels`](README.md#channels)

The communication channel for the verification request.

##### client\_ref?

> `optional` **client\_ref**: `string`

(Optional) The client reference given in the original Verify request.

##### finalized\_at

> **finalized\_at**: `string`

The date and time when the verification request was completed
in ISO 8601 format.

##### request\_id

> **request\_id**: `string`

The ID of the verification request associated with the event.

##### status

> **status**: [`EventStatus`](README.md#eventstatus)

The status of the event.

##### triggerd\_at

> **triggerd\_at**: `string`

The date and time when the event was triggered in ISO 8601 format.

##### type

> **type**: `string`

The type of response for the event.

#### Source

[verify2/lib/types/eventCallback.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/eventCallback.ts#L6)

***

### Request

> **Request**: `object`

Represents a request object with a unique request ID.

#### Type declaration

##### checkUrl?

> `optional` **checkUrl**: `string`

The URL to check the status of the request.

##### requestId

> **requestId**: `string`

The unique identifier for the request.

#### Source

[verify2/lib/types/request.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/request.ts#L4)

***

### RequestStatusCallback

> **RequestStatusCallback**: `object`

Represents a callback received for the status update of a
verification request.

#### Type declaration

##### channel\_timeout

> **channel\_timeout**: `number`

The number of seconds before the current step in the verification
request times out.

##### request\_id

> **request\_id**: `string`

The ID of the verification request associated with the callback.

##### status

> **status**: [`RequestStatus`](README.md#requeststatus)

The status of the verification request.

##### submitted\_at

> **submitted\_at**: `string`

The date and time when the verification request was submitted
in ISO 8601 format.

##### type

> **type**: `string`

The type of response for the callback.

##### workflow

> **workflow**: [`RequestStatusCallbackWorkflow`](README.md#requeststatuscallbackworkflow)[]

An array of workflow details for the verification request.

#### Source

[verify2/lib/types/requestStatusCallback.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/requestStatusCallback.ts#L8)

***

### RequestStatusCallbackWorkflow

> **RequestStatusCallbackWorkflow**: `object`

Represents a workflow step within a verification request's status callback.

#### Type declaration

##### channel

> **channel**: [`Channels`](README.md#channels)

The communication channel associated with this workflow step.

##### initiated\_at

> **initiated\_at**: `string`

The date and time when this workflow step was initiated in ISO 8601 format.

##### status

> **status**: [`RequestWorkflowStatus`](README.md#requestworkflowstatus)

The status of this workflow step within the verification request.

#### Source

[verify2/lib/types/requestStatusCallbackWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/requestStatusCallbackWorkflow.ts#L6)

***

### SMSWorkflow

> **SMSWorkflow**: `object`

Represents a workflow for sending a verification code via SMS.

#### Type declaration

##### appHash?

> `optional` **appHash**: `string`

(Optional) An application-specific hash value for the SMS workflow.

##### channel

> **channel**: [`SMS`](README.md#sms)

The communication channel for sending the verification code.

##### contentId?

> `optional` **contentId**: `string`

Optional value corresponding to a TemplateID for SMS delivery using Indian Carriers

##### entityId?

> `optional` **entityId**: `string`

Optional PEID required for SMS delivery using Indian Carriers

##### from?

> `optional` **from**: `string`

An optional sender number, in the E.164 format.
Don't use a leading + or 00 when entering a phone number, start with the
country code, for example, 447700900000.

###### Remarks

If no from number is given, the request will default to the brand.

##### to

> **to**: `string`

The recipient's phone number where the verification code will be sent,
in the E.164 format.

#### Source

[verify2/lib/types/smsWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/smsWorkflow.ts#L6)

***

### SMSWorkflowRequest

> **SMSWorkflowRequest**: `object` & `Omit`\<[`SMSWorkflow`](README.md#smsworkflow), `"appHash"`\>

#### Type declaration

##### app\_hash?

> `optional` **app\_hash**: `string`

##### content\_id?

> `optional` **content\_id**: `string`

##### entity\_id?

> `optional` **entity\_id**: `string`

#### Source

[verify2/lib/types/verifcationRequest.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/verifcationRequest.ts#L9)

***

### SilenAuthChannel

> **SilenAuthChannel**: [`SilentAuthChannel`](README.md#silentauthchannel)

Type alias for the Silent Authentication channel.

#### Source

[verify2/lib/enums/channels.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/channels.ts#L44)

***

### SilentAuthCallback

> **SilentAuthCallback**: `object`

Represents a callback received for Silent Authentication.

#### Type declaration

##### action

> **action**: `object`

Information about the action in the Silent Authentication event.

##### action.check\_url

> **check\_url**: `string`

The URL for Silent Authentication Verify workflow completion.

##### action.type

> **type**: `"check"`

The type of action, which is 'check' for Silent Authentication.

##### channel

> **channel**: [`SILENT_AUTH`](README.md#silent_auth)

The communication channel for Silent Authentication (always 'silent_auth').

##### request\_id

> **request\_id**: `string`

The ID of the Silent Authentication request associated with the callback.

##### status

> **status**: [`SilenAuthStatus`](README.md#silenauthstatus)

The status of the Silent Authentication event.

##### triggerd\_at

> **triggerd\_at**: `string`

The date and time when the Silent Authentication event was triggered
in ISO 8601 format.

##### type

> **type**: `string`

The type of response for the Silent Authentication event.

#### Source

[verify2/lib/types/silentAuthCallback.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/silentAuthCallback.ts#L6)

***

### SilentAuthWorkflow

> **SilentAuthWorkflow**: `object`

Represents a workflow for Silent Authentication.

#### Type declaration

##### channel

> **channel**: [`SilentAuthChannel`](README.md#silentauthchannel)

The communication channel for Silent Authentication.

##### redirectUrl

> **redirectUrl**: `string`

The redirect URL for Silent Authentication.

##### to

> **to**: `string`

The target identifier for Silent Authentication.

#### Source

[verify2/lib/types/silentAuthWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/silentAuthWorkflow.ts#L6)

***

### SilentAuthWorkflowRequest

> **SilentAuthWorkflowRequest**: `object` & `Omit`\<[`SilentAuthWorkflow`](README.md#silentauthworkflow), `"redirectUrl"`\>

#### Type declaration

##### redirect\_url

> **redirect\_url**: `string`

#### Source

[verify2/lib/types/verifcationRequest.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/verifcationRequest.ts#L17)

***

### VerificationRequest

> **VerificationRequest**: `object`

Represents a verification request for sending verification codes via
different communication channels.

#### Type declaration

##### brand

> **brand**: `string`

The brand associated with the verification request.

##### channel\_timeout?

> `optional` **channel\_timeout**: `number`

(Optional) The timeout duration for the verification channel in seconds.

##### client\_ref?

> `optional` **client\_ref**: `string`

(Optional) The client reference associated with the verification request.

##### code?

> `optional` **code**: `string`

(Optional) The verification code to be sent.

##### code\_length?

> `optional` **code\_length**: `4` \| `5` \| `6` \| `7` \| `8` \| `9` \| `10`

(Optional) The length of the verification code, if not provided,
defaults to 4 digits.

##### fraud\_check?

> `optional` **fraud\_check**: `boolean`

(Optional) Indicates whether fraud checking is enabled for the
verification request.

##### locale?

> `optional` **locale**: [`VerifyLocale`](README.md#verifylocale) \| `string`

(Optional) The locale for the verification request.

##### workflow

> **workflow**: ([`EmailWorkflow`](README.md#emailworkflow) \| [`SMSWorkflowRequest`](README.md#smsworkflowrequest) \| [`SilentAuthWorkflowRequest`](README.md#silentauthworkflowrequest) \| [`VoiceWorkflow`](README.md#voiceworkflow) \| [`WhatsAppInteractiveWorkflow`](README.md#whatsappinteractiveworkflow) \| [`WhatsAppWorkflow`](README.md#whatsappworkflow))[]

An array of workflow configurations for sending verification codes via
different channels. Each element in the array corresponds to a specific
channel workflow.

#### Source

[verify2/lib/types/verifcationRequest.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/verifcationRequest.ts#L24)

***

### VerificationRequestParams

> **VerificationRequestParams**: `object`

Represents parameters for creating a verification request for sending
verification codes via different communication channels.

#### Type declaration

##### brand

> **brand**: `string`

The brand associated with the verification request.

##### channelTimeout?

> `optional` **channelTimeout**: `number`

(Optional) The timeout duration for the verification channel in seconds.

##### clientRef?

> `optional` **clientRef**: `string`

(Optional) The client reference associated with the verification request.

##### code?

> `optional` **code**: `string`

(Optional) The verification code to be sent.

##### codeLength?

> `optional` **codeLength**: `4` \| `5` \| `6` \| `7` \| `8` \| `9` \| `10`

(Optional) The length of the verification code, if not provided,
defaults to 4 digits.

##### fraudCheck?

> `optional` **fraudCheck**: `boolean`

(Optional) Indicates whether fraud checking is enabled for the
verification request.

##### locale?

> `optional` **locale**: [`VerifyLocale`](README.md#verifylocale) \| `string`

(Optional) The locale for the verification request.

##### workflow

> **workflow**: ([`EmailWorkflow`](README.md#emailworkflow) \| [`SMSWorkflow`](README.md#smsworkflow) \| [`SilentAuthWorkflow`](README.md#silentauthworkflow) \| [`VoiceWorkflow`](README.md#voiceworkflow) \| [`WhatsAppInteractiveWorkflow`](README.md#whatsappinteractiveworkflow) \| [`WhatsAppWorkflow`](README.md#whatsappworkflow))[]

An array of workflow configurations for sending verification codes via
different channels. Each element in the array corresponds to a specific
channel workflow.

#### Source

[verify2/lib/types/verifcationRequestParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/verifcationRequestParams.ts#L13)

***

### VerificationResponse

> **VerificationResponse**: `object`

Represents a response for a verification request.

#### Type declaration

##### check\_url?

> `optional` **check\_url**: `string`

The URL for checking the status of the verification request.

##### request\_id

> **request\_id**: `string`

The unique identifier for the verification request.

#### Source

[verify2/lib/types/verificationResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/verificationResponse.ts#L4)

***

### VerifyErrors

> **VerifyErrors**: `object` & [`GenericErrors`](../Vonage%20Server%20Client/README.md#genericerrors)

Type representing possible errors related to verification requests.

#### Type declaration

##### CONFLICT

> **CONFLICT**: `"conflict"`

Indicates a conflict error in the verification request.

##### EXPIRED

> **EXPIRED**: `"expired"`

Indicates that the verification request has expired.

#### Source

[verify2/lib/enums/verifyErrors.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/enums/verifyErrors.ts#L6)

***

### VoiceWorkflow

> **VoiceWorkflow**: `object`

Represents a workflow for sending a verification code via voice call.

#### Type declaration

##### channel

> **channel**: [`VOICE`](README.md#voice)

The communication channel for sending the verification code.

##### to

> **to**: `string`

The recipient's phone number where the verification code will be sent,
in the E.164 format.

#### Source

[verify2/lib/types/voiceWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/voiceWorkflow.ts#L6)

***

### WhatsAppInteractiveWorkflow

> **WhatsAppInteractiveWorkflow**: `object`

Represents a workflow for sending a verification code via interactive
WhatsApp.

#### Type declaration

##### channel

> **channel**: [`WHATSAPP_INTERACTIVE`](README.md#whatsapp_interactive)

The communication channel for sending the verification code.

##### to

> **to**: `string`

The recipient's phone number where the verification code will be sent,
typically in the E.164 format.

#### Source

[verify2/lib/types/whatsAppInteractiveWorkflow.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/whatsAppInteractiveWorkflow.ts#L7)

***

### WhatsAppWorkflow

> **WhatsAppWorkflow**: `object`

Represents a workflow for sending a verification code via WhatsApp.

#### Type declaration

##### channel

> **channel**: [`WHATSAPP`](README.md#whatsapp)

The communication channel for sending the verification code.

##### from?

> `optional` **from**: `string`

(Optional) The sender's phone number or identifier for the WhatsApp
message.

##### to

> **to**: `string`

The recipient's phone number where the verification code will be sent,
typically in the E.164 format.

#### Source

[verify2/lib/types/whatsAppWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/verify2/lib/types/whatsAppWorkflow.ts#L6)
