**Vonage Auth** • **Docs**

***

[Documentation](../README.md) / Vonage Auth

# Vonage Auth SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/auth?label=%40vonage%2Fauth&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Auth SDK for Node.js for creating authentication headers and signature for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

We recommend using this package as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk).

For full API documentation refer to [developer.vonage.com](https://developer.nexmo.com/).

* [Installation](#installation)
* [Usage](#usage)
  * [Options](#options)
* [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Auth SDK.

### With NPM

```bash
npm install @vonage/auth
```

### With Yarn

```bash
yarn add @vonage/auth
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `auth` property off of the client that you instantiate.

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if you only need to use the Auth API. All you need to do is `require('@vonage/auth')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/server-sdk');
// Or if standalone
const { Auth } = require('@vonage/auth');

const vonageAuth = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET,
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
});

(async () => {
  const basicHeader = vonageAuth.createBasicHeader();
  console.log(basicHeader);
})()
```

### Options

Options is an object with the following properties:

* `apiKey` - API Key from Vonage API. If `applicationId` and `privateKey` are present, `apiKey` is optional.
* `apiSecret` - API Secret from Vonage API. If `applicationId` and `privateKey` are present, `apiSecret` is optional.
* `applicationId` - (optional) The Vonage API Application ID to be used when creating JWTs.
* `privateKey` - (optional) The Private Key to be used when creating JWTs. You can specify the key as any of the following:
    * A [Buffer](https://nodejs.org/api/buffer.html#buffer_class_method_buffer_from_string_encoding) containing the file contents.
    * A String containing the path to the key file on disk.
    * A String containing the key itself.

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: ../../LICENSE.txt

## Enumerations

### AlgorithmTypes

Enumeration of supported algorithm types for HMAC hashing.

#### Remarks

Ensure to select an algorithm that adheres to your security
requirements and is supported by the API endpoint you're interacting with.

#### Enumeration Members

##### md5hash

> **md5hash**: `"MD5HASH"`

Represents the MD5 hash algorithm

###### Source

[packages/auth/lib/enums/AlgroithmTypes.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/enums/AlgroithmTypes.ts#L10)

##### md5hmac

> **md5hmac**: `"MD5HMAC"`

Represents the HMAC-MD5 hash algorithm, which uses a secret key for hashing.

###### Source

[packages/auth/lib/enums/AlgroithmTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/enums/AlgroithmTypes.ts#L13)

##### sha1hmac

> **sha1hmac**: `"SHA1HMAC"`

Represents the HMAC-SHA1 hash algorithm, which uses a secret key for hashing.

###### Source

[packages/auth/lib/enums/AlgroithmTypes.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/enums/AlgroithmTypes.ts#L16)

##### sha256hmac

> **sha256hmac**: `"SHA256HMAC"`

Represents the HMAC-SHA256 hash algorithm, which uses a secret key for hashing.

###### Source

[packages/auth/lib/enums/AlgroithmTypes.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/enums/AlgroithmTypes.ts#L19)

##### sha512hmac

> **sha512hmac**: `"SHA512HMAC"`

Represents the HMAC-SHA512 hash algorithm, which uses a secret key for hashing.

###### Source

[packages/auth/lib/enums/AlgroithmTypes.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/enums/AlgroithmTypes.ts#L22)

## Classes

### Auth

Authentication class used for generating Authentication headers and query parameters.

#### Remarks

This client is only available as a standalone client. It cannot be
instantiated from the server-sdk package.

#### Example

Create a standard authentication object.

```ts
import { Auth } from '@vonage/auth';

const auth = new Auth({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET,
  applicationId: VONAGE_APPLICATION_ID,
  privateKey: VONAGE_APPLICATION_PRIVATE_KEY_PATH,
});
```

#### Implements

- [`AuthInterface`](README.md#authinterface)

#### Constructors

##### new Auth()

> **new Auth**(`opts`?): [`Auth`](README.md#auth)

###### Parameters

• **opts?**: [`AuthParams`](README.md#authparams)

###### Returns

[`Auth`](README.md#auth)

###### Source

[packages/auth/lib/auth.ts:79](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L79)

#### Properties

##### apiKey

> **apiKey**: `string`

The API key used to authenticate requests. It may be omitted if using JWT
or signature authentication. This value can be found in your Vonage
Developer Dashboard.

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`apiKey`](README.md#apikey-1)

###### Source

[packages/auth/lib/auth.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L49)

##### apiSecret

> **apiSecret**: `string`

The API secret used to authenticate requests. It may be omitted if using
JWT or signature authentication. This value can be found in your Vonage
Developer Dashboard.

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`apiSecret`](README.md#apisecret-1)

###### Source

[packages/auth/lib/auth.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L54)

##### applicationId?

> `optional` **applicationId**: `null` \| `string`

The application ID used in conjunction with the private key for JWT
authentication. It may be omitted if using API key/secret or signature
authentication. This value can be found in your Vonage Developer Dashboard.

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`applicationId`](README.md#applicationid-1)

###### Source

[packages/auth/lib/auth.ts:66](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L66)

##### jwtOptions

> **jwtOptions**: [`GeneratorOptions`](../Vonage%20JWT/README.md#generatoroptions)

Options for generating JWTs, including the JWT issuer (application ID)
and subject (user ID).

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`jwtOptions`](README.md#jwtoptions-1)

###### Source

[packages/auth/lib/auth.ts:77](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L77)

##### privateKey?

> `optional` **privateKey**: `null` \| `string`

The private key used for JWT authentication. It can be provided as a string
(read from a file) or as a Buffer (opened directly from a file). This key
is downloaded when you create an application in your Vonage Developer
Dashboard and may be omitted if using API key/secret or signature
authentication.

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`privateKey`](README.md#privatekey-1)

###### Source

[packages/auth/lib/auth.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L60)

##### signature?

> `optional` **signature**: `null` \| [`SignedHashParams`](README.md#signedhashparams)

An object containing parameters for signature authentication, including the
secret and algorithm. It may be omitted if using API key/secret or JWT
authentication.

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`signature`](README.md#signature-1)

###### Source

[packages/auth/lib/auth.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L72)

#### Methods

##### createBasicHeader()

> **createBasicHeader**(): `Promise`\<`string`\>

Generates a basic authentication header.

###### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated basic authentication header.

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`createBasicHeader`](README.md#createbasicheader-1)

###### Throws

- Thrown when the API key is missing.

###### Throws

- Thrown when the API secret is missing.

###### Throws

- Thrown when the API key is not a valid string.

###### Throws

- Thrown when the API secret is not a valid string.

###### Example

Generate a basic authentication headers

```ts
const basicAuthHeader = await auth.createBasicHeader();
```

###### Source

[packages/auth/lib/auth.ts:174](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L174)

##### createBearerHeader()

> **createBearerHeader**(): `Promise`\<`string`\>

Generates a bearer authentication header.

###### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated bearer authentication header.

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`createBearerHeader`](README.md#createbearerheader-1)

###### Example

Generate a bearer authentication headers

```ts
const bearerAuthHeader = await auth.createBearerHeader();
```

###### Source

[packages/auth/lib/auth.ts:209](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L209)

##### createSignatureHash()

> **createSignatureHash**\<`T`\>(`params`): `Promise`\<[`AuthSignedParams`](README.md#authsignedparams) & `T`\>

Generates a signature hash for authentication, merging it with
provided parameters.

###### Type parameters

• **T**

Type of the parameters to merge with.

###### Parameters

• **params**: [`AuthSignedParams`](README.md#authsignedparams) & `T`

Parameters to merge with the generated
    signature hash.

###### Returns

`Promise`\<[`AuthSignedParams`](README.md#authsignedparams) & `T`\>

- A promise that resolves
    with the merged signature hash and parameters.

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`createSignatureHash`](README.md#createsignaturehash-1)

###### Throws

- Thrown when the API key is missing.

###### Throws

- Thrown when the API key is not a valid string.

###### Throws

- Thrown when the signature algorithm is missing.

###### Throws

- Thrown when the API secret is missing.

###### Throws

- Thrown when the API secret is not a valid string.

###### Throws

- Thrown when an invalid signature algorithm is provided.

###### Example

Generate a signature hash

```ts
const signatureHash = await auth.createSignatureHash({
  to: '15555555555',
  from: '15555555556',
  text: 'Hello from Vonage SMS API',
  timestamp: '1516878400',
  sig: 'a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6',
});
```

###### Source

[packages/auth/lib/auth.ts:248](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L248)

##### getQueryParams()

> **getQueryParams**\<`T`\>(`params`?): `Promise`\<[`AuthQueryParams`](README.md#authqueryparams) & `T`\>

Generates query parameters for authentication, optionally merging with
provided parameters.

###### Type parameters

• **T**

###### Parameters

• **params?**: [`AuthQueryParams`](README.md#authqueryparams) & `T`

Additional parameters to merge with the
    generated authentication query parameters.

###### Returns

`Promise`\<[`AuthQueryParams`](README.md#authqueryparams) & `T`\>

- A promise that resolves
    with the merged authentication query parameters.

###### Implementation of

[`AuthInterface`](README.md#authinterface).[`getQueryParams`](README.md#getqueryparams-1)

###### Throws

- Thrown when the API key is missing.

###### Throws

- Thrown when the API secret is missing.

###### Throws

- Thrown when the API key is not a valid string.

###### Throws

- Thrown when the API secret is not a valid string.

###### Examples

Generate query parameters

```ts
const queryParams = await auth.getQueryParams();
```

Generate query parameters and merge with additional Parameters

```ts
const queryParams = await auth.getQueryParams({
  to: '15555555555',
  from: '15555555556',
  text: 'Hello from Vonage SMS API'
});
```

###### Source

[packages/auth/lib/auth.ts:130](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/auth.ts#L130)

***

### InvalidApiKeyError

Error class representing a specific error scenario where an API key is
provided but is not a valid string.

This error is thrown when an API request is made with an API key that
does not meet the expected format or type (string).

#### Extends

- `Error`

#### Constructors

##### new InvalidApiKeyError()

> **new InvalidApiKeyError**(): [`InvalidApiKeyError`](README.md#invalidapikeyerror)

###### Returns

[`InvalidApiKeyError`](README.md#invalidapikeyerror)

###### Overrides

`Error.constructor`

###### Source

[packages/auth/lib/errors/InvalidApiKeyError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/errors/InvalidApiKeyError.ts#L11)

#### Properties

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

***

### InvalidApiSecretError

Error class representing a specific error scenario where an API secret is
provided but is not a valid string.

This error is thrown when an API request is made with an API secret that
does not meet the expected format or type (string).

#### Extends

- `Error`

#### Constructors

##### new InvalidApiSecretError()

> **new InvalidApiSecretError**(): [`InvalidApiSecretError`](README.md#invalidapisecreterror)

###### Returns

[`InvalidApiSecretError`](README.md#invalidapisecreterror)

###### Overrides

`Error.constructor`

###### Source

[packages/auth/lib/errors/InvalidApiSecretError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/errors/InvalidApiSecretError.ts#L11)

#### Properties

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

***

### InvalidSignatureAlgorithmError

Error class representing a specific error scenario where an invalid
signature algorithm is provided.

This error is thrown when an API request is made with a signature
algorithm that is not supported or recognized.

#### Extends

- `Error`

#### Constructors

##### new InvalidSignatureAlgorithmError()

> **new InvalidSignatureAlgorithmError**(): [`InvalidSignatureAlgorithmError`](README.md#invalidsignaturealgorithmerror)

###### Returns

[`InvalidSignatureAlgorithmError`](README.md#invalidsignaturealgorithmerror)

###### Overrides

`Error.constructor`

###### Source

[packages/auth/lib/errors/InvalidSignatureAlgroithmError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/errors/InvalidSignatureAlgroithmError.ts#L11)

#### Properties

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

***

### MissingApiKeyError

Error class representing a specific error scenario where an API key is
missing in the request.

This error is thrown when an API request is made without providing the
necessary API key for authentication.

#### Extends

- `Error`

#### Constructors

##### new MissingApiKeyError()

> **new MissingApiKeyError**(): [`MissingApiKeyError`](README.md#missingapikeyerror)

###### Returns

[`MissingApiKeyError`](README.md#missingapikeyerror)

###### Overrides

`Error.constructor`

###### Source

[packages/auth/lib/errors/MissingApiKeyError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/errors/MissingApiKeyError.ts#L11)

#### Properties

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

***

### MissingApiSecretError

Error class representing a specific error scenario where an API secret is
missing in the request.

This error is thrown when an API request is made without providing the
necessary API secret for authentication.

#### Extends

- `Error`

#### Constructors

##### new MissingApiSecretError()

> **new MissingApiSecretError**(): [`MissingApiSecretError`](README.md#missingapisecreterror)

###### Returns

[`MissingApiSecretError`](README.md#missingapisecreterror)

###### Overrides

`Error.constructor`

###### Source

[packages/auth/lib/errors/MissingApiSecretError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/errors/MissingApiSecretError.ts#L11)

#### Properties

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

***

### MissingSignatureError

Error class representing a specific error scenario where a signature
algorithm is expected but missing in the request.

This error is thrown when an API request is made without providing the
necessary signature algorithm for authentication.

Users should select a value from the AlgorithmTypes enum.

#### Extends

- `Error`

#### Constructors

##### new MissingSignatureError()

> **new MissingSignatureError**(): [`MissingSignatureError`](README.md#missingsignatureerror)

###### Returns

[`MissingSignatureError`](README.md#missingsignatureerror)

###### Overrides

`Error.constructor`

###### Source

[packages/auth/lib/errors/MissingSignatureError.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/errors/MissingSignatureError.ts#L13)

#### Properties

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

## Interfaces

### AuthInterface

Interface defining the methods for handling various authentication
mechanisms and parameter generation.

#### Extends

- [`AuthParams`](README.md#authparams)

#### Properties

##### apiKey?

> `optional` **apiKey**: `null` \| `string`

The API key used to authenticate requests. It may be omitted if using JWT
or signature authentication. This value can be found in your Vonage
Developer Dashboard.

###### Inherited from

`AuthParams.apiKey`

###### Source

[packages/auth/lib/types/AuthParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/AuthParams.ts#L13)

##### apiSecret?

> `optional` **apiSecret**: `null` \| `string`

The API secret used to authenticate requests. It may be omitted if using
JWT or signature authentication. This value can be found in your Vonage
Developer Dashboard.

###### Inherited from

`AuthParams.apiSecret`

###### Source

[packages/auth/lib/types/AuthParams.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/AuthParams.ts#L20)

##### applicationId?

> `optional` **applicationId**: `null` \| `string`

The application ID used in conjunction with the private key for JWT
authentication. It may be omitted if using API key/secret or signature
authentication. This value can be found in your Vonage Developer Dashboard.

###### Inherited from

`AuthParams.applicationId`

###### Source

[packages/auth/lib/types/AuthParams.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/AuthParams.ts#L36)

##### jwtOptions?

> `optional` **jwtOptions**: [`GeneratorOptions`](../Vonage%20JWT/README.md#generatoroptions)

Options for generating JWTs, including the JWT issuer (application ID)
and subject (user ID).

###### Inherited from

`AuthParams.jwtOptions`

###### Source

[packages/auth/lib/types/AuthParams.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/AuthParams.ts#L49)

##### privateKey?

> `optional` **privateKey**: `null` \| `string` \| `Buffer`

The private key used for JWT authentication. It can be provided as a string
(read from a file) or as a Buffer (opened directly from a file). This key
is downloaded when you create an application in your Vonage Developer
Dashboard and may be omitted if using API key/secret or signature
authentication.

###### Inherited from

`AuthParams.privateKey`

###### Source

[packages/auth/lib/types/AuthParams.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/AuthParams.ts#L29)

##### signature?

> `optional` **signature**: `null` \| [`SignedHashParams`](README.md#signedhashparams)

An object containing parameters for signature authentication, including the
secret and algorithm. It may be omitted if using API key/secret or JWT
authentication.

###### Inherited from

`AuthParams.signature`

###### Source

[packages/auth/lib/types/AuthParams.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/AuthParams.ts#L43)

#### Methods

##### createBasicHeader()

> **createBasicHeader**(): `Promise`\<`string`\>

Asynchronously generates a basic authentication header.

###### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated basic authentication header.

###### Source

[packages/auth/lib/interfaces/AuthInterface.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/interfaces/AuthInterface.ts#L41)

##### createBearerHeader()

> **createBearerHeader**(): `Promise`\<`string`\>

Asynchronously generates a bearer authentication header.

###### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated bearer authentication header.

###### Source

[packages/auth/lib/interfaces/AuthInterface.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/interfaces/AuthInterface.ts#L49)

##### createSignatureHash()

> **createSignatureHash**\<`T`\>(`params`): `Promise`\<[`AuthSignedParams`](README.md#authsignedparams) & `T`\>

Asynchronously generates a signature hash for authentication,
merging it with provided parameters.

###### Type parameters

• **T**

Type of the parameters to merge with.

###### Parameters

• **params**: `T`

Parameters to merge with the generated
    signature hash.

###### Returns

`Promise`\<[`AuthSignedParams`](README.md#authsignedparams) & `T`\>

- A promise that resolves
    with the merged signature hash and parameters.

###### Source

[packages/auth/lib/interfaces/AuthInterface.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/interfaces/AuthInterface.ts#L33)

##### getQueryParams()

> **getQueryParams**\<`T`\>(`params`?): `Promise`\<[`AuthQueryParams`](README.md#authqueryparams) & `T`\>

Asynchronously generates query parameters for authentication,
optionally merging with provided parameters.

###### Type parameters

• **T**

Type of the additional parameters to merge with.

###### Parameters

• **params?**: `T`

Additional parameters to merge with the
    generated authentication query parameters.

###### Returns

`Promise`\<[`AuthQueryParams`](README.md#authqueryparams) & `T`\>

- A promise that resolves
    with the merged authentication query parameters.

###### Source

[packages/auth/lib/interfaces/AuthInterface.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/interfaces/AuthInterface.ts#L21)

## Type Aliases

### AuthParams

> **AuthParams**: `object`

Represents the authentication parameters required for API requests.

#### Type declaration

##### apiKey?

> `optional` **apiKey**: `string` \| `null`

The API key used to authenticate requests. It may be omitted if using JWT
or signature authentication. This value can be found in your Vonage
Developer Dashboard.

##### apiSecret?

> `optional` **apiSecret**: `string` \| `null`

The API secret used to authenticate requests. It may be omitted if using
JWT or signature authentication. This value can be found in your Vonage
Developer Dashboard.

##### applicationId?

> `optional` **applicationId**: `string` \| `null`

The application ID used in conjunction with the private key for JWT
authentication. It may be omitted if using API key/secret or signature
authentication. This value can be found in your Vonage Developer Dashboard.

##### jwtOptions?

> `optional` **jwtOptions**: [`GeneratorOptions`](../Vonage%20JWT/README.md#generatoroptions)

Options for generating JWTs, including the JWT issuer (application ID)
and subject (user ID).

##### privateKey?

> `optional` **privateKey**: `string` \| `Buffer` \| `null`

The private key used for JWT authentication. It can be provided as a string
(read from a file) or as a Buffer (opened directly from a file). This key
is downloaded when you create an application in your Vonage Developer
Dashboard and may be omitted if using API key/secret or signature
authentication.

##### signature?

> `optional` **signature**: [`SignedHashParams`](README.md#signedhashparams) \| `null`

An object containing parameters for signature authentication, including the
secret and algorithm. It may be omitted if using API key/secret or JWT
authentication.

#### Source

[packages/auth/lib/types/AuthParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/AuthParams.ts#L7)

***

### ~~AuthQueryParams~~

> **AuthQueryParams**: `object`

Represents the query parameters used for API request authentication.

#### Deprecated

This method of authentication, using API credentials in query
    parameters, is outdated and not recommended due to security concerns.
    Consider using more secure authentication methods, such as JWT or
    signature authentication.

#### Type declaration

##### ~~api\_key~~

> **api\_key**: `string`

The API key used to authenticate requests. This value can be found in your
Vonage Developer Dashboard.

##### ~~api\_secret~~

> **api\_secret**: `string`

The API secret used to authenticate requests. This value can also be found
in your Vonage Developer Dashboard.

#### Source

[packages/auth/lib/types/AuthQueryParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/AuthQueryParams.ts#L9)

***

### AuthSignedParams

> **AuthSignedParams**: `object`

Represents the parameters used for HMAC signature-based API request
authentication.

Note: Not all API endpoints support this method of authentication.
Please refer to the specific API documentation to determine if HMAC
signature authentication is supported.

For more information on signing requests, visit:
https://developer.vonage.com/en/getting-started/concepts/signing-messages

#### Type declaration

##### api\_key

> **api\_key**: `string`

The API key used to authenticate requests. This value can be found in
your Vonage Developer Dashboard.

##### sig?

> `optional` **sig**: `string`

The generated signature, used to verify the authenticity of the request.
It's typically generated by hashing the request parameters with a
secret key.

##### timestamp?

> `optional` **timestamp**: `string`

The UNIX timestamp when the request is made. Utilized to prevent replay
attacks by making each signature unique to a specific time window.

#### Source

[packages/auth/lib/types/AuthSignedParams.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/AuthSignedParams.ts#L12)

***

### SignedHashParams

> **SignedHashParams**: `object`

Represents the parameters required for generating a signed hash.

#### Type declaration

##### algorithm

> **algorithm**: [`AlgorithmTypes`](README.md#algorithmtypes)

Specifies the algorithm type used for signing the hash. Utilizes the
algorithm types defined in the `AlgorithmTypes` enum.

##### secret

> **secret**: `string`

The secret key used to sign the hash, ensuring the integrity and
authenticity of the message. It should be kept private and secure.

#### Source

[packages/auth/lib/types/SignedHashParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/auth/lib/types/SignedHashParams.ts#L7)
