[**Vonage Network Auth**](index.md)

***

[Documentation](./HOME) / Vonage Network Auth

# Vonage Network Auth

## Enumerations

### Purpose

Defined in: [packages/network-client/lib/enums/purpose.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/enums/purpose.ts#L4)

Netowrk API purposes for generating the scope

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="fraud_prevention_and_detection"></a> `FRAUD_PREVENTION_AND_DETECTION` | `"FraudPreventionAndDetection"` | Purpose for Fraud Prevention and Detection | [packages/network-client/lib/enums/purpose.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/enums/purpose.ts#L8) |

***

### Scope

Defined in: [packages/network-client/lib/enums/scope.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/enums/scope.ts#L4)

Scopes for the API

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="check_sim_swap"></a> `CHECK_SIM_SWAP` | `"check-sim-swap"` | Check for SIM Swap | [packages/network-client/lib/enums/scope.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/enums/scope.ts#L8) |
| <a id="number_verification_verify_read"></a> `NUMBER_VERIFICATION_VERIFY_READ` | `"number-verification-verify-read"` | Number Verification | [packages/network-client/lib/enums/scope.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/enums/scope.ts#L13) |

## Classes

### InvalidPurposeError

Defined in: [packages/network-client/lib/errors/invalidPurposeError.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/errors/invalidPurposeError.ts#L4)

Error thrown when purpose is invalid

#### Extends

- `Error`

#### Constructors

##### new InvalidPurposeError()

```ts
new InvalidPurposeError(): InvalidPurposeError
```

Defined in: [packages/network-client/lib/errors/invalidPurposeError.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/errors/invalidPurposeError.ts#L5)

###### Returns

[`InvalidPurposeError`](./Vonage-Network-Auth.md)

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

Defined in: node\_modules/@types/node/globals.d.ts:143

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

Defined in: node\_modules/@types/node/globals.d.ts:145

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: node\_modules/@types/node/globals.d.ts:136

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

### InvalidScopeError

Defined in: [packages/network-client/lib/errors/invalidScopeError.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/errors/invalidScopeError.ts#L4)

Error thrown when scope is invalid

#### Extends

- `Error`

#### Constructors

##### new InvalidScopeError()

```ts
new InvalidScopeError(): InvalidScopeError
```

Defined in: [packages/network-client/lib/errors/invalidScopeError.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/errors/invalidScopeError.ts#L5)

###### Returns

[`InvalidScopeError`](./Vonage-Network-Auth.md)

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

Defined in: node\_modules/@types/node/globals.d.ts:143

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

Defined in: node\_modules/@types/node/globals.d.ts:145

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: node\_modules/@types/node/globals.d.ts:136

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

### MissingPurposeError

Defined in: [packages/network-client/lib/errors/missingPurposeError.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/errors/missingPurposeError.ts#L4)

Error thrown when purpose is invalid

#### Extends

- `Error`

#### Constructors

##### new MissingPurposeError()

```ts
new MissingPurposeError(): MissingPurposeError
```

Defined in: [packages/network-client/lib/errors/missingPurposeError.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/errors/missingPurposeError.ts#L5)

###### Returns

[`MissingPurposeError`](./Vonage-Network-Auth.md)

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

Defined in: node\_modules/@types/node/globals.d.ts:143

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

Defined in: node\_modules/@types/node/globals.d.ts:145

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: node\_modules/@types/node/globals.d.ts:136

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

### MissingScopeError

Defined in: [packages/network-client/lib/errors/missingScopeError.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/errors/missingScopeError.ts#L4)

Error thrown when no scope is set for a request.

#### Extends

- `Error`

#### Constructors

##### new MissingScopeError()

```ts
new MissingScopeError(): MissingScopeError
```

Defined in: [packages/network-client/lib/errors/missingScopeError.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/errors/missingScopeError.ts#L5)

###### Returns

[`MissingScopeError`](./Vonage-Network-Auth.md)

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

Defined in: node\_modules/@types/node/globals.d.ts:143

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

Defined in: node\_modules/@types/node/globals.d.ts:145

###### Inherited from

```ts
Error.stackTraceLimit
```

#### Methods

##### captureStackTrace()

```ts
static captureStackTrace(targetObject, constructorOpt?): void
```

Defined in: node\_modules/@types/node/globals.d.ts:136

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

### NetworkClient

Defined in: [packages/network-client/lib/networkClient.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L26)

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Extended by

- [`NumberVerificationClient`](./Vonage%20Network%20Number%20Verification#numberverificationclient)
- [`SIMSwap`](./Vonage%20Network%20SIM%20Swap#simswap)

#### Constructors

##### new NetworkClient()

```ts
new NetworkClient(auth, config?): NetworkClient
```

Defined in: [packages/network-client/lib/networkClient.ts:62](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L62)

###### Parameters

###### auth

[`NetworkAuthParameters`](./Vonage-Network-Auth.md)

###### config?

[`NetworkConfigParameters`](./Vonage-Network-Auth.md)

###### Returns

[`NetworkClient`](./Vonage-Network-Auth.md)

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

#### Properties

##### \_msisdn

```ts
protected _msisdn: string;
```

Defined in: [packages/network-client/lib/networkClient.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L45)

The msisdn that will be used for API calls

##### \_purpose?

```ts
protected optional _purpose: FRAUD_PREVENTION_AND_DETECTION;
```

Defined in: [packages/network-client/lib/networkClient.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L50)

The purpose for the scope

##### \_scope?

```ts
protected optional _scope: Scope;
```

Defined in: [packages/network-client/lib/networkClient.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L55)

The scope for the token

##### accessToken?

```ts
protected optional accessToken: string;
```

Defined in: [packages/network-client/lib/networkClient.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L35)

The current token

##### auth

```ts
protected auth: AuthInterface;
```

Defined in: packages/server-client/dist/lib/client.d.ts:24

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

##### authType?

```ts
protected optional authType: AuthenticationType;
```

Defined in: packages/server-client/dist/lib/client.d.ts:20

The type of authentication used for the client's requests.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

##### config

```ts
protected config: NetworkConfigParameters;
```

Defined in: [packages/network-client/lib/networkClient.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L60)

Configuration settings for the client, including default hosts for various services and other request settings.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

##### expires

```ts
protected expires: number = 0;
```

Defined in: [packages/network-client/lib/networkClient.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L40)

Timestamp until the token expires

##### gettingToken

```ts
protected gettingToken: boolean = false;
```

Defined in: [packages/network-client/lib/networkClient.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L30)

Flags if we are currently getting a token

##### transformers

```ts
static transformers: object;
```

Defined in: packages/server-client/dist/lib/client.d.ts:11

Static property containing utility transformers.

###### camelCaseObjectKeys

```ts
camelCaseObjectKeys: PartialTransformFunction;
```

###### kebabCaseObjectKeys

```ts
kebabCaseObjectKeys: PartialTransformFunction;
```

###### omit()

```ts
omit: (keys, obj) => TransformedObject;
```

###### Parameters

###### keys

`string`[]

###### obj

[`ObjectToTransform`](./Vonage%20Server%20Client#objecttotransform)

###### Returns

[`TransformedObject`](./Vonage%20Server%20Client#transformedobject)

###### snakeCaseObjectKeys

```ts
snakeCaseObjectKeys: PartialTransformFunction;
```

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client#transformers)

#### Accessors

##### msisdn

###### Get Signature

```ts
get msisdn(): string
```

Defined in: [packages/network-client/lib/networkClient.ts:81](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L81)

Get the msisdn

###### Throws

If the msisdn is not set

###### Returns

`string`

The msisdn

##### purpose

###### Get Signature

```ts
get purpose(): FRAUD_PREVENTION_AND_DETECTION
```

Defined in: [packages/network-client/lib/networkClient.ts:96](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L96)

Get the purpose

###### Throws

If the purpose is not set

###### Throws

If the purpose is not valid

###### Returns

[`FRAUD_PREVENTION_AND_DETECTION`](./Vonage-Network-Auth.md)

The purpose

###### Set Signature

```ts
set purpose(value): void
```

Defined in: [packages/network-client/lib/networkClient.ts:112](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L112)

Set the purpose

###### Parameters

###### value

[`FRAUD_PREVENTION_AND_DETECTION`](./Vonage-Network-Auth.md)

The purpose

###### Returns

`void`

##### scope

###### Get Signature

```ts
get scope(): Scope
```

Defined in: [packages/network-client/lib/networkClient.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L123)

Get the scope

###### Throws

If the scope is not set

###### Throws

If the scope is not valid

###### Returns

[`Scope`](./Vonage-Network-Auth.md)

The scope

###### Set Signature

```ts
set scope(value): void
```

Defined in: [packages/network-client/lib/networkClient.ts:142](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L142)

Set the scope

###### Throws

If the scope is not valid

###### Throws

If the scope is not set

###### Parameters

###### value

[`Scope`](./Vonage-Network-Auth.md)

The scope

###### Returns

`void`

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Defined in: [packages/network-client/lib/networkClient.ts:154](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L154)

Add authentication to the auth

This will make the calls to get a network token if required.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request to add authentication to

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

The request with authentication added

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client#addauthenticationtorequest)

##### addBasicAuthToRequest()

```ts
protected addBasicAuthToRequest(request): Promise<VetchOptions>
```

Defined in: packages/server-client/dist/lib/client.d.ts:71

Adds basic authentication headers to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addBasicAuthToRequest`](../Vonage%20Server%20Client#addbasicauthtorequest)

##### addJWTToRequest()

```ts
protected addJWTToRequest(request): Promise<VetchOptions>
```

Defined in: packages/server-client/dist/lib/client.d.ts:64

Adds a JWT to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addJWTToRequest`](../Vonage%20Server%20Client#addjwttorequest)

##### addQueryKeySecretToRequest()

```ts
protected addQueryKeySecretToRequest(request): Promise<VetchOptions>
```

Defined in: packages/server-client/dist/lib/client.d.ts:57

Adds API key and secret to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequest`](../Vonage%20Server%20Client#addquerykeysecrettorequest)

##### addQueryKeySecretToRequestBody()

```ts
protected addQueryKeySecretToRequestBody(request): Promise<VetchOptions>
```

Defined in: packages/server-client/dist/lib/client.d.ts:50

Adds API key and secret to the request body.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequestBody`](../Vonage%20Server%20Client#addquerykeysecrettorequestbody)

##### buildOIDCURL()

```ts
buildOIDCURL(state): string
```

Defined in: [packages/network-client/lib/networkClient.ts:191](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L191)

Build the URL for the OIDC flow

###### Parameters

###### state

`string` = `''`

The state to use

###### Returns

`string`

The URL for the OIDC flow

##### exchangeCodeForToken()

```ts
exchangeCodeForToken(code): Promise<NetworkTokenResponse>
```

Defined in: [packages/network-client/lib/networkClient.ts:224](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L224)

Exchange the code for a network token

###### Parameters

###### code

`string`

The code to exchange

###### Returns

`Promise`\<[`NetworkTokenResponse`](./Vonage-Network-Auth.md)\>

The network token token

##### getCIBAAccessToken()

```ts
protected getCIBAAccessToken(cibaRequestId): Promise<NetworkTokenResponse>
```

Defined in: [packages/network-client/lib/networkClient.ts:306](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L306)

Get a network token

###### Parameters

###### cibaRequestId

`string`

The CIBA request id

###### Returns

`Promise`\<[`NetworkTokenResponse`](./Vonage-Network-Auth.md)\>

The network token data

##### getCIBARequestId()

```ts
protected getCIBARequestId(): Promise<string>
```

Defined in: [packages/network-client/lib/networkClient.ts:355](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L355)

Get an CIBA request id

###### Returns

`Promise`\<`string`\>

The CIBA request id

##### getCIBAToken()

```ts
protected getCIBAToken(): Promise<void>
```

Defined in: [packages/network-client/lib/networkClient.ts:283](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/networkClient.ts#L283)

Get the access token for the CIBA flow

This is a two step process. First we need to get an CIBA request id,
then we can use that to get a network token.

###### Returns

`Promise`\<`void`\>

##### getConfig()

```ts
getConfig(): ConfigParams
```

Defined in: packages/server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Defined in: packages/server-client/dist/lib/client.d.ts:168

Parses the response based on its content type.

###### Type Parameters

• **T**

The expected type of the parsed response data.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

###### response

`Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`parseResponse`](../Vonage%20Server%20Client#parseresponse)

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

Defined in: packages/server-client/dist/lib/client.d.ts:158

Prepares the body for the request based on the content type.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareBody`](../Vonage%20Server%20Client#preparebody)

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Defined in: packages/server-client/dist/lib/client.d.ts:151

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareRequest`](../Vonage%20Server%20Client#preparerequest)

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Defined in: packages/server-client/dist/lib/client.d.ts:78

Sends a DELETE request to the specified URL.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client#senddeleterequest)

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: packages/server-client/dist/lib/client.d.ts:86

Sends a POST request with form data to the specified URL.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the POST request.

###### payload?

`Record`\<`string`, `undefined` \| `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client#sendformsubmitrequest)

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Defined in: packages/server-client/dist/lib/client.d.ts:94

Sends a GET request to the specified URL with optional query parameters.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the GET request.

###### queryParams?

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendGetRequest`](../Vonage%20Server%20Client#sendgetrequest)

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: packages/server-client/dist/lib/client.d.ts:104

Sends a PATCH request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the PATCH request.

###### payload?

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client#sendpatchrequest)

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: packages/server-client/dist/lib/client.d.ts:114

Sends a POST request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the POST request.

###### payload?

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPostRequest`](../Vonage%20Server%20Client#sendpostrequest)

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: packages/server-client/dist/lib/client.d.ts:124

Sends a PUT request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

###### url

`string`

The URL endpoint for the PUT request.

###### payload?

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPutRequest`](../Vonage%20Server%20Client#sendputrequest)

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Defined in: packages/server-client/dist/lib/client.d.ts:144

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type Parameters

• **T**

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequest`](../Vonage%20Server%20Client#sendrequest)

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Defined in: packages/server-client/dist/lib/client.d.ts:135

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type Parameters

• **T**

###### Parameters

###### method

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

[`POST`](./Vonage%20Vetch/globals.md#post) | [`PUT`](../Vonage%20Vetch/globals.md#put) | [`PATCH`](../Vonage%20Vetch#patch)

###### url

`string`

The URL endpoint for the request.

###### payload?

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client#sendrequestwithdata)

## Type Aliases

### CIBAResponse

```ts
type CIBAResponse = object;
```

Defined in: [packages/network-client/lib/types/responses/odicResponse.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/types/responses/odicResponse.ts#L1)

#### Type declaration

##### auth\_req\_id

```ts
auth_req_id: string;
```

CIBA ODIC token

##### expires\_in

```ts
expires_in: number;
```

Seconds until the token expires

##### interval?

```ts
optional interval: string;
```

This is the minimum polling interval in seconds

***

### NetworkAuthParameters

```ts
type NetworkAuthParameters = AuthParams & object;
```

Defined in: [packages/network-client/lib/types/parameters/networkAuthParameters.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/types/parameters/networkAuthParameters.ts#L3)

#### Type declaration

##### accessToken?

```ts
optional accessToken: string;
```

The access token to use for API calls

##### expiresIn?

```ts
optional expiresIn: number;
```

The expiration time of the access token (in seconds)

##### msisdn

```ts
msisdn: string;
```

The msisdn that will be used for API calls

***

### NetworkConfigParameters

```ts
type NetworkConfigParameters = ConfigParams & object;
```

Defined in: [packages/network-client/lib/types/parameters/networkConfigParameters.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/types/parameters/networkConfigParameters.ts#L3)

#### Type declaration

##### networkApiHost?

```ts
optional networkApiHost: string;
```

URL for making calls to get a network token

##### odicHost?

```ts
optional odicHost: string;
```

URL for making calls to get a network token

##### redirectUri?

```ts
optional redirectUri: string;
```

The URL to redirect to for the OAuth flow

***

### NetworkTokenResponse

```ts
type NetworkTokenResponse = object;
```

Defined in: [packages/network-client/lib/types/responses/networkTokenResponse.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/d80476cbfff839c48ecded6f37e8a1e25e989fb0/packages/network-client/lib/types/responses/networkTokenResponse.ts#L1)

#### Type declaration

##### access\_token

```ts
access_token: string;
```

The token

##### expires\_in

```ts
expires_in: number;
```

The time in seconds from now that the token expires

##### token\_type

```ts
token_type: "Bearer";
```

The type of token
