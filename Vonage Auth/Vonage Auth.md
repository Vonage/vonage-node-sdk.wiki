[**Vonage Auth**](index.md)

***

[Documentation](./HOME) / Vonage Auth

# Vonage Auth

## Enumerations

### AlgorithmTypes

Defined in: [packages/auth/lib/enums/AlgroithmTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/enums/AlgroithmTypes.ts#L8)

Enumeration of supported algorithm types for HMAC hashing.

#### Remarks

Ensure to select an algorithm that adheres to your security
requirements and is supported by the API endpoint you're interacting with.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="md5hash"></a> `md5hash` | `"MD5HASH"` | Represents the MD5 hash algorithm | [packages/auth/lib/enums/AlgroithmTypes.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/enums/AlgroithmTypes.ts#L10) |
| <a id="md5hmac"></a> `md5hmac` | `"MD5HMAC"` | Represents the HMAC-MD5 hash algorithm, which uses a secret key for hashing. | [packages/auth/lib/enums/AlgroithmTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/enums/AlgroithmTypes.ts#L13) |
| <a id="sha1hmac"></a> `sha1hmac` | `"SHA1HMAC"` | Represents the HMAC-SHA1 hash algorithm, which uses a secret key for hashing. | [packages/auth/lib/enums/AlgroithmTypes.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/enums/AlgroithmTypes.ts#L16) |
| <a id="sha256hmac"></a> `sha256hmac` | `"SHA256HMAC"` | Represents the HMAC-SHA256 hash algorithm, which uses a secret key for hashing. | [packages/auth/lib/enums/AlgroithmTypes.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/enums/AlgroithmTypes.ts#L19) |
| <a id="sha512hmac"></a> `sha512hmac` | `"SHA512HMAC"` | Represents the HMAC-SHA512 hash algorithm, which uses a secret key for hashing. | [packages/auth/lib/enums/AlgroithmTypes.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/enums/AlgroithmTypes.ts#L22) |

## Classes

### Auth

Defined in: [packages/auth/lib/auth.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L45)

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

- [`AuthInterface`](./Vonage-Auth.md)

#### Constructors

##### new Auth()

```ts
new Auth(opts?): Auth
```

Defined in: [packages/auth/lib/auth.ts:79](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L79)

###### Parameters

###### opts?

[`AuthParams`](./Vonage-Auth.md)

###### Returns

[`Auth`](./Vonage-Auth.md)

#### Properties

##### apiKey

```ts
apiKey: string;
```

Defined in: [packages/auth/lib/auth.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L49)

The API key used to authenticate requests. It may be omitted if using JWT
or signature authentication. This value can be found in your Vonage
Developer Dashboard.

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

##### apiSecret

```ts
apiSecret: string;
```

Defined in: [packages/auth/lib/auth.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L54)

The API secret used to authenticate requests. It may be omitted if using
JWT or signature authentication. This value can be found in your Vonage
Developer Dashboard.

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

##### applicationId?

```ts
optional applicationId: null | string;
```

Defined in: [packages/auth/lib/auth.ts:66](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L66)

The application ID used in conjunction with the private key for JWT
authentication. It may be omitted if using API key/secret or signature
authentication. This value can be found in your Vonage Developer Dashboard.

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

##### jwtOptions

```ts
jwtOptions: GeneratorOptions;
```

Defined in: [packages/auth/lib/auth.ts:77](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L77)

Options for generating JWTs, including the JWT issuer (application ID)
and subject (user ID).

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

##### privateKey?

```ts
optional privateKey: null | string;
```

Defined in: [packages/auth/lib/auth.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L60)

The private key used for JWT authentication. It can be provided as a string
(read from a file) or as a Buffer (opened directly from a file). This key
is downloaded when you create an application in your Vonage Developer
Dashboard and may be omitted if using API key/secret or signature
authentication.

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

##### signature?

```ts
optional signature: null | SignedHashParams;
```

Defined in: [packages/auth/lib/auth.ts:72](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L72)

An object containing parameters for signature authentication, including the
secret and algorithm. It may be omitted if using API key/secret or JWT
authentication.

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

#### Methods

##### createBasicHeader()

```ts
createBasicHeader(): Promise<string>
```

Defined in: [packages/auth/lib/auth.ts:174](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L174)

Generates a basic authentication header.

###### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated basic authentication header.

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

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

##### createBearerHeader()

```ts
createBearerHeader(): Promise<string>
```

Defined in: [packages/auth/lib/auth.ts:209](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L209)

Generates a bearer authentication header.

###### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated bearer authentication header.

###### Example

Generate a bearer authentication headers

```ts
const bearerAuthHeader = await auth.createBearerHeader();
```

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

##### createSignatureHash()

```ts
createSignatureHash<T>(params): Promise<AuthSignedParams & T>
```

Defined in: [packages/auth/lib/auth.ts:248](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L248)

Generates a signature hash for authentication, merging it with
provided parameters.

###### Type Parameters

• **T**

Type of the parameters to merge with.

###### Parameters

###### params

[`AuthSignedParams`](./Vonage-Auth.md) & `T`

Parameters to merge with the generated
    signature hash.

###### Returns

`Promise`\<[`AuthSignedParams`](./Vonage-Auth.md) & `T`\>

- A promise that resolves
    with the merged signature hash and parameters.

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

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

##### getQueryParams()

```ts
getQueryParams<T>(params?): Promise<AuthQueryParams & T>
```

Defined in: [packages/auth/lib/auth.ts:130](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/auth.ts#L130)

Generates query parameters for authentication, optionally merging with
provided parameters.

###### Type Parameters

• **T**

###### Parameters

###### params?

[`AuthQueryParams`](./Vonage-Auth.md) & `T`

Additional parameters to merge with the
    generated authentication query parameters.

###### Returns

`Promise`\<[`AuthQueryParams`](./Vonage-Auth.md) & `T`\>

- A promise that resolves
    with the merged authentication query parameters.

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

###### Implementation of

[`AuthInterface`](./Vonage-Auth.md)

***

### InvalidApiKeyError

Defined in: [packages/auth/lib/errors/InvalidApiKeyError.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/InvalidApiKeyError.ts#L10)

Error class representing a specific error scenario where an API key is
provided but is not a valid string.

This error is thrown when an API request is made with an API key that
does not meet the expected format or type (string).

#### Extends

- `Error`

#### Constructors

##### new InvalidApiKeyError()

```ts
new InvalidApiKeyError(): InvalidApiKeyError
```

Defined in: [packages/auth/lib/errors/InvalidApiKeyError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/InvalidApiKeyError.ts#L11)

###### Returns

[`InvalidApiKeyError`](./Vonage-Auth.md)

###### Overrides

```ts
Error.constructor
```

#### Properties

##### cause?

```ts
optional cause: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

###### Inherited from

```ts
Error.cause
```

##### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

###### Inherited from

```ts
Error.message
```

##### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

###### Inherited from

```ts
Error.name
```

##### stack?

```ts
optional stack: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

###### Inherited from

```ts
Error.stack
```

##### prepareStackTrace()?

```ts
static optional prepareStackTrace: (err, stackTraces) => any;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:98

Optional override for formatting stack traces

###### Parameters

###### err

`Error`

###### stackTraces

`CallSite`[]

###### Returns

`any`

###### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

###### Inherited from

```ts
Error.prepareStackTrace
```

##### stackTraceLimit

```ts
static stackTraceLimit: number;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:100

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:91

Create .stack property on a target object

###### Parameters

###### targetObject

`object`

###### constructorOpt?

`Function`

###### Returns

`void`

###### Inherited from

```ts
Error.captureStackTrace
```

***

### InvalidApiSecretError

Defined in: [packages/auth/lib/errors/InvalidApiSecretError.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/InvalidApiSecretError.ts#L10)

Error class representing a specific error scenario where an API secret is
provided but is not a valid string.

This error is thrown when an API request is made with an API secret that
does not meet the expected format or type (string).

#### Extends

- `Error`

#### Constructors

##### new InvalidApiSecretError()

```ts
new InvalidApiSecretError(): InvalidApiSecretError
```

Defined in: [packages/auth/lib/errors/InvalidApiSecretError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/InvalidApiSecretError.ts#L11)

###### Returns

[`InvalidApiSecretError`](./Vonage-Auth.md)

###### Overrides

```ts
Error.constructor
```

#### Properties

##### cause?

```ts
optional cause: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

###### Inherited from

```ts
Error.cause
```

##### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

###### Inherited from

```ts
Error.message
```

##### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

###### Inherited from

```ts
Error.name
```

##### stack?

```ts
optional stack: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

###### Inherited from

```ts
Error.stack
```

##### prepareStackTrace()?

```ts
static optional prepareStackTrace: (err, stackTraces) => any;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:98

Optional override for formatting stack traces

###### Parameters

###### err

`Error`

###### stackTraces

`CallSite`[]

###### Returns

`any`

###### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

###### Inherited from

```ts
Error.prepareStackTrace
```

##### stackTraceLimit

```ts
static stackTraceLimit: number;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:100

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:91

Create .stack property on a target object

###### Parameters

###### targetObject

`object`

###### constructorOpt?

`Function`

###### Returns

`void`

###### Inherited from

```ts
Error.captureStackTrace
```

***

### InvalidSignatureAlgorithmError

Defined in: [packages/auth/lib/errors/InvalidSignatureAlgroithmError.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/InvalidSignatureAlgroithmError.ts#L10)

Error class representing a specific error scenario where an invalid
signature algorithm is provided.

This error is thrown when an API request is made with a signature
algorithm that is not supported or recognized.

#### Extends

- `Error`

#### Constructors

##### new InvalidSignatureAlgorithmError()

```ts
new InvalidSignatureAlgorithmError(): InvalidSignatureAlgorithmError
```

Defined in: [packages/auth/lib/errors/InvalidSignatureAlgroithmError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/InvalidSignatureAlgroithmError.ts#L11)

###### Returns

[`InvalidSignatureAlgorithmError`](./Vonage-Auth.md)

###### Overrides

```ts
Error.constructor
```

#### Properties

##### cause?

```ts
optional cause: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

###### Inherited from

```ts
Error.cause
```

##### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

###### Inherited from

```ts
Error.message
```

##### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

###### Inherited from

```ts
Error.name
```

##### stack?

```ts
optional stack: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

###### Inherited from

```ts
Error.stack
```

##### prepareStackTrace()?

```ts
static optional prepareStackTrace: (err, stackTraces) => any;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:98

Optional override for formatting stack traces

###### Parameters

###### err

`Error`

###### stackTraces

`CallSite`[]

###### Returns

`any`

###### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

###### Inherited from

```ts
Error.prepareStackTrace
```

##### stackTraceLimit

```ts
static stackTraceLimit: number;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:100

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:91

Create .stack property on a target object

###### Parameters

###### targetObject

`object`

###### constructorOpt?

`Function`

###### Returns

`void`

###### Inherited from

```ts
Error.captureStackTrace
```

***

### MissingApiKeyError

Defined in: [packages/auth/lib/errors/MissingApiKeyError.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/MissingApiKeyError.ts#L10)

Error class representing a specific error scenario where an API key is
missing in the request.

This error is thrown when an API request is made without providing the
necessary API key for authentication.

#### Extends

- `Error`

#### Constructors

##### new MissingApiKeyError()

```ts
new MissingApiKeyError(): MissingApiKeyError
```

Defined in: [packages/auth/lib/errors/MissingApiKeyError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/MissingApiKeyError.ts#L11)

###### Returns

[`MissingApiKeyError`](./Vonage-Auth.md)

###### Overrides

```ts
Error.constructor
```

#### Properties

##### cause?

```ts
optional cause: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

###### Inherited from

```ts
Error.cause
```

##### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

###### Inherited from

```ts
Error.message
```

##### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

###### Inherited from

```ts
Error.name
```

##### stack?

```ts
optional stack: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

###### Inherited from

```ts
Error.stack
```

##### prepareStackTrace()?

```ts
static optional prepareStackTrace: (err, stackTraces) => any;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:98

Optional override for formatting stack traces

###### Parameters

###### err

`Error`

###### stackTraces

`CallSite`[]

###### Returns

`any`

###### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

###### Inherited from

```ts
Error.prepareStackTrace
```

##### stackTraceLimit

```ts
static stackTraceLimit: number;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:100

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:91

Create .stack property on a target object

###### Parameters

###### targetObject

`object`

###### constructorOpt?

`Function`

###### Returns

`void`

###### Inherited from

```ts
Error.captureStackTrace
```

***

### MissingApiSecretError

Defined in: [packages/auth/lib/errors/MissingApiSecretError.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/MissingApiSecretError.ts#L10)

Error class representing a specific error scenario where an API secret is
missing in the request.

This error is thrown when an API request is made without providing the
necessary API secret for authentication.

#### Extends

- `Error`

#### Constructors

##### new MissingApiSecretError()

```ts
new MissingApiSecretError(): MissingApiSecretError
```

Defined in: [packages/auth/lib/errors/MissingApiSecretError.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/MissingApiSecretError.ts#L11)

###### Returns

[`MissingApiSecretError`](./Vonage-Auth.md)

###### Overrides

```ts
Error.constructor
```

#### Properties

##### cause?

```ts
optional cause: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

###### Inherited from

```ts
Error.cause
```

##### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

###### Inherited from

```ts
Error.message
```

##### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

###### Inherited from

```ts
Error.name
```

##### stack?

```ts
optional stack: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

###### Inherited from

```ts
Error.stack
```

##### prepareStackTrace()?

```ts
static optional prepareStackTrace: (err, stackTraces) => any;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:98

Optional override for formatting stack traces

###### Parameters

###### err

`Error`

###### stackTraces

`CallSite`[]

###### Returns

`any`

###### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

###### Inherited from

```ts
Error.prepareStackTrace
```

##### stackTraceLimit

```ts
static stackTraceLimit: number;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:100

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:91

Create .stack property on a target object

###### Parameters

###### targetObject

`object`

###### constructorOpt?

`Function`

###### Returns

`void`

###### Inherited from

```ts
Error.captureStackTrace
```

***

### MissingSignatureError

Defined in: [packages/auth/lib/errors/MissingSignatureError.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/MissingSignatureError.ts#L12)

Error class representing a specific error scenario where a signature
algorithm is expected but missing in the request.

This error is thrown when an API request is made without providing the
necessary signature algorithm for authentication.

Users should select a value from the AlgorithmTypes enum.

#### Extends

- `Error`

#### Constructors

##### new MissingSignatureError()

```ts
new MissingSignatureError(): MissingSignatureError
```

Defined in: [packages/auth/lib/errors/MissingSignatureError.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/errors/MissingSignatureError.ts#L13)

###### Returns

[`MissingSignatureError`](./Vonage-Auth.md)

###### Overrides

```ts
Error.constructor
```

#### Properties

##### cause?

```ts
optional cause: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

###### Inherited from

```ts
Error.cause
```

##### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

###### Inherited from

```ts
Error.message
```

##### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

###### Inherited from

```ts
Error.name
```

##### stack?

```ts
optional stack: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

###### Inherited from

```ts
Error.stack
```

##### prepareStackTrace()?

```ts
static optional prepareStackTrace: (err, stackTraces) => any;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:98

Optional override for formatting stack traces

###### Parameters

###### err

`Error`

###### stackTraces

`CallSite`[]

###### Returns

`any`

###### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

###### Inherited from

```ts
Error.prepareStackTrace
```

##### stackTraceLimit

```ts
static stackTraceLimit: number;
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:100

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: packages/auth/node\_modules/@types/node/globals.d.ts:91

Create .stack property on a target object

###### Parameters

###### targetObject

`object`

###### constructorOpt?

`Function`

###### Returns

`void`

###### Inherited from

```ts
Error.captureStackTrace
```

## Interfaces

### AuthInterface

Defined in: [packages/auth/lib/interfaces/AuthInterface.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/interfaces/AuthInterface.ts#L10)

Interface defining the methods for handling various authentication
mechanisms and parameter generation.

#### Extends

- [`AuthParams`](./Vonage-Auth.md)

#### Properties

##### apiKey?

```ts
optional apiKey: null | string;
```

Defined in: [packages/auth/lib/types/AuthParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/AuthParams.ts#L13)

The API key used to authenticate requests. It may be omitted if using JWT
or signature authentication. This value can be found in your Vonage
Developer Dashboard.

###### Inherited from

```ts
AuthParams.apiKey
```

##### apiSecret?

```ts
optional apiSecret: null | string;
```

Defined in: [packages/auth/lib/types/AuthParams.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/AuthParams.ts#L20)

The API secret used to authenticate requests. It may be omitted if using
JWT or signature authentication. This value can be found in your Vonage
Developer Dashboard.

###### Inherited from

```ts
AuthParams.apiSecret
```

##### applicationId?

```ts
optional applicationId: null | string;
```

Defined in: [packages/auth/lib/types/AuthParams.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/AuthParams.ts#L36)

The application ID used in conjunction with the private key for JWT
authentication. It may be omitted if using API key/secret or signature
authentication. This value can be found in your Vonage Developer Dashboard.

###### Inherited from

```ts
AuthParams.applicationId
```

##### jwtOptions?

```ts
optional jwtOptions: GeneratorOptions;
```

Defined in: [packages/auth/lib/types/AuthParams.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/AuthParams.ts#L49)

Options for generating JWTs, including the JWT issuer (application ID)
and subject (user ID).

###### Inherited from

```ts
AuthParams.jwtOptions
```

##### privateKey?

```ts
optional privateKey: null | string | Buffer;
```

Defined in: [packages/auth/lib/types/AuthParams.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/AuthParams.ts#L29)

The private key used for JWT authentication. It can be provided as a string
(read from a file) or as a Buffer (opened directly from a file). This key
is downloaded when you create an application in your Vonage Developer
Dashboard and may be omitted if using API key/secret or signature
authentication.

###### Inherited from

```ts
AuthParams.privateKey
```

##### signature?

```ts
optional signature: null | SignedHashParams;
```

Defined in: [packages/auth/lib/types/AuthParams.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/AuthParams.ts#L43)

An object containing parameters for signature authentication, including the
secret and algorithm. It may be omitted if using API key/secret or JWT
authentication.

###### Inherited from

```ts
AuthParams.signature
```

#### Methods

##### createBasicHeader()

```ts
createBasicHeader(): Promise<string>
```

Defined in: [packages/auth/lib/interfaces/AuthInterface.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/interfaces/AuthInterface.ts#L41)

Asynchronously generates a basic authentication header.

###### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated basic authentication header.

##### createBearerHeader()

```ts
createBearerHeader(): Promise<string>
```

Defined in: [packages/auth/lib/interfaces/AuthInterface.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/interfaces/AuthInterface.ts#L49)

Asynchronously generates a bearer authentication header.

###### Returns

`Promise`\<`string`\>

- A promise that resolves with the
    generated bearer authentication header.

##### createSignatureHash()

```ts
createSignatureHash<T>(params): Promise<AuthSignedParams & T>
```

Defined in: [packages/auth/lib/interfaces/AuthInterface.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/interfaces/AuthInterface.ts#L33)

Asynchronously generates a signature hash for authentication,
merging it with provided parameters.

###### Type Parameters

• **T**

Type of the parameters to merge with.

###### Parameters

###### params

`T`

Parameters to merge with the generated
    signature hash.

###### Returns

`Promise`\<[`AuthSignedParams`](./Vonage-Auth.md) & `T`\>

- A promise that resolves
    with the merged signature hash and parameters.

##### getQueryParams()

```ts
getQueryParams<T>(params?): Promise<AuthQueryParams & T>
```

Defined in: [packages/auth/lib/interfaces/AuthInterface.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/interfaces/AuthInterface.ts#L21)

Asynchronously generates query parameters for authentication,
optionally merging with provided parameters.

###### Type Parameters

• **T**

Type of the additional parameters to merge with.

###### Parameters

###### params?

`T`

Additional parameters to merge with the
    generated authentication query parameters.

###### Returns

`Promise`\<[`AuthQueryParams`](./Vonage-Auth.md) & `T`\>

- A promise that resolves
    with the merged authentication query parameters.

## Type Aliases

### AuthParams

```ts
type AuthParams = object;
```

Defined in: [packages/auth/lib/types/AuthParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/AuthParams.ts#L7)

Represents the authentication parameters required for API requests.

#### Type declaration

##### apiKey?

```ts
optional apiKey: string | null;
```

The API key used to authenticate requests. It may be omitted if using JWT
or signature authentication. This value can be found in your Vonage
Developer Dashboard.

##### apiSecret?

```ts
optional apiSecret: string | null;
```

The API secret used to authenticate requests. It may be omitted if using
JWT or signature authentication. This value can be found in your Vonage
Developer Dashboard.

##### applicationId?

```ts
optional applicationId: string | null;
```

The application ID used in conjunction with the private key for JWT
authentication. It may be omitted if using API key/secret or signature
authentication. This value can be found in your Vonage Developer Dashboard.

##### jwtOptions?

```ts
optional jwtOptions: GeneratorOptions;
```

Options for generating JWTs, including the JWT issuer (application ID)
and subject (user ID).

##### privateKey?

```ts
optional privateKey: string | Buffer | null;
```

The private key used for JWT authentication. It can be provided as a string
(read from a file) or as a Buffer (opened directly from a file). This key
is downloaded when you create an application in your Vonage Developer
Dashboard and may be omitted if using API key/secret or signature
authentication.

##### signature?

```ts
optional signature: SignedHashParams | null;
```

An object containing parameters for signature authentication, including the
secret and algorithm. It may be omitted if using API key/secret or JWT
authentication.

***

### ~~AuthQueryParams~~

```ts
type AuthQueryParams = object;
```

Defined in: [packages/auth/lib/types/AuthQueryParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/AuthQueryParams.ts#L9)

Represents the query parameters used for API request authentication.

#### Type declaration

##### ~~api\_key~~

```ts
api_key: string;
```

The API key used to authenticate requests. This value can be found in your
Vonage Developer Dashboard.

##### ~~api\_secret~~

```ts
api_secret: string;
```

The API secret used to authenticate requests. This value can also be found
in your Vonage Developer Dashboard.

#### Deprecated

This method of authentication, using API credentials in query
    parameters, is outdated and not recommended due to security concerns.
    Consider using more secure authentication methods, such as JWT or
    signature authentication.

***

### AuthSignedParams

```ts
type AuthSignedParams = object;
```

Defined in: [packages/auth/lib/types/AuthSignedParams.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/AuthSignedParams.ts#L12)

Represents the parameters used for HMAC signature-based API request
authentication.

Note: Not all API endpoints support this method of authentication.
Please refer to the specific API documentation to determine if HMAC
signature authentication is supported.

For more information on signing requests, visit:
https://developer.vonage.com/en/getting-started/concepts/signing-messages

#### Type declaration

##### api\_key

```ts
api_key: string;
```

The API key used to authenticate requests. This value can be found in
your Vonage Developer Dashboard.

##### sig?

```ts
optional sig: string;
```

The generated signature, used to verify the authenticity of the request.
It's typically generated by hashing the request parameters with a
secret key.

##### timestamp?

```ts
optional timestamp: string;
```

The UNIX timestamp when the request is made. Utilized to prevent replay
attacks by making each signature unique to a specific time window.

***

### SignedHashParams

```ts
type SignedHashParams = object;
```

Defined in: [packages/auth/lib/types/SignedHashParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/auth/lib/types/SignedHashParams.ts#L7)

Represents the parameters required for generating a signed hash.

#### Type declaration

##### algorithm

```ts
algorithm: AlgorithmTypes;
```

Specifies the algorithm type used for signing the hash. Utilizes the
algorithm types defined in the `AlgorithmTypes` enum.

##### secret

```ts
secret: string;
```

The secret key used to sign the hash, ensuring the integrity and
authenticity of the message. It should be kept private and secure.
