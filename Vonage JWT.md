**Vonage JWT** • **Docs**

***

[Documentation](../README.md) / Vonage JWT

# Vonage Number Insights SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/number-insights?label=%40vonage%2Fnumber-insights&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Number Insights SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.nexmo.com](https://developer.nexmo.com/).

If you are updating from V2 to V3, please check the migration guide found [here](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/number-insights/v2_TO_v3_MIGRATION_GUIDE.md)

* [Installation](#installation)
* [Usage](#usage)
* [Promises](#promises)
* [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Messages API.

### With NPM

```bash
npm install @vonage/number-insights
```

### With Yarn

```bash
yarn add @vonage/number-insights
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `messages` property off of the client that you instantiate.

```js
const { Auth } = require('@vonage/auth);
const { Vonage } = require('@vonage/server-sdk');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};
const vonage = new Vonage(credentials, options);

vonage.numberInsights.basicLookup(PHONE_NUMBER)
  .then(resp => console.log(resp))
  .catch(err => console.error(err));
```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if you only need to use the Messages API. All you need to do is `require('@vonage/number-insights')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/auth');
const { NumberInsights } = require('@vonage/number-insights');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};

const niClient = new NumberInsights(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.numberInsights.basicLookup(PHONE_NUMBER)

vonage.numberInsights.basicLookup(PHONE_NUMBER)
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

### CallerType

Enum representing the type of caller for a phone number.

#### Enumeration Members

##### BUSINESS

> **BUSINESS**: `"business"`

The value will be "business" if the owner of a phone number is a business.

###### Source

[number-insights/lib/enums/CallerType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/CallerType.ts#L13)

##### CONSUMER

> **CONSUMER**: `"consumer"`

The value will be "consumer" if the owner of a phone number is an individual.

###### Source

[number-insights/lib/enums/CallerType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/CallerType.ts#L18)

##### UNKNOWN

> **UNKNOWN**: `"unknown"`

The value will be "unknown" if the information about the caller type is not available.

###### Source

[number-insights/lib/enums/CallerType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/CallerType.ts#L8)

***

### LookupOutcome

Enum representing the outcomes of a lookup operation.

#### Enumeration Members

##### FAILED

> **FAILED**: `2`

The lookup operation failed.

###### Source

[number-insights/lib/enums/LookupOutcome.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/LookupOutcome.ts#L18)

##### PARTIAL\_SUCCESS

> **PARTIAL\_SUCCESS**: `1`

The lookup operation partially succeeded.

###### Source

[number-insights/lib/enums/LookupOutcome.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/LookupOutcome.ts#L13)

##### SUCCESS

> **SUCCESS**: `0`

The lookup operation was successful.

###### Source

[number-insights/lib/enums/LookupOutcome.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/LookupOutcome.ts#L8)

***

### NetworkType

Enum representing the type of network associated with a phone number.

#### Enumeration Members

##### LANDLINE

> **LANDLINE**: `"landline"`

The phone number is associated with a landline network.

###### Source

[number-insights/lib/enums/NetworkType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/NetworkType.ts#L13)

##### LANDLINE\_PREMIUM

> **LANDLINE\_PREMIUM**: `"landline_premium"`

The phone number is associated with a premium landline network.

###### Source

[number-insights/lib/enums/NetworkType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/NetworkType.ts#L18)

##### LANDLINE\_TOLLFREE

> **LANDLINE\_TOLLFREE**: `"landline_tollfree"`

The phone number is associated with a toll-free landline network.

###### Source

[number-insights/lib/enums/NetworkType.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/NetworkType.ts#L23)

##### MOBILE

> **MOBILE**: `"mobile"`

The phone number is associated with a mobile network.

###### Source

[number-insights/lib/enums/NetworkType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/NetworkType.ts#L8)

##### PAGER

> **PAGER**: `"pager"`

The phone number is associated with a pager network.

###### Source

[number-insights/lib/enums/NetworkType.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/NetworkType.ts#L38)

##### UNKNOWN

> **UNKNOWN**: `"unknown"`

The type of network associated with the phone number is unknown.

###### Source

[number-insights/lib/enums/NetworkType.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/NetworkType.ts#L33)

##### VIRTUAL

> **VIRTUAL**: `"virtual"`

The phone number is associated with a virtual network.

###### Source

[number-insights/lib/enums/NetworkType.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/NetworkType.ts#L28)

***

### Reachable

Enum representing the reachability status of a phone number.

#### Enumeration Members

##### ABSENT

> **ABSENT**: `"absent"`

The phone number's owner is absent.

###### Source

[number-insights/lib/enums/Reachable.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/Reachable.ts#L23)

##### BAD\_NUMBER

> **BAD\_NUMBER**: `"bad_number"`

The phone number is invalid or a bad number.

###### Source

[number-insights/lib/enums/Reachable.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/Reachable.ts#L28)

##### BLACKLISTED

> **BLACKLISTED**: `"blacklisted"`

The phone number is blacklisted.

###### Source

[number-insights/lib/enums/Reachable.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/Reachable.ts#L33)

##### REACHABLE

> **REACHABLE**: `"reachable"`

The phone number is reachable.

###### Source

[number-insights/lib/enums/Reachable.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/Reachable.ts#L13)

##### UNDELIVERABLE

> **UNDELIVERABLE**: `"undeliverable"`

The phone number is undeliverable.

###### Source

[number-insights/lib/enums/Reachable.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/Reachable.ts#L18)

##### UNKNOWN

> **UNKNOWN**: `"unknown"`

The reachability status is unknown.

###### Source

[number-insights/lib/enums/Reachable.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/Reachable.ts#L8)

***

### ValidNumber

Enum representing the validity status of a phone number.

#### Enumeration Members

##### INFERRED

> **INFERRED**: `"inferred"`

The validity of the phone number is inferred.

###### Source

[number-insights/lib/enums/ValidNumber.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/ValidNumber.ts#L23)

##### INFERRED\_NOT\_VALID

> **INFERRED\_NOT\_VALID**: `"inferred_not_valid"`

The inferred validity of the phone number is not valid.

###### Source

[number-insights/lib/enums/ValidNumber.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/ValidNumber.ts#L28)

##### NOT\_VALID

> **NOT\_VALID**: `"not_valid"`

The phone number is not valid.

###### Source

[number-insights/lib/enums/ValidNumber.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/ValidNumber.ts#L18)

##### UNKNOWN

> **UNKNOWN**: `"unknown"`

The validity status is unknown.

###### Source

[number-insights/lib/enums/ValidNumber.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/ValidNumber.ts#L8)

##### VALID

> **VALID**: `"valid"`

The phone number is valid.

###### Source

[number-insights/lib/enums/ValidNumber.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/enums/ValidNumber.ts#L13)

## Classes

### NumberInsights

Client for the Vonage Number Insights API.

#### Examples

Create a standalone Number Insight client

```ts
import { NumberInsights } from '@vonage/numberInsight';

const numberInsightClient = new NumberInsights({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Number Insight client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const numberInsightClient = vonage.numberInsight;
```

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new NumberInsights()

> **new NumberInsights**(`credentials`, `options`?): [`NumberInsights`](README.md#numberinsights)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`NumberInsights`](README.md#numberinsights)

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

> `protected` `optional` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype)

The type of authentication used for the client's requests.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

server-client/dist/client.d.ts:15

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

##### advancedLookup()

> **advancedLookup**(`phoneNumber`, `options`?): `Promise`\<[`AdvancedResponse`](README.md#advancedresponse)\>

Perform an advanced number lookup operation.

###### Parameters

• **phoneNumber**: `string`

The phone number to perform the lookup for.

• **options?**: [`AdvancedLookupOptions`](README.md#advancedlookupoptions)

Additional options for the lookup.

###### Returns

`Promise`\<[`AdvancedResponse`](README.md#advancedresponse)\>

A promise that resolves to the advanced lookup response.

###### Example

```ts
const lookup = await numberInsightsClient.advancedLookup('15555551212');
console.log(`Ths number is ${lookup.valid_number}`);
```

###### Source

[number-insights/lib/number-insights.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/number-insights.ts#L54)

##### asyncAdvancedLookup()

> **asyncAdvancedLookup**(`phoneNumber`, `callback`, `options`): `Promise`\<[`AsyncAdvancedResponse`](README.md#asyncadvancedresponse)\>

Perform an asynchronous advanced number lookup operation.

###### Parameters

• **phoneNumber**: `string`

The phone number to perform the lookup for.

• **callback**: `string`

The callback URL for receiving the async lookup response.

• **options**: [`StandardLookupOptions`](README.md#standardlookupoptions)

Additional options for the lookup.

###### Returns

`Promise`\<[`AsyncAdvancedResponse`](README.md#asyncadvancedresponse)\>

A promise that resolves to the async advanced lookup response.

###### Examples

```ts
const lookup = await numberInsightsClient.asyncAdvancedLookup(
  '15555551212',
  'https://example.com/number-insights',
);
console.log(`The request ID is ${lookup.request_id}`);
```

Lookup with the CNAME option:
```ts
const lookup = await numberInsightsClient.asyncAdvancedLookup(
  '15555551212',
  'https://example.com/number-insights',
  { cname: true },
);
console.log(`The request ID is ${lookup.request_id}`);
```

###### Source

[number-insights/lib/number-insights.ts:94](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/number-insights.ts#L94)

##### basicLookup()

> **basicLookup**(`phoneNumber`, `options`?): `Promise`\<[`BasicResponse`](README.md#basicresponse)\>

Perform a basic number lookup operation.

###### Parameters

• **phoneNumber**: `string`

The phone number to perform the lookup for.

• **options?**: [`BasicLookupOptions`](README.md#basiclookupoptions)

Additional options for the lookup.

###### Returns

`Promise`\<[`BasicResponse`](README.md#basicresponse)\>

A promise that resolves to the basic lookup response.

###### Examples

```ts
const lookup = await numberInsightsClient.basicLookup(
  '15555551212',
);
console.log(`The request ID is ${lookup.request_id}`);
```

Lookup with the country option:
```ts
const lookup = await numberInsightsClient.basicLookup(
  '15555551212',
  { country: 'US' },
);
console.log(`The request ID is ${lookup.request_id}`);
```

###### Source

[number-insights/lib/number-insights.ts:132](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/number-insights.ts#L132)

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

##### standardLookup()

> **standardLookup**(`phoneNumber`, `options`?): `Promise`\<[`StandardResponse`](README.md#standardresponse)\>

Perform a standard number lookup operation.

###### Parameters

• **phoneNumber**: `string`

The phone number to perform the lookup for.

• **options?**: [`StandardLookupOptions`](README.md#standardlookupoptions)

Additional options for the lookup.

###### Returns

`Promise`\<[`StandardResponse`](README.md#standardresponse)\>

A promise that resolves to the standard lookup response.

###### Examples

```ts
const lookup = await numberInsightsClient.standardLookup(
  '15555551212',
);
console.log(`The request ID is ${lookup.request_id}`);
```

Lookup with the cname option:
```ts
const lookup = await numberInsightsClient.standardLookup(
  '15555551212',
  { cname: true },
);
console.log(`The request ID is ${lookup.request_id}`);
```

###### Source

[number-insights/lib/number-insights.ts:169](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/number-insights.ts#L169)

## Type Aliases

### AdvancedLookupOptions

> **AdvancedLookupOptions**: [`StandardLookupOptions`](README.md#standardlookupoptions) & `object`

Interface representing advanced lookup options for a phone number lookup operation.

#### Type declaration

##### real\_time\_data?

> `optional` **real\_time\_data**: `boolean`

Indicates whether real-time data should be included in the lookup.
If `true`, real-time data is included; otherwise, it's not included.

#### Source

[number-insights/lib/types/AdvancedLookupOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/AdvancedLookupOptions.ts#L6)

***

### AdvancedResponse

> **AdvancedResponse**: [`StandardResponse`](README.md#standardresponse) & `object`

Type representing an advanced response from a phone number lookup operation.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### lookup\_outcome

> **lookup\_outcome**: [`LookupOutcome`](README.md#lookupoutcome)

The outcome of the lookup operation, represented by a `LookupOutcome` enum value.

##### lookup\_outcome\_message

> **lookup\_outcome\_message**: `string`

A message describing the outcome of the lookup operation.

##### reachable

> **reachable**: [`Reachable`](README.md#reachable)

The reachability status of the phone number, represented by a `Reachable` enum value.

##### real\_time\_data

> **real\_time\_data**: [`RealTimeDataResponse`](README.md#realtimedataresponse)

Real-time data related to the phone number.

##### roaming

> **roaming**: [`RoamingDataResponse`](README.md#roamingdataresponse) \| `string`

Information about the roaming status of the phone number.

##### valid\_number

> **valid\_number**: [`ValidNumber`](README.md#validnumber)

The validity status of the phone number, represented by a `ValidNumber` enum value.

#### Source

[number-insights/lib/types/Responses/AdvancedResponse.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/Responses/AdvancedResponse.ts#L18)

***

### AsyncAdvancedLookupOptions

> **AsyncAdvancedLookupOptions**: [`StandardLookupOptions`](README.md#standardlookupoptions) & `object`

Interface representing asynchronous advanced lookup options for a phone number lookup operation.

#### Type declaration

##### callback

> **callback**: `string`

The callback URL to which the lookup response will be sent asynchronously.

#### Source

[number-insights/lib/types/AsyncAdvancedLookupOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/AsyncAdvancedLookupOptions.ts#L6)

***

### AsyncAdvancedResponse

> **AsyncAdvancedResponse**: `object`

Type representing an asynchronous advanced response from a phone number lookup operation.
This response may include additional details about the request and its status.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### error\_text

> **error\_text**: `string`

Any error text or message associated with the response.

##### number

> **number**: `string`

The phone number associated with the response.

##### remaining\_balance

> **remaining\_balance**: `string`

Your account balance in EUR after this request.

##### request\_id

> **request\_id**: `string`

The unique identifier for the request.

##### request\_price

> **request\_price**: `string`

The amount in EUR charged to your account for this request.

##### status

> **status**: `number`

The status code of the response.

#### Source

[number-insights/lib/types/Responses/AsyncAdvancedResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/Responses/AsyncAdvancedResponse.ts#L9)

***

### BasicLookupOptions

> **BasicLookupOptions**: `object`

Basic lookup options for a phone number lookup operation.

#### Type declaration

##### country?

> `optional` **country**: `string`

The two-character country code for the phone number's country.

#### Source

[number-insights/lib/types/BasicLookupOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/BasicLookupOptions.ts#L4)

***

### BasicResponse

> **BasicResponse**: `object`

Type representing a basic response from a phone number lookup operation.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### country\_code

> **country\_code**: `string`

The two-character country code for the phone number.

##### country\_code\_iso3

> **country\_code\_iso3**: `string`

The three-character country code for the phone number.

##### country\_name

> **country\_name**: `string`

The full name of the country that the phone number is registered in.

##### country\_prefix

> **country\_prefix**: `string`

The numeric prefix for the country that the phone number is registered in.

##### international\_format\_number

> **international\_format\_number**: `string`

The phone number in international format.

##### national\_format\_number

> **national\_format\_number**: `string`

The phone number in the format used by the country.

##### request\_id

> **request\_id**: `string`

The unique identifier for the request.

##### status

> **status**: `number`

The status code of the response.

##### status\_message

> **status\_message**: `string`

The status message of the response.

#### Source

[number-insights/lib/types/Responses/BasicResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/Responses/BasicResponse.ts#L8)

***

### CallerIdentityResponse

> **CallerIdentityResponse**: `object`

Type representing the identity of a caller.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### caller\_name

> **caller\_name**: `string`

The caller's name.

##### caller\_type

> **caller\_type**: [`CallerType`](README.md#callertype)

The type of the caller, either "business," "consumer," or "unknown."

##### first\_name

> **first\_name**: `string`

The caller's first name.

##### last\_name

> **last\_name**: `string`

The caller's last name.

#### Source

[number-insights/lib/types/Responses/CallerIdentityResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/Responses/CallerIdentityResponse.ts#L10)

***

### CarrierInfoResponse

> **CarrierInfoResponse**: `object`

Type representing carrier information.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### country

> **country**: `string`

The country in which the carrier operates.

##### name

> **name**: `string`

The full name of the carrier.

##### network\_code

> **network\_code**: `string`

The network code associated with the carrier.

##### network\_type

> **network\_type**: [`NetworkType`](README.md#networktype)

The type of network associated with the carrier.

#### Source

[number-insights/lib/types/Responses/CarrierInforResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/Responses/CarrierInforResponse.ts#L10)

***

### NumberInsightsResponse\<T\>

> **NumberInsightsResponse**\<`T`\>: [`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>

Interface representing a response from a number insights operation.
This extends the `VetchResponse<T>` interface.

#### Type parameters

• **T**

#### Source

[number-insights/lib/types/NumberInsightsResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/NumberInsightsResponse.ts#L7)

***

### RealTimeDataResponse

> **RealTimeDataResponse**: `object`

Type representing real-time data related to a phone number.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### active\_status

> **active\_status**: `string`

##### handset\_status

> **handset\_status**: `string`

#### Source

[number-insights/lib/types/Responses/RealTimeDataResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/Responses/RealTimeDataResponse.ts#L8)

***

### RoamingDataResponse

> **RoamingDataResponse**: `object`

Type representing information about the roaming status of a phone number.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### roaming\_country\_code

> **roaming\_country\_code**: `string`

##### roaming\_network\_code

> **roaming\_network\_code**: `string`

##### roaming\_network\_name

> **roaming\_network\_name**: `string`

##### status

> **status**: `string`

#### Source

[number-insights/lib/types/Responses/RoamingDataResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/Responses/RoamingDataResponse.ts#L8)

***

### StandardLookupOptions

> **StandardLookupOptions**: [`BasicLookupOptions`](README.md#basiclookupoptions) & `object`

Interface representing standard lookup options for a phone number lookup operation.

#### Type declaration

##### cname?

> `optional` **cname**: `boolean`

Indicates whether caller name (CNAME) information should be included in the lookup.
If `true`, CNAME information is included; otherwise, it's not included.

#### Source

[number-insights/lib/types/StandardLookupOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/StandardLookupOptions.ts#L6)

***

### StandardResponse

> **StandardResponse**: [`BasicResponse`](README.md#basicresponse) & `object`

Type representing a standard response from a phone number lookup operation.
This response includes various details such as pricing, carrier information, porting status, and caller identity.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### caller\_identity

> **caller\_identity**: [`CallerIdentityResponse`](README.md#calleridentityresponse)

Information about the caller's identity.

##### caller\_name

> **caller\_name**: `string`

Full name of the person or business who owns the phone number.

##### caller\_type

> **caller\_type**: [`CallerType`](README.md#callertype)

The type of caller, either "business," "consumer," or "unknown."

##### country\_code

> **country\_code**: `string`

The two-character country code for the phone number.

##### country\_code\_iso3

> **country\_code\_iso3**: `string`

The three-character country code for the phone number.

##### country\_name

> **country\_name**: `string`

The full name of the country that the phone number is registered in.

##### country\_prefix

> **country\_prefix**: `string`

The numeric prefix for the country that the phone number is registered in.

##### current\_carrier

> **current\_carrier**: [`CarrierInfoResponse`](README.md#carrierinforesponse)

Information about the current carrier of the phone number.

##### first\_name

> **first\_name**: `string`

First name of the person who owns the phone number.

##### international\_format\_number

> **international\_format\_number**: `string`

The phone number in international format.

##### last\_name

> **last\_name**: `string`

Last name of the person who owns the phone number.

##### national\_format\_number

> **national\_format\_number**: `string`

The phone number in the format used by the country.

##### original\_carrier

> **original\_carrier**: [`CarrierInfoResponse`](README.md#carrierinforesponse)

Information about the original carrier of the phone number.

##### ported

> **ported**: `string`

Porting status of the phone number.

##### refund\_price

> **refund\_price**: `string`

The refund amount in EUR, reflecting lookup and CNAM pricing.

##### remaining\_balance

> **remaining\_balance**: `string`

Your account balance in EUR after this request.

##### request\_id

> **request\_id**: `string`

The unique identifier for the request.

##### request\_price

> **request\_price**: `string`

The price charged for the request in EUR.

##### status

> **status**: `number`

The status code of the response.

##### status\_message

> **status\_message**: `string`

The status message of the response.

#### Source

[number-insights/lib/types/Responses/StandardResponse.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/number-insights/lib/types/Responses/StandardResponse.ts#L14)
