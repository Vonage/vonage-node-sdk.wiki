**Vonage Number Insights V2** • **Docs**

***

[Documentation](../README.md) / Vonage Number Insights V2

# Vonage Number Insight V2 SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/number-insight-v2?label=%40vonage%2Fnumber-insights&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Number Insight V2 SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.nexmo.com](https://developer.nexmo.com/).

* [Installation](#installation)
* [Usage](#usage)
* [Promises](#promises)
* [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Number insights V2 API.

### With NPM

```bash
npm install @vonage/number-insight-v2
```

### With Yarn

```bash
yarn add @vonage/number-insight-v2
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `numberInsightV2` property off of the client that you instantiate.

```js
const { Auth } = require('@vonage/auth);
const { Vonage } = require('@vonage/server-sdk');
const { Insight } = require('@vonage/number-insight-v2');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};
const vonage = new Vonage(credentials, options);

vonage.numberInsightV2.checkForFraud({
  type: 'phone',
  phone: PHONE_NUMBER,
  insights: [Insight.SIM_SWAP, Insight.FRAUD_SCORE],
})
  .then(resp => console.log(resp))
  .catch(err => console.error(err));
```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if you only need to use the Number Insight v2 API. All you need to do is `require('@vonage/number-insight-v2')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/auth');
const { NumberInsightV2 } = require('@vonage/number-insight-v2');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};

const niClient = new NumberInsightV2(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.numberInsightV2.basicLookup(PHONE_NUMBER)

vonage.numberInsightV2.checkForFraud({
  type: 'phone',
  phone: PHONE_NUMBER,
  insights: [Insight.SIM_SWAP, Insight.FRAUD_SCORE],
})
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

### Insight

Enum representing the types of insights available for phone number checks.

#### Enumeration Members

##### FRAUD\_SCORE

> **FRAUD\_SCORE**: `"fraud_score"`

Use this insight to check the fraud score associated with a phone number.

###### Source

[number-insight-v2/lib/enums/insight.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/insight.ts#L8)

##### SIM\_SWAP

> **SIM\_SWAP**: `"sim_swap"`

Use this insight to check if a SIM swap has occurred for a phone number in the last 7 days.

###### Source

[number-insight-v2/lib/enums/insight.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/insight.ts#L13)

***

### Label

Enum representing the labels for risk scores.

#### Enumeration Members

##### HIGH

> **HIGH**: `"high"`

Represents a high risk score.

###### Source

[number-insight-v2/lib/enums/label.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/label.ts#L18)

##### LOW

> **LOW**: `"low"`

Represents a low risk score.

###### Source

[number-insight-v2/lib/enums/label.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/label.ts#L8)

##### MEDIUM

> **MEDIUM**: `"medium"`

Represents a medium risk score.

###### Source

[number-insight-v2/lib/enums/label.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/label.ts#L13)

***

### RiskRecommendation

Enum representing the recommendations based on risk scores.

#### Enumeration Members

##### ALLOW

> **ALLOW**: `"allow"`

Indicates that it is recommended to allow the action based on the risk score.

###### Source

[number-insight-v2/lib/enums/riskRecommendation.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/riskRecommendation.ts#L8)

##### BLOCK

> **BLOCK**: `"block"`

Indicates that it is recommended to block the action based on the risk score.

###### Source

[number-insight-v2/lib/enums/riskRecommendation.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/riskRecommendation.ts#L18)

##### FLAG

> **FLAG**: `"flag"`

Indicates that it is recommended to flag the action based on the risk score.

###### Source

[number-insight-v2/lib/enums/riskRecommendation.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/riskRecommendation.ts#L13)

***

### Status

Enum representing the possible status values for an operation.

#### Enumeration Members

##### COMPLETED

> **COMPLETED**: `"completed"`

Indicates that the operation has been completed successfully.

###### Source

[number-insight-v2/lib/enums/status.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/status.ts#L8)

##### FAILED

> **FAILED**: `"failed"`

Indicates that the operation has failed.

###### Source

[number-insight-v2/lib/enums/status.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/enums/status.ts#L13)

## Classes

### NumberInsightV2

Number Insight v2 is designed to give fraud scores for Application Integrations.
This class represents the client for making fraud check requests.

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new NumberInsightV2()

> **new NumberInsightV2**(`credentials`, `options`?): [`NumberInsightV2`](README.md#numberinsightv2)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`NumberInsightV2`](README.md#numberinsightv2)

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

> `protected` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.BASIC`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[number-insight-v2/lib/numberInsightV2.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/numberInsightV2.ts#L9)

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

##### checkForFraud()

> **checkForFraud**(`params`): `Promise`\<[`FraudCheck`](README.md#fraudcheck)\>

Make a fraud check request with the provided parameters.

###### Parameters

• **params**: [`FraudCheckParameters`](README.md#fraudcheckparameters)

The parameters for the fraud check request.

###### Returns

`Promise`\<[`FraudCheck`](README.md#fraudcheck)\>

- A Promise that resolves with the fraud score response.

###### Examples

Check for fraud on a phone number.
```ts
import { Insight } from '@vonage/number-insight-v2';
const score = await client.numberInsightV2.checkForFraud({
  type: 'phone',
  number: '447700900000',
  insights: [
    Insight.FRAUD_SCORE,
  ],
});
console.log(`Fraud score: ${score.riskScore}`);
```

Check for SIM swap on a phone number.
```ts
import { Insight } from '@vonage/number-insight-v2';
const score = await client.numberInsightV2.checkForFraud({
  type: 'phone',
  number: '447700900000',
  insights: [
    Insight.SIM_SWAP,
  ],
});
console.log(`SIM swap detected: ${score.simSwap ? 'Yes' : 'No'}`);
```

Check both fraud score and SIM swap on a phone number.
```ts
import { Insight } from '@vonage/number-insight-v2';
const score = await client.numberInsightV2.checkForFraud({
  type: 'phone',
  number: '447700900000',
  insights: [
    Insight.SIM_SWAP,
    Insight.FRAUD_SCORE,
  ],
});
console.log(`SIM swap detected: ${score.simSwap ? 'Yes' : 'No'}`);
console.log(`Fraud score: ${score.riskScore}`);
```

###### Source

[number-insight-v2/lib/numberInsightV2.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/numberInsightV2.ts#L60)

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

### FraudCheck

> **FraudCheck**: `object`

Represents the result of a fraud check request.

#### Type declaration

##### fraudScore?

> `optional` **fraudScore**: [`FraudScore`](README.md#fraudscore-1)

The result of the 'fraud_score' insight operation (optional).

##### phone

> **phone**: [`PhoneInfo`](README.md#phoneinfo)

An object containing information about the phone number used in the fraud check operation(s).

##### requestId

> **requestId**: `string`

Unique UUID for this request for reference.

##### simSwap?

> `optional` **simSwap**: [`SimSwap`](README.md#simswap-1)

The result of the 'sim_swap' insight operation (optional).

##### type

> **type**: `"phone"`

The type of lookup used in the request. Currently always 'phone'.

#### Source

[number-insight-v2/lib/types/fraudCheck.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/types/fraudCheck.ts#L8)

***

### FraudCheckParameters

> **FraudCheckParameters**: `object`

Represents the parameters for making a fraud check request.

#### Type declaration

##### insights

> **insights**: [`Insight`](README.md#insight)[]

The insight(s) you need, at least one of: 'fraud_score' and 'sim_swap'.

##### phone

> **phone**: `string`

A single phone number that you need insight about in the E.164 format.
Don't use a leading + or 00 when entering a phone number, start with the country code, e.g., 447700900000.

##### type

> **type**: `"phone"`

The type of lookup used in the request. Currently always 'phone'.

#### Source

[number-insight-v2/lib/types/parameters/fraudParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/types/parameters/fraudParameters.ts#L6)

***

### FraudCheckRequest

> **FraudCheckRequest**: `object`

Represents a fraud check request.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### insights

> **insights**: [`Insight`](README.md#insight)[]

The insight(s) you need, at least one of: 'fraud_score' and 'sim_swap'.

##### phone

> **phone**: `string`

A single phone number that you need insight about in the E.164 format.
Don't use a leading + or 00 when entering a phone number, start with the country code, e.g., 447700900000.

##### type

> **type**: `"phone"`

The type of lookup used in the request. Currently always 'phone'.

#### Source

[number-insight-v2/lib/types/requests/fraudCheckRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/types/requests/fraudCheckRequest.ts#L10)

***

### FraudCheckResponse

> **FraudCheckResponse**: `object` & `Omit`\<[`FraudCheck`](README.md#fraudcheck), `"requestId"` \| `"fraudScore"` \| `"simSwap"`\>

Represents the response from a fraud check request.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### fraud\_score

> **fraud\_score**: [`FraudScoreResponse`](README.md#fraudscoreresponse)

The response data for the 'fraud_score' insight operation.

##### request\_id

> **request\_id**: `string`

Unique UUID for this request for reference.

##### sim\_swap

> **sim\_swap**: [`SimSwap`](README.md#simswap-1)

The response data for the 'sim_swap' insight operation.

#### Source

[number-insight-v2/lib/types/responses/fraudCheckResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/types/responses/fraudCheckResponse.ts#L12)

***

### FraudScore

> **FraudScore**: `object`

Represents the result of the fraud_score insight operation.

#### Type declaration

##### label

> **label**: [`Label`](README.md#label)

Mapping of risk score to a verbose description.
Must be one of the values from the 'Label' enum.

##### riskRecommendation

> **riskRecommendation**: [`RiskRecommendation`](README.md#riskrecommendation)

Recommended action based on the riskScore.
Must be one of the values from the 'RiskRecommendation' enum.

##### riskScore

> **riskScore**: `string`

Score derived from evaluating fraud-related data associated with the phone number.

##### status

> **status**: [`Status`](README.md#status)

The status of the fraud_score call.
Must be one of the values from the 'Status' enum.

#### Source

[number-insight-v2/lib/types/fraudScore.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/types/fraudScore.ts#L6)

***

### FraudScoreResponse

> **FraudScoreResponse**: `object` & `Omit`\<[`FraudScore`](README.md#fraudscore-1), `"riskRecommendation"` \| `"riskScore"`\>

Represents the response data for the 'fraud_score' insight operation.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### risk\_recommendation

> **risk\_recommendation**: [`RiskRecommendation`](README.md#riskrecommendation)

Recommended action based on the risk_score.
Must be one of the values from the 'RiskRecommendation' enum.

##### risk\_score

> **risk\_score**: `string`

Score derived from evaluating fraud-related data associated with the phone number.

#### Source

[number-insight-v2/lib/types/responses/fraudScoreResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/types/responses/fraudScoreResponse.ts#L11)

***

### PhoneInfo

> **PhoneInfo**: `object`

Represents information about a phone number.

#### Type declaration

##### carrier?

> `optional` **carrier**: `string`

The name of the network carrier (optional).
Included if insights included 'fraud_score'.

##### phone

> **phone**: `string`

The phone number.

##### type?

> `optional` **type**: `string`

Type of phone (optional). Examples include Mobile, Landline, VOIP, PrePaid, Personal, Toll-Free.
Included if insights included 'fraud_score'.

#### Source

[number-insight-v2/lib/types/phoneInfo.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/types/phoneInfo.ts#L4)

***

### SimSwap

> **SimSwap**: `object`

Represents the result of the sim_swap insight operation.

#### Type declaration

##### reason?

> `optional` **reason**: `string`

The reason for a sim swap error response. Returned only if the sim swap check fails.

##### status

> **status**: [`Status`](README.md#status)

The status of the sim_swap call. Must be one of the values from the 'Status' enum.

##### swapped?

> `optional` **swapped**: `boolean`

true if the sim was swapped in the last 7 days, false otherwise.
Returned only if the sim swap check succeeds.

#### Source

[number-insight-v2/lib/types/simSwap.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/number-insight-v2/lib/types/simSwap.ts#L6)
