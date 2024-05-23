[**Vonage Auth**](Vonage%20Auth/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Auth](Vonage%20Auth/README.md) / MissingSignatureError

# Class: MissingSignatureError

Error class representing a specific error scenario where a signature
algorithm is expected but missing in the request.

This error is thrown when an API request is made without providing the
necessary signature algorithm for authentication.

Users should select a value from the AlgorithmTypes enum.

## Extends

- `Error`

## Constructors

### new MissingSignatureError()

> **new MissingSignatureError**(): [`MissingSignatureError`](Vonage%20Auth.Class.MissingSignatureError.md)

#### Returns

[`MissingSignatureError`](Vonage%20Auth.Class.MissingSignatureError.md)

#### Overrides

`Error.constructor`

#### Source

[packages/auth/lib/errors/MissingSignatureError.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/errors/MissingSignatureError.ts#L13)

## Properties

### message

> **message**: `string`

#### Inherited from

`Error.message`

#### Source

node\_modules/typescript/lib/lib.es5.d.ts:1077

***

### name

> **name**: `string`

#### Inherited from

`Error.name`

#### Source

node\_modules/typescript/lib/lib.es5.d.ts:1076

***

### stack?

> `optional` **stack**: `string`

#### Inherited from

`Error.stack`

#### Source

node\_modules/typescript/lib/lib.es5.d.ts:1078

***

### prepareStackTrace()?

> `static` `optional` **prepareStackTrace**: (`err`, `stackTraces`) => `any`

Optional override for formatting stack traces

#### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Parameters

• **err**: `Error`

• **stackTraces**: `CallSite`[]

#### Returns

`any`

#### Inherited from

`Error.prepareStackTrace`

#### Source

node\_modules/@types/node/globals.d.ts:28

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

#### Inherited from

`Error.stackTraceLimit`

#### Source

node\_modules/@types/node/globals.d.ts:30

## Methods

### captureStackTrace()

> `static` **captureStackTrace**(`targetObject`, `constructorOpt`?): `void`

Create .stack property on a target object

#### Parameters

• **targetObject**: `object`

• **constructorOpt?**: `Function`

#### Returns

`void`

#### Inherited from

`Error.captureStackTrace`

#### Source

node\_modules/@types/node/globals.d.ts:21
