**Vonage Numbers** • **Docs**

***

[Documentation](../README.md) / Vonage Numbers

# Vonage Number SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/numbers?label=%40vonage%2Fnumbers&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Number SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.nexmo.com](https://developer.nexmo.com/).

If you are updating from V2 to V3, please check the migration guide found [here](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/numbers/v2_TO_v3_MIGRATION_GUIDE.md)

* [Installation](#installation)
* [Usage](#usage)
* [Promises](#promises)
* [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Numbers API.

### With NPM

```bash
npm install @vonage/numbers
```

### With Yarn

```bash
yarn add @vonage/numbers
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `numbers` property off of the client that you instantiate.

```js
const { Vonage, Auth } = require('@vonage/server-sdk');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};
const vonage = new Vonage(credentials, options);

vonage.numbers.getAvailableNumbers()
  .then(resp => console.log(resp))
  .catch(err => console.error(err));
```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if you only need to use the Numbers API. All you need to do is `require('@vonage/numbers')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/auth');
const { Numbers } = require('@vonage/numbers');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};

const numbersClient = new Numbers(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.numbers.basicLookup(PHONE_NUMBER)

vonage.numbers.getAvailableNumbers()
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

### Feature

Enumeration of features for a virtual number.

#### Enumeration Members

##### MMS

> **MMS**: `"MMS"`

Supports Multimedia Messaging Service (MMS).

###### Source

[numbers/lib/enums/Feature.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/Feature.ts#L8)

##### SMS

> **SMS**: `"SMS"`

Supports Short Message Service (SMS).

###### Source

[numbers/lib/enums/Feature.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/Feature.ts#L13)

##### VOICE

> **VOICE**: `"VOICE"`

Supports Voice calling.

###### Source

[numbers/lib/enums/Feature.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/Feature.ts#L18)

***

### LineType

Enumeration of line types for virtual numbers.

#### Enumeration Members

##### LANDLINE

> **LANDLINE**: `"landline"`

Landline type.

###### Source

[numbers/lib/enums/LineType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/LineType.ts#L8)

##### LANDLINE\_TOLL\_FREE

> **LANDLINE\_TOLL\_FREE**: `"landline-toll-free"`

Landline toll-free type.

###### Source

[numbers/lib/enums/LineType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/LineType.ts#L18)

##### MOBILE\_LVN

> **MOBILE\_LVN**: `"mobile-lvn"`

Mobile LVN (Local Virtual Number) type.

###### Source

[numbers/lib/enums/LineType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/LineType.ts#L13)

***

### MessagesCallbackTypeEnum

Enumeration of messages callback types.

#### Enumeration Members

##### App

> **App**: `"app"`

Callback type for an application.

###### Source

[numbers/lib/enums/MessagesCallbackTypeEnum.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/MessagesCallbackTypeEnum.ts#L8)

***

### SearchPattern

Enumeration of search patterns.

#### Enumeration Members

##### CONTAINS

> **CONTAINS**: `1`

Indicates a search for values that contain the given pattern.

###### Source

[numbers/lib/enums/SearchPattern.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/SearchPattern.ts#L13)

##### ENDS\_WITH

> **ENDS\_WITH**: `2`

Indicates a search for values that end with the given pattern.

###### Source

[numbers/lib/enums/SearchPattern.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/SearchPattern.ts#L18)

##### START\_WITH

> **START\_WITH**: `0`

Indicates a search for values that start with the given pattern.

###### Source

[numbers/lib/enums/SearchPattern.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/SearchPattern.ts#L8)

***

### VoiceCallbackTypeEnum

Enumeration of voice callback types.

#### Enumeration Members

##### App

> **App**: `"app"`

Callback type for an application.

###### Source

[numbers/lib/enums/VoiceCallbackTypeEnum.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/VoiceCallbackTypeEnum.ts#L18)

##### Sip

> **Sip**: `"sip"`

Callback type for SIP.

###### Source

[numbers/lib/enums/VoiceCallbackTypeEnum.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/VoiceCallbackTypeEnum.ts#L8)

##### Tel

> **Tel**: `"tel"`

Callback type for telephone (tel).

###### Source

[numbers/lib/enums/VoiceCallbackTypeEnum.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/enums/VoiceCallbackTypeEnum.ts#L13)

## Classes

### Numbers

Client for buying, canceling, and searching for phone numbers.

#### Examples

Create a standalone Numbers client

```ts
import { Numbers } from '@vonage/numbers';

const numbersClient = new Numbers({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Numbers client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const numbersClient = vonage.numbers;
```

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Numbers()

> **new Numbers**(`credentials`, `options`?): [`Numbers`](README.md#numbers)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthParams`](../Vonage%20Auth/README.md#authparams) \| [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Numbers`](README.md#numbers)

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

> `protected` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.QUERY_KEY_SECRET`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[numbers/lib/numbers.ts:124](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/numbers.ts#L124)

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

##### buyNumber()

> **buyNumber**(`params`): `Promise`\<[`NumbersEmptyResponse`](README.md#numbersemptyresponse)\>

Buy a phone number.

###### Parameters

• **params**: [`NumbersParams`](README.md#numbersparams)

The parameters for buying a number.

###### Returns

`Promise`\<[`NumbersEmptyResponse`](README.md#numbersemptyresponse)\>

A promise that resolves to an empty response or an error response.

###### Example

Buy a phone number
```ts
import { Country } from '@vonage/numbers';
const resp = await numbersClient.buyNumber({
  country: Country.US,
  msisdn: '15555555555'
});

if (resp.errorCode) {
  console.log(`Error: ${resp.errorCodeLabel}`);
} else {
  console.log('Number bought successfully');
}
```

###### Source

[numbers/lib/numbers.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/numbers.ts#L148)

##### cancelNumber()

> **cancelNumber**(`params`): `Promise`\<[`NumbersEmptyResponse`](README.md#numbersemptyresponse)\>

Cancel a phone number.

###### Parameters

• **params**: [`NumbersParams`](README.md#numbersparams)

The parameters for canceling a number.

###### Returns

`Promise`\<[`NumbersEmptyResponse`](README.md#numbersemptyresponse)\>

A promise that resolves to an empty response or an error response.

###### Example

Cancel a phone number

```ts

const resp = await numbersClient.cancelNumber({
 msisdn: '15555555555'
});

if (resp.errorCode) {
  console.log(`Error: ${resp.errorCodeLabel}`);
} else {
  console.log('Number cancled successfully');
}
```

###### Source

[numbers/lib/numbers.ts:184](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/numbers.ts#L184)

##### getAvailableNumbers()

> **getAvailableNumbers**(`filter`): `Promise`\<[`NumbersAvailableList`](README.md#numbersavailablelist)\>

Retrieves a list of available phone numbers based on the provided filter criteria.

###### Parameters

• **filter**: [`NumbersSearchFilter`](README.md#numberssearchfilter)

The filter criteria for searching available numbers.

###### Returns

`Promise`\<[`NumbersAvailableList`](README.md#numbersavailablelist)\>

A promise that resolves to a list of available phone numbers or an error response.

###### Example

Search for available numbers that can send SMS and make voice calls
```ts
import { Country, Feature } from '@vonage/numbers';

const resp = await numbersClient.getAvailableNumbers({
  country: Country.US,
  features: [Feature.SMS, Feature.VOICE],
});

console.log(`There are ${resp.count} numbers available`);

for (const number of resp.numbers) {
  console.log(number.msisdn);
  console.log(number.cost);
  console.log(number.type);
}
```

###### Source

[numbers/lib/numbers.ts:222](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/numbers.ts#L222)

##### getOwnedNumbers()

> **getOwnedNumbers**(`filter`?): `Promise`\<[`NumbersOwnedList`](README.md#numbersownedlist)\>

Retrieves a list of owned phone numbers based on the provided filter criteria.

###### Parameters

• **filter?**: [`NumbersOwnedFilter`](README.md#numbersownedfilter)

The filter criteria for searching owned numbers.

###### Returns

`Promise`\<[`NumbersOwnedList`](README.md#numbersownedlist)\>

A promise that resolves to a list of owned phone numbers or an error response.

###### Example

Search for owned numbers
```ts
const resp = await numbersClient.getOwnedNumbers();
console.log(`There are ${resp.count} numbers owned`);
for (const number of resp.numbers) {
  console.log(number.msisdn);
  console.log(number.type);
}
```

###### Source

[numbers/lib/numbers.ts:264](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/numbers.ts#L264)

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

##### updateNumber()

> **updateNumber**(`params`?): `Promise`\<[`NumbersEmptyResponse`](README.md#numbersemptyresponse)\>

Updates the settings of a phone number.

###### Parameters

• **params?**: [`NumbersUpdateParams`](README.md#numbersupdateparams)

The parameters for updating a phone number.

###### Returns

`Promise`\<[`NumbersEmptyResponse`](README.md#numbersemptyresponse)\>

A promise that resolves to an empty response or an error response.

###### Example

```ts
const resp = await numbersClient.updateNumber({
  msisdn: '15555555555',
  voiceCallbackType: 'app',
  voiceCallbackValue: 'APPLICATION_ID',
  voiceStatusCallback: 'https://example.com/webhooks/voice',
});

if (resp.errorCode) {
  console.log(`Error: ${resp.errorCodeLabel}`);
} else {
  console.log('Number bought successfully');
}
```

###### Source

[numbers/lib/numbers.ts:300](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/numbers.ts#L300)

## Type Aliases

### Country

> **Country**: `"AD"` \| `"AE"` \| `"AF"` \| `"AG"` \| `"AI"` \| `"AL"` \| `"AM"` \| `"AO"` \| `"AQ"` \| `"AR"` \| `"AS"` \| `"AT"` \| `"AU"` \| `"AW"` \| `"AX"` \| `"AZ"` \| `"BA"` \| `"BB"` \| `"BD"` \| `"BE"` \| `"BF"` \| `"BG"` \| `"BH"` \| `"BI"` \| `"BJ"` \| `"BL"` \| `"BM"` \| `"BN"` \| `"BO"` \| `"BQ"` \| `"BR"` \| `"BS"` \| `"BT"` \| `"BV"` \| `"BW"` \| `"BY"` \| `"BZ"` \| `"CA"` \| `"CC"` \| `"CD"` \| `"CF"` \| `"CG"` \| `"CH"` \| `"CI"` \| `"CK"` \| `"CL"` \| `"CM"` \| `"CN"` \| `"CO"` \| `"CR"` \| `"CU"` \| `"CV"` \| `"CW"` \| `"CX"` \| `"CY"` \| `"CZ"` \| `"DE"` \| `"DJ"` \| `"DK"` \| `"DM"` \| `"DO"` \| `"DZ"` \| `"EC"` \| `"EE"` \| `"EG"` \| `"EH"` \| `"ER"` \| `"ES"` \| `"ET"` \| `"FI"` \| `"FJ"` \| `"FK"` \| `"FM"` \| `"FO"` \| `"FR"` \| `"GA"` \| `"GB"` \| `"GD"` \| `"GE"` \| `"GF"` \| `"GG"` \| `"GH"` \| `"GI"` \| `"GL"` \| `"GM"` \| `"GN"` \| `"GP"` \| `"GQ"` \| `"GR"` \| `"GS"` \| `"GT"` \| `"GU"` \| `"GW"` \| `"GY"` \| `"HK"` \| `"HM"` \| `"HN"` \| `"HR"` \| `"HT"` \| `"HU"` \| `"ID"` \| `"IE"` \| `"IL"` \| `"IM"` \| `"IN"` \| `"IO"` \| `"IQ"` \| `"IR"` \| `"IS"` \| `"IT"` \| `"JE"` \| `"JM"` \| `"JO"` \| `"JP"` \| `"KE"` \| `"KG"` \| `"KH"` \| `"KI"` \| `"KM"` \| `"KN"` \| `"KP"` \| `"KR"` \| `"KW"` \| `"KY"` \| `"KZ"` \| `"LA"` \| `"LB"` \| `"LC"` \| `"LI"` \| `"LK"` \| `"LR"` \| `"LS"` \| `"LT"` \| `"LU"` \| `"LV"` \| `"LY"` \| `"MA"` \| `"MC"` \| `"MD"` \| `"ME"` \| `"MF"` \| `"MG"` \| `"MH"` \| `"MK"` \| `"ML"` \| `"MM"` \| `"MN"` \| `"MO"` \| `"MP"` \| `"MQ"` \| `"MR"` \| `"MS"` \| `"MT"` \| `"MU"` \| `"MV"` \| `"MW"` \| `"MX"` \| `"MY"` \| `"MZ"` \| `"NA"` \| `"NC"` \| `"NE"` \| `"NF"` \| `"NG"` \| `"NI"` \| `"NL"` \| `"NO"` \| `"NP"` \| `"NR"` \| `"NU"` \| `"NZ"` \| `"OM"` \| `"PA"` \| `"PE"` \| `"PF"` \| `"PG"` \| `"PH"` \| `"PK"` \| `"PL"` \| `"PM"` \| `"PN"` \| `"PR"` \| `"PS"` \| `"PT"` \| `"PW"` \| `"PY"` \| `"QA"` \| `"RE"` \| `"RO"` \| `"RS"` \| `"RU"` \| `"RW"` \| `"SA"` \| `"SB"` \| `"SC"` \| `"SD"` \| `"SE"` \| `"SG"` \| `"SH"` \| `"SI"` \| `"SJ"` \| `"SK"` \| `"SL"` \| `"SM"` \| `"SN"` \| `"SO"` \| `"SR"` \| `"SS"` \| `"ST"` \| `"SV"` \| `"SX"` \| `"SY"` \| `"SZ"` \| `"TC"` \| `"TD"` \| `"TF"` \| `"TG"` \| `"TH"` \| `"TJ"` \| `"TK"` \| `"TL"` \| `"TM"` \| `"TN"` \| `"TO"` \| `"TR"` \| `"TT"` \| `"TV"` \| `"TW"` \| `"TZ"` \| `"UA"` \| `"UG"` \| `"US"` \| `"UY"` \| `"UZ"` \| `"VA"` \| `"VC"` \| `"VE"` \| `"VG"` \| `"VI"` \| `"VN"` \| `"VU"` \| `"WF"` \| `"WS"` \| `"YE"` \| `"YT"` \| `"ZA"` \| `"ZM"` \| `"ZW"` \| `string`

ISO 3166-1 alpha-2 country codes.

#### Source

[numbers/lib/types/Country.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/Country.ts#L4)

***

### NumbersAvailableList

> **NumbersAvailableList**: `object`

Represents a list of available numbers.

#### Type declaration

##### count?

> `optional` **count**: `number`

The total count of available numbers.

##### numbers?

> `optional` **numbers**: [`NumbersAvailableNumber`](README.md#numbersavailablenumber)[]

An array of available numbers and their details.

#### Source

[numbers/lib/types/NumbersAvailableList.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersAvailableList.ts#L6)

***

### NumbersAvailableNumber

> **NumbersAvailableNumber**: `object`

Represents an available phone number with its details.

#### Type declaration

##### cost?

> `optional` **cost**: `string`

The cost associated with the phone number.
Example: "$10.00".

##### country?

> `optional` **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### features?

> `optional` **features**: [`Feature`](README.md#feature)[]

The capabilities/features of the phone number, such as SMS, VOICE, or MMS.
Example: ["SMS", "VOICE"].

##### msisdn?

> `optional` **msisdn**: `string`

An available inbound virtual phone number.
Example: "447700900000".

##### type?

> `optional` **type**: [`LineType`](README.md#linetype)

The type of phone number.
Example: "mobile-lvn" or "landline".

#### Source

[numbers/lib/types/NumbersAvailableNumber.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersAvailableNumber.ts#L7)

***

### ~~NumbersClassParameters~~

> **NumbersClassParameters**: [`AuthParams`](../Vonage%20Auth/README.md#authparams) & [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions) & `object`

Represents the parameters for configuring the NumbersClass.

#### Deprecated

This is no longer in use

#### Type declaration

##### ~~auth?~~

> `optional` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication configuration.

#### Source

[numbers/lib/types/NumbersClassParameters.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersClassParameters.ts#L9)

***

### NumbersEmptyResponse

> **NumbersEmptyResponse**: `object`

Represents a response with optional error code and label for empty number-related operations.

#### Type declaration

##### error-code?

> `optional` **error-code**: `200` \| `401` \| `number`

The error code, if an error occurred during the operation.
Example: "E001".

##### error-code-label?

> `optional` **error-code-label**: `string`

A human-readable label or description of the error code.
Example: "Invalid request."

##### errorCode?

> `optional` **errorCode**: `string`

The error code, if an error occurred during the operation.
Example: "E001".

##### errorCodeLabel?

> `optional` **errorCodeLabel**: `string`

A human-readable label or description of the error code.
Example: "Invalid request."

#### Source

[numbers/lib/types/NumbersEmptyResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersEmptyResponse.ts#L4)

***

### NumbersOwnedFilter

> **NumbersOwnedFilter**: `object`

Represents filters for searching owned numbers.

#### Type declaration

##### applicationId?

> `optional` **applicationId**: `string`

An Application ID.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

##### country?

> `optional` **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### hasApplication?

> `optional` **hasApplication**: `boolean`

Indicates whether numbers have an associated application.

##### index?

> `optional` **index**: `number`

The starting index for paginated results.

##### pattern?

> `optional` **pattern**: `string`

A pattern to filter numbers.

##### searchPattern?

> `optional` **searchPattern**: [`SearchPattern`](README.md#searchpattern)

The search pattern type.
Example: SearchPattern.START_WITH.

##### size?

> `optional` **size**: `number`

The maximum number of results to return.

#### Source

[numbers/lib/types/NumbersOwnedFilter.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersOwnedFilter.ts#L7)

***

### NumbersOwnedList

> **NumbersOwnedList**: `object`

Represents a list of owned numbers.

#### Type declaration

##### count?

> `optional` **count**: `number`

The total count of owned numbers.

##### numbers?

> `optional` **numbers**: [`NumbersOwnedNumber`](README.md#numbersownednumber)[]

An array of owned numbers and their details.

#### Source

[numbers/lib/types/NumbersOwnedList.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersOwnedList.ts#L6)

***

### NumbersOwnedNumber

> **NumbersOwnedNumber**: `object`

Represents an owned phone number with its details.

#### Type declaration

##### country?

> `optional` **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### features?

> `optional` **features**: [`Feature`](README.md#feature)[]

The capabilities/features of the phone number, such as SMS, VOICE, or MMS.
Example: ["SMS", "VOICE"].

##### messagesCallbackType?

> `optional` **messagesCallbackType**: `string`

The type of messages callback for the number.
Example: "app".

##### messagesCallbackValue?

> `optional` **messagesCallbackValue**: `string`

The value associated with the messages callback.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

##### moHttpUrl?

> `optional` **moHttpUrl**: `string`

The URL of the webhook endpoint that handles inbound messages for the number.
Example: "https://example.com/webhooks/inbound-sms".

##### msisdn?

> `optional` **msisdn**: `string`

The owned phone number.
Example: "447700900000".

##### type?

> `optional` **type**: [`LineType`](README.md#linetype)

The type of phone number.
Example: "mobile-lvn" or "landline".

##### voiceCallbackType?

> `optional` **voiceCallbackType**: `string`

The type of voice callback for the number.
Example: "app" or "sip".

##### voiceCallbackValue?

> `optional` **voiceCallbackValue**: `string`

The value associated with the voice callback.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

#### Source

[numbers/lib/types/NumbersOwnedNumber.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersOwnedNumber.ts#L7)

***

### NumbersParams

> **NumbersParams**: `object`

Represents parameters for configuring a phone number.

#### Type declaration

##### country

> **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### msisdn

> **msisdn**: `string`

The phone number.
Example: "447700900000".

##### targetApiKey?

> `optional` **targetApiKey**: `string`

An optional target API key.

#### Source

[numbers/lib/types/NumbersParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersParams.ts#L6)

***

### NumbersQueryOwnedFilter

> **NumbersQueryOwnedFilter**: `object`

Represents filters for querying owned numbers.

#### Type declaration

##### application\_id?

> `optional` **application\_id**: `string`

An Application ID.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

##### country?

> `optional` **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### has\_application?

> `optional` **has\_application**: `boolean`

Indicates whether numbers have an associated application.

##### index?

> `optional` **index**: `number`

The starting index for paginated results.

##### pattern?

> `optional` **pattern**: `string`

A pattern to filter numbers.

##### search\_pattern?

> `optional` **search\_pattern**: `number`

The search pattern type.
Example: 0 for "START_WITH".

##### size?

> `optional` **size**: `number`

The maximum number of results to return.

#### Source

[numbers/lib/types/NumbersQueryOwnedFilter.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersQueryOwnedFilter.ts#L6)

***

### NumbersQueryParams

> **NumbersQueryParams**: `object`

Represents parameters for querying phone numbers.

#### Type declaration

##### country

> **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### msisdn

> **msisdn**: `string`

The phone number.
Example: "447700900000".

##### target\_api\_key?

> `optional` **target\_api\_key**: `string`

An optional target API key.

#### Source

[numbers/lib/types/NumbersQueryParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersQueryParams.ts#L6)

***

### NumbersQuerySearchFilter

> **NumbersQuerySearchFilter**: `object`

Represents filters for searching phone numbers.

#### Type declaration

##### country?

> `optional` **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### index?

> `optional` **index**: `number`

The starting index for paginated results.

##### pattern?

> `optional` **pattern**: `string`

A pattern to filter numbers.

##### search\_pattern?

> `optional` **search\_pattern**: `number`

The search pattern type.
Example: 0 for "START_WITH".

##### size?

> `optional` **size**: `number`

The maximum number of results to return.

#### Source

[numbers/lib/types/NumbersQuerySearchFilter.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersQuerySearchFilter.ts#L6)

***

### NumbersQueryUpdateParams

> **NumbersQueryUpdateParams**: `object`

Represents parameters for updating phone number settings.

#### Type declaration

##### app\_id?

> `optional` **app\_id**: `string`

An Application ID.
Example: "aaaaaaaa-bbbb-cccc-dddd-0123456789ab".

##### country

> **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### ~~messagesCallbackType?~~

> `optional` **messagesCallbackType**: [`MessagesCallbackTypeEnum`](README.md#messagescallbacktypeenum)

The messages callback type.

###### Deprecated

##### ~~messagesCallbackValue?~~

> `optional` **messagesCallbackValue**: `string`

The messages callback value.

###### Deprecated

##### moHttpUrl?

> `optional` **moHttpUrl**: `string`

The HTTP URL for handling MO (Mobile Originated) messages.

##### moSmppSysType?

> `optional` **moSmppSysType**: `string`

The SMPP system type for MO (Mobile Originated) messages.

##### msisdn

> **msisdn**: `string`

The phone number.
Example: "447700900000".

##### voiceCallbackType?

> `optional` **voiceCallbackType**: [`VoiceCallbackTypeEnum`](README.md#voicecallbacktypeenum)

The voice callback type.

##### voiceCallbackValue?

> `optional` **voiceCallbackValue**: `string`

The voice callback value.

##### voiceStatusCallback?

> `optional` **voiceStatusCallback**: `string`

The voice status callback URL.

#### Source

[numbers/lib/types/NumbersQueryUpdateParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersQueryUpdateParams.ts#L7)

***

### NumbersResponse\<T\>

> **NumbersResponse**\<`T`\>: [`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>

Represents a response for phone numbers.

#### Type parameters

• **T**

The type of the response data.

#### Source

[numbers/lib/types/NumbersResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersResponse.ts#L7)

***

### NumbersSearchFilter

> **NumbersSearchFilter**: `object`

Represents filters for searching phone numbers.

#### Type declaration

##### country

> **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### features?

> `optional` **features**: [`Feature`](README.md#feature)[]

The capabilities or features of the number.

##### index?

> `optional` **index**: `number`

The starting index for paginated results.

##### pattern?

> `optional` **pattern**: `string`

A pattern to filter numbers.

##### searchPattern?

> `optional` **searchPattern**: [`SearchPattern`](README.md#searchpattern)

The search pattern type.
Example: 0 for "START_WITH".

##### size?

> `optional` **size**: `number`

The maximum number of results to return.

##### type?

> `optional` **type**: [`LineType`](README.md#linetype)

The type of the phone number.

#### Source

[numbers/lib/types/NumbersSearchFilter.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersSearchFilter.ts#L7)

***

### NumbersSearchSimple

> **NumbersSearchSimple**: `object`

Represents simple search options for phone numbers.

#### Type declaration

##### contains?

> `optional` **contains**: `string`

Filter numbers that contain a specific string.

##### endsWith?

> `optional` **endsWith**: `string`

Filter numbers that end with a specific string.

##### startsWith?

> `optional` **startsWith**: `string`

Filter numbers that start with a specific string.

#### Source

[numbers/lib/types/NumbersSearchSimple.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersSearchSimple.ts#L4)

***

### NumbersUpdateParams

> **NumbersUpdateParams**: `object`

Represents parameters for updating phone numbers.

#### Type declaration

##### appId?

> `optional` **appId**: `string`

The application ID associated with the phone number.

##### ~~applicationId?~~

> `optional` **applicationId**: `string`

The application ID associated with the phone number.

###### Deprecated

Please use app_id

##### country

> **country**: [`Country`](README.md#country)

The two-character country code in ISO 3166-1 alpha-2 format.
Example: "US" for the United States.

##### ~~messagesCallbackType?~~

> `optional` **messagesCallbackType**: [`MessagesCallbackTypeEnum`](README.md#messagescallbacktypeenum)

The type of messages callback: "app".

###### Deprecated

Use voiceCallbackType instead.

##### ~~messagesCallbackValue?~~

> `optional` **messagesCallbackValue**: `string`

The value for messages callback.

###### Deprecated

Use voiceCallbackValue instead.

##### moHttpUrl?

> `optional` **moHttpUrl**: `string`

The URL of the webhook endpoint that handles inbound messages.

##### moSmppSysType?

> `optional` **moSmppSysType**: `string`

The system type for SMPP MO messages.

##### msisdn

> **msisdn**: `string`

The phone number in E.164 format.
Example: "+1234567890".

##### voiceCallbackType?

> `optional` **voiceCallbackType**: [`VoiceCallbackTypeEnum`](README.md#voicecallbacktypeenum)

The type of voice callback: "sip", "tel", or "app".

##### voiceCallbackValue?

> `optional` **voiceCallbackValue**: `string`

The value for voice callback.

##### voiceStatusCallback?

> `optional` **voiceStatusCallback**: `string`

The URL of the voice status callback.

#### Source

[numbers/lib/types/NumbersUpdateParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5310f76130e668a805c96ee2a6870ee78d806029/packages/numbers/lib/types/NumbersUpdateParams.ts#L7)
