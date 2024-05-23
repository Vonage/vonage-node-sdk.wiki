[**Vonage Vetch**](Vonage%20Vetch/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Vetch](Vonage%20Vetch/README.md) / VetchError

# Class: VetchError

Class representing an error from a Vetch API request. Extends the built-in
Error class and adds additional properties related to the API request and
response.

## Template

The type of the data payload in the VetchResponse, expected to be an object that has been decoded from JSON or WebForm.

## Extends

- `Error`

## Constructors

### new VetchError()

> **new VetchError**(`message`, `options`, `response`?): [`VetchError`](Vonage%20Vetch.Class.VetchError.md)

Creates an instance of VetchError.

#### Parameters

• **message**: `string`

The error message.

• **options**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

Configuration options for the API request.

• **response?**: `Response`

Configuration options for the API request.

#### Returns

[`VetchError`](Vonage%20Vetch.Class.VetchError.md)

#### Overrides

`Error.constructor`

#### Source

[packages/vetch/lib/errors/vetchError.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/errors/vetchError.ts#L27)

## Properties

### code?

> `optional` **code**: `string`

An optional error code.

#### Source

[packages/vetch/lib/errors/vetchError.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/errors/vetchError.ts#L16)

***

### config

> **config**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

Configuration options for the API request.

#### Source

[packages/vetch/lib/errors/vetchError.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/errors/vetchError.ts#L17)

***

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

### response?

> `optional` **response**: `Response`

The API response that resulted in the error.

#### Source

[packages/vetch/lib/errors/vetchError.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/errors/vetchError.ts#L18)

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
