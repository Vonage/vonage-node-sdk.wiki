**Vonage Vetch** • **Docs**

***

[Documentation](../README.md) / Vonage Vetch

# Vonage Vetch SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/vetch?label=%40vonage%2Fvetch&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage `Vetch`er SDK for Node.js used to wrap a request using `node-fetch` to call [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

* [Installation](#installation)
* [Usage](#usage)
    * [Options](#options)
* [Testing](#testing)

## Installation

### With NPM

```bash
npm install @vonage/vetch
```

### With Yarn

```bash
yarn add @vonage/vetch
```

## Using the Vonage Vetch SDK

Vetch will return a [`VetchResponse`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/vetch/lib/types.ts#L28)

```js
const { request } = require('@vonage/vetch');

const response = await request({
  url: 'https://rest.nexmo.com/account/numbers'
})

console.log(response.data);
// Will output the json data from the API response
```

### Options

`options` are a superset from the request package. See [`VetchOptions`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/vetch/lib/interfaces/vetchOptions.ts) for more detail

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: ../../LICENSE.txt

## Enumerations

### ContentType

Enum representing possible MIME types for the 'content-type' HTTP header that
Vonage API's could accept.

Note: Most of the APIs will only accept `application/json`.  Please refer
to the specific API documentation to determine if another content type is
accepted

#### Enumeration Members

##### CSV

> **CSV**: `"text/csv"`

Represents the MIME type for CSV data.

###### Source

[packages/vetch/lib/enums/contentType.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/contentType.ts#L20)

##### FORM\_URLENCODED

> **FORM\_URLENCODED**: `"application/x-www-form-urlencoded"`

Represents the MIME type for URL-encoded form data.

###### Source

[packages/vetch/lib/enums/contentType.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/contentType.ts#L14)

##### JSON

> **JSON**: `"application/json"`

Represents the MIME type for JSON data.

###### Source

[packages/vetch/lib/enums/contentType.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/contentType.ts#L11)

##### XML

> **XML**: `"application/xml"`

Represents the MIME type for XML data.

###### Source

[packages/vetch/lib/enums/contentType.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/contentType.ts#L17)

***

### HTTPMethods

Enum representing the HTTP methods that can be used for Vonage API requests.

#### Enumeration Members

##### DELETE

> **DELETE**: `"DELETE"`

Represents an HTTP DELETE request.

###### Source

[packages/vetch/lib/enums/HTTPMethods.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/HTTPMethods.ts#L12)

##### GET

> **GET**: `"GET"`

Represents an HTTP GET request.

###### Source

[packages/vetch/lib/enums/HTTPMethods.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/HTTPMethods.ts#L6)

##### PATCH

> **PATCH**: `"PATCH"`

Represents an HTTP PATCH request.

###### Source

[packages/vetch/lib/enums/HTTPMethods.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/HTTPMethods.ts#L18)

##### POST

> **POST**: `"POST"`

Represents an HTTP POST request.

###### Source

[packages/vetch/lib/enums/HTTPMethods.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/HTTPMethods.ts#L9)

##### PUT

> **PUT**: `"PUT"`

Represents an HTTP PUT request.

###### Source

[packages/vetch/lib/enums/HTTPMethods.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/HTTPMethods.ts#L15)

***

### ~~ResponseTypes~~

#### Deprecated

Enum representing the expected response types for API requests. This was
originaly used to set what the expected response type will be. It is better
to use the content-type header from the response to decode properly.

#### Enumeration Members

##### ~~json~~

> **json**: `"json"`

Represents a JSON-formatted response.

###### Source

[packages/vetch/lib/enums/responseTypes.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/responseTypes.ts#L11)

##### ~~stream~~

> **stream**: `"stream"`

Represents a stream response, typically for handling large data or files.

###### Source

[packages/vetch/lib/enums/responseTypes.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/responseTypes.ts#L16)

##### ~~text~~

> **text**: `"text"`

Represents a plain text response.

###### Source

[packages/vetch/lib/enums/responseTypes.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/enums/responseTypes.ts#L21)

## Classes

### VetchError

Class representing an error from a Vetch API request. Extends the built-in
Error class and adds additional properties related to the API request and
response.

#### Template

The type of the data payload in the VetchResponse, expected to be an object that has been decoded from JSON or WebForm.

#### Extends

- `Error`

#### Constructors

##### new VetchError()

> **new VetchError**(`message`, `options`, `response`?): [`VetchError`](README.md#vetcherror)

Creates an instance of VetchError.

###### Parameters

• **message**: `string`

The error message.

• **options**: [`VetchOptions`](README.md#vetchoptions)

Configuration options for the API request.

• **response?**: `Response`

Configuration options for the API request.

###### Returns

[`VetchError`](README.md#vetcherror)

###### Overrides

`Error.constructor`

###### Source

[packages/vetch/lib/errors/vetchError.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/errors/vetchError.ts#L27)

#### Properties

##### code?

> `optional` **code**: `string`

An optional error code.

###### Source

[packages/vetch/lib/errors/vetchError.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/errors/vetchError.ts#L16)

##### config

> **config**: [`VetchOptions`](README.md#vetchoptions)

Configuration options for the API request.

###### Source

[packages/vetch/lib/errors/vetchError.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/errors/vetchError.ts#L17)

##### message

> **message**: `string`

###### Inherited from

`Error.message`

###### Source

node\_modules/typescript/lib/lib.es5.d.ts:1077

##### name

> **name**: `string`

###### Inherited from

`Error.name`

###### Source

node\_modules/typescript/lib/lib.es5.d.ts:1076

##### response?

> `optional` **response**: `Response`

The API response that resulted in the error.

###### Source

[packages/vetch/lib/errors/vetchError.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/errors/vetchError.ts#L18)

##### stack?

> `optional` **stack**: `string`

###### Inherited from

`Error.stack`

###### Source

node\_modules/typescript/lib/lib.es5.d.ts:1078

##### prepareStackTrace()?

> `static` `optional` **prepareStackTrace**: (`err`, `stackTraces`) => `any`

Optional override for formatting stack traces

###### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

###### Parameters

• **err**: `Error`

• **stackTraces**: `CallSite`[]

###### Returns

`any`

###### Inherited from

`Error.prepareStackTrace`

###### Source

node\_modules/@types/node/globals.d.ts:28

##### stackTraceLimit

> `static` **stackTraceLimit**: `number`

###### Inherited from

`Error.stackTraceLimit`

###### Source

node\_modules/@types/node/globals.d.ts:30

#### Methods

##### captureStackTrace()

> `static` **captureStackTrace**(`targetObject`, `constructorOpt`?): `void`

Create .stack property on a target object

###### Parameters

• **targetObject**: `object`

• **constructorOpt?**: `Function`

###### Returns

`void`

###### Inherited from

`Error.captureStackTrace`

###### Source

node\_modules/@types/node/globals.d.ts:21

## Type Aliases

### Headers

> **Headers**: `object`

Interface representing HTTP headers as a string-keyed object. Each property
represents a header name, and the associated value can be a string or an
array of strings. Includes optional 'authorization' and 'content-type'
properties with restricted possible values for 'content-type'.

#### Index signature

 \[`index`: `string`\]: `string`

#### Source

[packages/vetch/lib/types/headers.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/types/headers.ts#L7)

***

### VetchOptions

> **VetchOptions**: `object`

Options to configure the Vetch request.

#### Type declaration

##### appendUserAgent?

> `optional` **appendUserAgent**: `string`

Additional user agent string to append.

##### ~~body?~~

> `optional` **body**: `Record`\<`string`, `string` \| readonly `string`[]\> \| `string`

###### Deprecated

Use 'data' instead of 'body'

##### checkStatus()?

> `optional` **checkStatus**: (`status`) => `boolean`

A function to check the response status.

###### Parameters

• **status**: `number`

###### Returns

`boolean`

##### data?

> `optional` **data**: `Record`\<`string`, `string` \| readonly `string`[]\> \| `string`

Request body data. Use 'data' instead of 'body' for newer implementations.

##### headers?

> `optional` **headers**: [`Headers`](README.md#headers)

The headers to be sent with the request.

##### method

> **method**: [`HTTPMethods`](README.md#httpmethods)

The HTTP method to use for the request, e.g., GET, POST, etc.

##### params?

> `optional` **params**: `Record`\<`string`, `string` \| readonly `string`[]\>

Query parameters for the request.

##### ~~responseType?~~

> `optional` **responseType**: [`ResponseTypes`](README.md#responsetypes)

Expected response type.

###### Deprecated

`ResponseTypes` is deprecated and will be removed in future versions.

##### timeout?

> `optional` **timeout**: `number`

Time in milliseconds to wait for the request to complete.

##### type

> **type**: [`ContentType`](README.md#contenttype)

The content type for the request, e.g., JSON, WebForm, etc.

##### url

> **url**: `string`

The URL endpoint for the request.

#### Source

[packages/vetch/lib/types/vetchOptions.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/types/vetchOptions.ts#L7)

***

### ~~VetchPromise\<T\>~~

> **VetchPromise**\<`T`\>: `Promise`\<[`VetchResponse`](README.md#vetchresponset)\<`T`\>\>

Type representing a promise that resolves with a standardized Vetch API
response. Vetch ("Vonage Fetch") ensures a consistent API response
structure, irrespective of the HTTP adapter utilized by the developer.

#### Deprecated

#### Type parameters

• **T**

The type of the data payload in the VetchResponse, expected to be an object that has been decoded from JSON or WebForm.

#### Source

[packages/vetch/lib/types/vetchPromise.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/types/vetchPromise.ts#L12)

***

### VetchResponse\<T\>

> **VetchResponse**\<`T`\>: `object`

Represents the response returned by a Vetch request.

#### Type parameters

• **T**

The type of the response data.

#### Type declaration

##### config

> **config**: [`VetchOptions`](README.md#vetchoptions)

The configuration options used for the request.

##### data

> **data**: `T`

The parsed response data.

##### headers

> **headers**: [`Headers`](README.md#headers)

The response headers.

##### request

> **request**: [`VetchOptions`](README.md#vetchoptions)

The configuration options for the request (same as 'config').

##### status

> **status**: `number`

The HTTP status code of the response.

##### statusText

> **statusText**: `string`

The HTTP status text of the response.

#### Source

[packages/vetch/lib/types/vetchResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/vetch/lib/types/vetchResponse.ts#L9)
