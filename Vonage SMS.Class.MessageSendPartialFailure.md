[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / MessageSendPartialFailure

# Class: MessageSendPartialFailure

Class representing a partial failure when sending SMS messages.

Extends the SMSFailure class and is used to indicate that some SMS messages failed to send.

## Extends

- [`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md)

## Constructors

### new MessageSendPartialFailure()

> **new MessageSendPartialFailure**(`response`): [`MessageSendPartialFailure`](Vonage%20SMS.Class.MessageSendPartialFailure.md)

Creates an instance of MessageSendPartialFailure.

#### Parameters

• **response**: [`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)

The response containing details about the partially failed SMS messages.

#### Returns

[`MessageSendPartialFailure`](Vonage%20SMS.Class.MessageSendPartialFailure.md)

#### Overrides

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`constructor`](Vonage%20SMS.Class.SMSFailure.md#constructors)

#### Source

[packages/sms/lib/classes/Error/MessageSendPartialFailure.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/MessageSendPartialFailure.ts#L15)

## Properties

### message

> **message**: `string`

#### Inherited from

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`message`](Vonage%20SMS.Class.SMSFailure.md#message)

#### Source

node\_modules/typescript/lib/lib.es5.d.ts:1077

***

### name

> **name**: `string`

#### Inherited from

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`name`](Vonage%20SMS.Class.SMSFailure.md#name)

#### Source

node\_modules/typescript/lib/lib.es5.d.ts:1076

***

### response

> `protected` **response**: [`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)

The response containing details about the SMS messages.

#### Inherited from

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`response`](Vonage%20SMS.Class.SMSFailure.md#response)

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L13)

***

### stack?

> `optional` **stack**: `string`

#### Inherited from

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`stack`](Vonage%20SMS.Class.SMSFailure.md#stack)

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

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`prepareStackTrace`](Vonage%20SMS.Class.SMSFailure.md#preparestacktrace)

#### Source

node\_modules/@types/node/globals.d.ts:28

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

#### Inherited from

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`stackTraceLimit`](Vonage%20SMS.Class.SMSFailure.md#stacktracelimit)

#### Source

node\_modules/@types/node/globals.d.ts:30

## Methods

### getFailedMessages()

> **getFailedMessages**(): [`ErrorMessage`](Vonage%20SMS.Type.ErrorMessage.md)[]

Retrieves an array of failed messages in the response.

#### Returns

[`ErrorMessage`](Vonage%20SMS.Type.ErrorMessage.md)[]

An array of failed messages in the response.

#### Inherited from

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`getFailedMessages`](Vonage%20SMS.Class.SMSFailure.md#getfailedmessages)

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L40)

***

### getMessages()

> **getMessages**(): [`ErrorMessage`](Vonage%20SMS.Type.ErrorMessage.md) & [`SMSMessageResponse`](Vonage%20SMS.Type.SMSMessageResponse.md) & `object`[]

Retrieves an array of all messages in the response.

#### Returns

[`ErrorMessage`](Vonage%20SMS.Type.ErrorMessage.md) & [`SMSMessageResponse`](Vonage%20SMS.Type.SMSMessageResponse.md) & `object`[]

An array of all messages in the response.

#### Inherited from

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`getMessages`](Vonage%20SMS.Class.SMSFailure.md#getmessages)

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L31)

***

### getResponse()

> **getResponse**(): [`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)

Retrieves the original response containing details about the SMS messages.

#### Returns

[`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)

The original response containing details about the SMS messages.

#### Inherited from

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`getResponse`](Vonage%20SMS.Class.SMSFailure.md#getresponse)

#### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/classes/Error/SMSFailure.ts#L51)

***

### getSuccessfulMessages()

> **getSuccessfulMessages**(): [`Message`](Vonage%20SMS.Type.Message.md)[]

Retrieves an array of successfully sent messages in the response.

#### Returns

[`Message`](Vonage%20SMS.Type.Message.md)[]

An array of successfully sent messages in the response.

#### Inherited from

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`getSuccessfulMessages`](Vonage%20SMS.Class.SMSFailure.md#getsuccessfulmessages)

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

[`SMSFailure`](Vonage%20SMS.Class.SMSFailure.md).[`captureStackTrace`](Vonage%20SMS.Class.SMSFailure.md#capturestacktrace)

#### Source

node\_modules/@types/node/globals.d.ts:21
