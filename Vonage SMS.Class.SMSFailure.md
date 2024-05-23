[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / SMSFailure

# Class: SMSFailure

Class representing a failure response when sending SMS messages.

Extends the built-in Error class and provides methods for accessing and handling failed SMS messages.

## Extends

- `Error`

## Extended by

- [`MessageSendAllFailure`](Vonage%20SMS.Class.MessageSendAllFailure.md)
- [`MessageSendPartialFailure`](Vonage%20SMS.Class.MessageSendPartialFailure.md)

## Constructors

### new SMSFailure()

> **new SMSFailure**(`message`, `response`): [`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md)

Creates an instance of SMSFailure.

#### Parameters

• **message**: `string`

The error message.

• **response**: [`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)

The response containing details about the SMS messages.

#### Returns

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md)

#### Overrides

`Error.constructor`

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L21)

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

### response

> `protected` **response**: [`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)

The response containing details about the SMS messages.

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L13)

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

### getFailedMessages()

> **getFailedMessages**(): [`ErrorMessage`](Vonage%20SMS.Type.ErrorMessage.md)[]

Retrieves an array of failed messages in the response.

#### Returns

[`ErrorMessage`](Vonage%20SMS.Type.ErrorMessage.md)[]

An array of failed messages in the response.

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L40)

***

### getMessages()

> **getMessages**(): [`ErrorMessage`](Vonage%20SMS.Type.ErrorMessage.md) & [`SMSMessageResponse`](Vonage%20SMS.Type.SMSMessageResponse.md) & `object`[]

Retrieves an array of all messages in the response.

#### Returns

[`ErrorMessage`](Vonage%20SMS.Type.ErrorMessage.md) & [`SMSMessageResponse`](Vonage%20SMS.Type.SMSMessageResponse.md) & `object`[]

An array of all messages in the response.

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L31)

***

### getResponse()

> **getResponse**(): [`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)

Retrieves the original response containing details about the SMS messages.

#### Returns

[`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)

The original response containing details about the SMS messages.

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L51)

***

### getSuccessfulMessages()

> **getSuccessfulMessages**(): [`Message`](Vonage%20SMS.Type.Message.md)[]

Retrieves an array of successfully sent messages in the response.

#### Returns

[`Message`](Vonage%20SMS.Type.Message.md)[]

An array of successfully sent messages in the response.

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L60)

***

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
