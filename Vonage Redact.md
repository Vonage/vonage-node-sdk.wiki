**Vonage Redact** • **Docs**

***

[Documentation](../README.md) / Vonage Redact

# Vonage Redact SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/redact?label=%40vonage%2Fredact&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Redact (for version 1) SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

-   [Installation](#installation)
-   [Usage](#usage)
-   [Promises](#promises)
-   [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Redact API.

### With NPM

```bash
npm install @vonage/redact
```

### With Yarn

```bash
yarn add @vonage/redact
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it
as the `redact` property off of the client that you instantiate.

```js
const { Vonage } = require('@vonage/server-sdk')
const { ProductType, Type } = require('@vonage/redact');

const credentials = {
  apiKey: API_KEY,
  apiSecret: API_SECRET,
}

const options = {}
const vonage = new Vonage(credentials, options)

vonage.redact
  .redactMessage({
    id: '209ab3c7536542b91e8b5aef032f6861',
    product: ProductType.SMS,
    type: Type.INBOUND,
  })
  .then((resp) => console.log(resp))
  .catch((err) => console.error(err))
```

### Standalone

Unlike the other SDK's this package is not include in the [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk)

```js
const { Auth } = require('@vonage/auth')
const { Redact } = require('@vonage/redact')

const credentials = new Auth({
    apiKey: API_KEY,
    apiSecret: API_SECRET,
})
const options = {}
const redactClient = new Redact(credentials, options)
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can eitherresolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.redact
  .redactMessage({
    id: '209ab3c7536542b91e8b5aef032f6861',
    product: ProductType.SMS,
    type: Type.INBOUND,
  });

vonage.redact
  .redactMessage({
    id: '209ab3c7536542b91e8b5aef032f6861',
    product: ProductType.SMS,
    type: Type.INBOUND,
  })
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

### ProductType

Enum representing different product types for redaction requests.

#### Enumeration Members

##### NumberInsight

> **NumberInsight**: `"NumberInsight"`

Represents the Number Insight product.

###### Source

[redact/lib/enums/product.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/enums/product.ts#L18)

##### SMS

> **SMS**: `"SMS"`

Represents the SMS product.

###### Source

[redact/lib/enums/product.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/enums/product.ts#L8)

##### Verify

> **Verify**: `"Verify"`

Represents the Verify product.

###### Source

[redact/lib/enums/product.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/enums/product.ts#L23)

##### VerifySDK

> **VerifySDK**: `"VerifySDK"`

Represents the Verify SDK product.

###### Source

[redact/lib/enums/product.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/enums/product.ts#L28)

##### Voice

> **Voice**: `"Voice"`

Represents the Voice product.

###### Source

[redact/lib/enums/product.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/enums/product.ts#L13)

***

### Type

Enum representing different message types for redaction requests.

#### Enumeration Members

##### INBOUND

> **INBOUND**: `"Inbound"`

Represents an inbound message type.

###### Source

[redact/lib/enums/type.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/enums/type.ts#L8)

##### OUTBOUND

> **OUTBOUND**: `"Outbound"`

Represents an outbound message type.

###### Source

[redact/lib/enums/type.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/enums/type.ts#L13)

## Classes

### Redact

Represents a client for the Redact API that extends the Vonage Client.

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Redact()

> **new Redact**(`credentials`, `options`?): [`Redact`](README.md#redact)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Redact`](README.md#redact)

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

The authentication type used for Redact API requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[redact/lib/redact.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/redact.ts#L11)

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

##### redactMessage()

> **redactMessage**(`params`): `Promise`\<`void`\>

Redacts a specific message using the provided parameters.

###### Parameters

• **params**: [`TransactionParams`](README.md#transactionparams)

Parameters for redacting a message.

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the redaction is successful.

###### Throws

If there is an error in processing the redaction request.

###### Source

[redact/lib/redact.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/redact.ts#L21)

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

## Interfaces

### ErrorResponse

Represents an error response.

#### Properties

##### detail

> **detail**: `string`

A detailed description of the error.

###### Source

[redact/lib/interfaces/response/errorResponse.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/interfaces/response/errorResponse.ts#L18)

##### instance

> **instance**: `string`

An instance identifier associated with the error.

###### Source

[redact/lib/interfaces/response/errorResponse.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/interfaces/response/errorResponse.ts#L23)

##### title

> **title**: `string`

A short title or summary of the error.

###### Source

[redact/lib/interfaces/response/errorResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/interfaces/response/errorResponse.ts#L13)

##### type

> **type**: `string`

The type of error.

###### Source

[redact/lib/interfaces/response/errorResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/interfaces/response/errorResponse.ts#L8)

***

### TransactionRequest

Represents a request to redact a specific message.

#### Properties

##### id

> **id**: `string`

The transaction ID to redact.

###### Source

[redact/lib/interfaces/request/transactionRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/interfaces/request/transactionRequest.ts#L10)

##### product

> **product**: [`ProductType`](README.md#producttype)

Product name that the ID provided relates to.
Must be one of: sms, voice, number-insight, verify, verify-sdk, messages.

###### Source

[redact/lib/interfaces/request/transactionRequest.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/interfaces/request/transactionRequest.ts#L16)

##### type

> **type**: [`Type`](README.md#type)

Required if redacting SMS data. Must be one of: inbound, outbound.

###### Source

[redact/lib/interfaces/request/transactionRequest.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/interfaces/request/transactionRequest.ts#L21)

## Type Aliases

### TransactionParams

> **TransactionParams**: `object`

Represents parameters for a transaction redaction request.

#### Type declaration

##### id

> **id**: `string`

The transaction ID to redact.

##### product

> **product**: [`ProductType`](README.md#producttype)

Product name that the ID provided relates to.
Must be one of: sms, voice, number-insight, verify, verify-sdk, messages.

##### type

> **type**: [`Type`](README.md#type)

Required if redacting SMS data. Must be one of: inbound, outbound.

#### Source

[redact/lib/types/transactionParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/redact/lib/types/transactionParams.ts#L6)
