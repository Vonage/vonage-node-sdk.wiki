**Vonage SMS** • **Docs**

***

[Documentation](../README.md) / Vonage SMS

# Vonage SMS SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/sms?label=%40vonage%2Fsms&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage SMS SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.nexmo.com](https://developer.nexmo.com/).

If you are updating from V2 to V3, please check the migration guide found [here](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/sms/v2_TO_v3_MIGRATION_GUIDE.md)

* [Installation](#installation)
* [Usage](#usage)
* [Promises](#promises)
* [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the SMS API.

### With NPM

```bash
npm install @vonage/sms
```

### With Yarn

```bash
yarn add @vonage/sms
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `sms` property off of the client that you instantiate.

```js
const { Auth } = require('@vonage/auth');
const { Vonage } = require('@vonage/server-sdk');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};
const vonage = new Vonage(credentials, options);

vonage.sms.listCountrySMS('sms')
  .then(resp => console.log(resp))
  .catch(err => console.error(err));
```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if you only need to use the SMS API. All you need to do is `require('@vonage/sms')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/auth');
const { SMS } = require('@vonage/sms');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};

const smsClient = new SMS(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.sms.basicLookup(PHONE_NUMBER)

vonage.sms.getAvailableSMS()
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

### MessageClassEnum

Enumeration representing the possible message classes.

Defines different message classes that can be associated with SMS messages.

#### Enumeration Members

##### NUMBER\_0

> **NUMBER\_0**: `0`

Class 0: Flash SMS.

###### Source

[packages/sms/lib/enums/MessageClassEnum.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/MessageClassEnum.ts#L10)

##### NUMBER\_1

> **NUMBER\_1**: `1`

Class 1: Immediate display (user should be able to read the message instantly).

###### Source

[packages/sms/lib/enums/MessageClassEnum.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/MessageClassEnum.ts#L15)

##### NUMBER\_2

> **NUMBER\_2**: `2`

Class 2: Mobile equipment-to-mobile equipment (ME-to-ME) communication.

###### Source

[packages/sms/lib/enums/MessageClassEnum.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/MessageClassEnum.ts#L20)

##### NUMBER\_3

> **NUMBER\_3**: `3`

Class 3: SIM card-based storage.

###### Source

[packages/sms/lib/enums/MessageClassEnum.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/MessageClassEnum.ts#L25)

***

### SMSStatus

Enumeration representing possible SMS status codes.

Defines different status codes that can be associated with SMS messages.

#### Remarks

This matches SMSErrors. Since Enums can't be joined, this is here
to help check valid statuses

#### Enumeration Members

##### ACCOUNT\_NOT\_ENABLED

> **ACCOUNT\_NOT\_ENABLED**: `"11"`

Account Not Enabled For HTTP: Account is not provisioned for the SMS API.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L68)

##### BARRED\_NUMBER

> **BARRED\_NUMBER**: `"7"`

Barred Number: The number you're trying to send messages to is blocklisted.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L48)

##### INTERNAL\_ERROR

> **INTERNAL\_ERROR**: `"5"`

Internal Error: An error occurred while processing the message.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L38)

##### INVALID\_CALLBACK\_URL

> **INVALID\_CALLBACK\_URL**: `"23"`

Invalid Callback URL: Callback URL is too long or contains illegal characters.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L93)

##### INVALID\_CREDENTIALS

> **INVALID\_CREDENTIALS**: `"4"`

Invalid Credentials: API key and/or secret are incorrect, invalid, or disabled.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L33)

##### INVALID\_MESSAGE

> **INVALID\_MESSAGE**: `"6"`

Invalid Message: The platform was unable to process the message.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L43)

##### INVALID\_NETWORK\_CODE

> **INVALID\_NETWORK\_CODE**: `"22"`

Invalid Network Code: Network code is unrecognized or doesn't match the destination.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L88)

##### INVALID\_PARAM

> **INVALID\_PARAM**: `"3"`

Invalid Parameter: The value of one or more parameters is invalid.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L28)

##### INVALID\_SENDER\_ADDRESS

> **INVALID\_SENDER\_ADDRESS**: `"15"`

Invalid Sender Address: Using a non-authorized sender ID in the 'from' field.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L83)

##### INVALID\_SIGNATURE

> **INVALID\_SIGNATURE**: `"14"`

Invalid Signature: The supplied signature could not be verified.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L78)

##### MESSAGE\_TOO\_LONG

> **MESSAGE\_TOO\_LONG**: `"12"`

Message Too Long: Message length exceeds the maximum allowed.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L73)

##### MISSING\_REQUIRED\_PARAM

> **MISSING\_REQUIRED\_PARAM**: `"2"`

Missing Required Parameter: One or more required parameters are missing.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L23)

##### NON\_WHITELISTED\_DESTINATION

> **NON\_WHITELISTED\_DESTINATION**: `"29"`

Non-Whitelisted Destination: Vonage account is in demo mode and requires whitelisted numbers.
This error is returned if you attempt to send a message to a number that isn't in your
pre-approved destination list.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:100](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L100)

##### NUMBER\_DEACTIVATED

> **NUMBER\_DEACTIVATED**: `"33"`

Number Deactivated: The number you're trying to send messages to is deactivated.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:110](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L110)

##### PARTNER\_ACCOUNT\_BARRED

> **PARTNER\_ACCOUNT\_BARRED**: `"8"`

Partner Account Barred: Your Vonage account has been suspended.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L53)

##### PARTNER\_QUOTA\_VIOLATION

> **PARTNER\_QUOTA\_VIOLATION**: `"9"`

Partner Quota Violation: Insufficient credit to send the message.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L58)

##### SIGNATURE\_AND\_API\_SECRET\_DISALLOWED

> **SIGNATURE\_AND\_API\_SECRET\_DISALLOWED**: `"32"`

Signature And API Secret Disallowed: A signed request may not present an API secret.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L105)

##### SUCCESS

> **SUCCESS**: `"0"`

Success: The message was sent successfully.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L13)

##### THROTTLED

> **THROTTLED**: `"1"`

Throttled: Sending SMS faster than the account limit.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L18)

##### TOO\_MANY\_EXISTING\_BINDS

> **TOO\_MANY\_EXISTING\_BINDS**: `"10"`

Too Many Existing Binds: Number of simultaneous connections exceeds account allocation.

###### Source

[packages/sms/lib/enums/SMSStatus.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/SMSStatus.ts#L63)

***

### TypeEnum

Enumeration representing possible message types for SMS.

Defines different message types that can be associated with SMS messages.

#### Enumeration Members

##### BINARY

> **BINARY**: `"binary"`

Binary: The message body is in binary format.

###### Source

[packages/sms/lib/enums/TypeEnum.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/TypeEnum.ts#L15)

##### TEXT

> **TEXT**: `"text"`

Text: The message body contains standard text.

###### Source

[packages/sms/lib/enums/TypeEnum.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/TypeEnum.ts#L10)

##### UNICODE

> **UNICODE**: `"unicode"`

Unicode: The message body is URL-encoded Unicode, valid for various character sets.

###### Source

[packages/sms/lib/enums/TypeEnum.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/TypeEnum.ts#L20)

## Classes

### MessageSendAllFailure

Class representing a failure when sending all SMS messages.

Extends the SMSFailure class and is used to indicate that all SMS messages failed to send.

#### Extends

- [`SMSFailure`](README.md#smsfailure)

#### Constructors

##### new MessageSendAllFailure()

> **new MessageSendAllFailure**(`response`): [`MessageSendAllFailure`](README.md#messagesendallfailure)

Creates an instance of MessageSendAllFailure.

###### Parameters

• **response**: [`SMSMessages`](README.md#smsmessages)

The response containing details about the failed SMS messages.

###### Returns

[`MessageSendAllFailure`](README.md#messagesendallfailure)

###### Overrides

[`SMSFailure`](README.md#smsfailure).[`constructor`](README.md#constructors-3)

###### Source

[packages/sms/lib/classes/Error/MessageSendAllFailure.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/MessageSendAllFailure.ts#L15)

#### Properties

##### message

> **message**: `string`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`message`](README.md#message-2)

###### Source

node\_modules/typescript/lib/lib.es5.d.ts:1077

##### name

> **name**: `string`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`name`](README.md#name-2)

###### Source

node\_modules/typescript/lib/lib.es5.d.ts:1076

##### response

> `protected` **response**: [`SMSMessages`](README.md#smsmessages)

The response containing details about the SMS messages.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`response`](README.md#response-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L13)

##### stack?

> `optional` **stack**: `string`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`stack`](README.md#stack-2)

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

[`SMSFailure`](README.md#smsfailure).[`prepareStackTrace`](README.md#preparestacktrace-2)

###### Source

node\_modules/@types/node/globals.d.ts:28

##### stackTraceLimit

> `static` **stackTraceLimit**: `number`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`stackTraceLimit`](README.md#stacktracelimit-2)

###### Source

node\_modules/@types/node/globals.d.ts:30

#### Methods

##### getFailedMessages()

> **getFailedMessages**(): [`ErrorMessage`](README.md#errormessage)[]

Retrieves an array of failed messages in the response.

###### Returns

[`ErrorMessage`](README.md#errormessage)[]

An array of failed messages in the response.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`getFailedMessages`](README.md#getfailedmessages-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L40)

##### getMessages()

> **getMessages**(): [`ErrorMessage`](README.md#errormessage) & [`SMSMessageResponse`](README.md#smsmessageresponse) & `object`[]

Retrieves an array of all messages in the response.

###### Returns

[`ErrorMessage`](README.md#errormessage) & [`SMSMessageResponse`](README.md#smsmessageresponse) & `object`[]

An array of all messages in the response.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`getMessages`](README.md#getmessages-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L31)

##### getResponse()

> **getResponse**(): [`SMSMessages`](README.md#smsmessages)

Retrieves the original response containing details about the SMS messages.

###### Returns

[`SMSMessages`](README.md#smsmessages)

The original response containing details about the SMS messages.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`getResponse`](README.md#getresponse-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L51)

##### getSuccessfulMessages()

> **getSuccessfulMessages**(): [`Message`](README.md#message-3)[]

Retrieves an array of successfully sent messages in the response.

###### Returns

[`Message`](README.md#message-3)[]

An array of successfully sent messages in the response.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`getSuccessfulMessages`](README.md#getsuccessfulmessages-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L60)

##### captureStackTrace()

> `static` **captureStackTrace**(`targetObject`, `constructorOpt`?): `void`

Create .stack property on a target object

###### Parameters

• **targetObject**: `object`

• **constructorOpt?**: `Function`

###### Returns

`void`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`captureStackTrace`](README.md#capturestacktrace-2)

###### Source

node\_modules/@types/node/globals.d.ts:21

***

### MessageSendPartialFailure

Class representing a partial failure when sending SMS messages.

Extends the SMSFailure class and is used to indicate that some SMS messages failed to send.

#### Extends

- [`SMSFailure`](README.md#smsfailure)

#### Constructors

##### new MessageSendPartialFailure()

> **new MessageSendPartialFailure**(`response`): [`MessageSendPartialFailure`](README.md#messagesendpartialfailure)

Creates an instance of MessageSendPartialFailure.

###### Parameters

• **response**: [`SMSMessages`](README.md#smsmessages)

The response containing details about the partially failed SMS messages.

###### Returns

[`MessageSendPartialFailure`](README.md#messagesendpartialfailure)

###### Overrides

[`SMSFailure`](README.md#smsfailure).[`constructor`](README.md#constructors-3)

###### Source

[packages/sms/lib/classes/Error/MessageSendPartialFailure.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/MessageSendPartialFailure.ts#L15)

#### Properties

##### message

> **message**: `string`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`message`](README.md#message-2)

###### Source

node\_modules/typescript/lib/lib.es5.d.ts:1077

##### name

> **name**: `string`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`name`](README.md#name-2)

###### Source

node\_modules/typescript/lib/lib.es5.d.ts:1076

##### response

> `protected` **response**: [`SMSMessages`](README.md#smsmessages)

The response containing details about the SMS messages.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`response`](README.md#response-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L13)

##### stack?

> `optional` **stack**: `string`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`stack`](README.md#stack-2)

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

[`SMSFailure`](README.md#smsfailure).[`prepareStackTrace`](README.md#preparestacktrace-2)

###### Source

node\_modules/@types/node/globals.d.ts:28

##### stackTraceLimit

> `static` **stackTraceLimit**: `number`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`stackTraceLimit`](README.md#stacktracelimit-2)

###### Source

node\_modules/@types/node/globals.d.ts:30

#### Methods

##### getFailedMessages()

> **getFailedMessages**(): [`ErrorMessage`](README.md#errormessage)[]

Retrieves an array of failed messages in the response.

###### Returns

[`ErrorMessage`](README.md#errormessage)[]

An array of failed messages in the response.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`getFailedMessages`](README.md#getfailedmessages-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L40)

##### getMessages()

> **getMessages**(): [`ErrorMessage`](README.md#errormessage) & [`SMSMessageResponse`](README.md#smsmessageresponse) & `object`[]

Retrieves an array of all messages in the response.

###### Returns

[`ErrorMessage`](README.md#errormessage) & [`SMSMessageResponse`](README.md#smsmessageresponse) & `object`[]

An array of all messages in the response.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`getMessages`](README.md#getmessages-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L31)

##### getResponse()

> **getResponse**(): [`SMSMessages`](README.md#smsmessages)

Retrieves the original response containing details about the SMS messages.

###### Returns

[`SMSMessages`](README.md#smsmessages)

The original response containing details about the SMS messages.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`getResponse`](README.md#getresponse-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L51)

##### getSuccessfulMessages()

> **getSuccessfulMessages**(): [`Message`](README.md#message-3)[]

Retrieves an array of successfully sent messages in the response.

###### Returns

[`Message`](README.md#message-3)[]

An array of successfully sent messages in the response.

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`getSuccessfulMessages`](README.md#getsuccessfulmessages-2)

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L60)

##### captureStackTrace()

> `static` **captureStackTrace**(`targetObject`, `constructorOpt`?): `void`

Create .stack property on a target object

###### Parameters

• **targetObject**: `object`

• **constructorOpt?**: `Function`

###### Returns

`void`

###### Inherited from

[`SMSFailure`](README.md#smsfailure).[`captureStackTrace`](README.md#capturestacktrace-2)

###### Source

node\_modules/@types/node/globals.d.ts:21

***

### SMS

Client for sending legacy SMS messages using the Vonage API.

#### Examples

Create a standalone SMS client

```ts
import { AlgorithmTypes } from '@vonage/auth';
import { SMS } from '@vonage/sms';

const smsClient = new SMS({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
 secret: {
   secret: VONAGE_SIGNATURE_SECRET
   algorithm: AlgorithmTypes.sha512hmac
 },
});
```

Create an SMS client from the Vonage client

```ts
import { AlgorithmTypes } from '@vonage/auth';
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
  secret: {
    secret: VONAGE_SIGNATURE_SECRET
    algorithm: AlgorithmTypes.sha512hmac
  },
});

const smsClient = vonage.sms;
```

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new SMS()

> **new SMS**(`credentials`, `options`?): [`SMS`](README.md#sms)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`SMS`](README.md#sms)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`constructor`](../Vonage%20Server%20Client/README.md#constructors)

###### Source

packages/server-client/dist/client.d.ts:30

#### Properties

##### auth

> `protected` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`auth`](../Vonage%20Server%20Client/README.md#auth)

###### Source

packages/server-client/dist/client.d.ts:19

##### authType?

> `protected` `optional` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.KEY_SECRET`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[packages/sms/lib/sms.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/sms.ts#L48)

##### config

> `protected` **config**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`config`](../Vonage%20Server%20Client/README.md#config)

###### Source

packages/server-client/dist/client.d.ts:23

##### transformers

> `static` **transformers**: `__module`

Static property containing utility transformers.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`transformers`](../Vonage%20Server%20Client/README.md#transformers)

###### Source

packages/server-client/dist/client.d.ts:11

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

packages/server-client/dist/client.d.ts:37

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

packages/server-client/dist/client.d.ts:134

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

packages/server-client/dist/client.d.ts:124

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

packages/server-client/dist/client.d.ts:117

##### send()

> **send**(`params`?): `Promise`\<[`SMSMessages`](README.md#smsmessages)\>

Sends an SMS message using the legacy Vonage SMS API.

###### Parameters

• **params?**: [`SMSParams`](README.md#smsparams)

The parameters for the SMS message.

###### Returns

`Promise`\<[`SMSMessages`](README.md#smsmessages)\>

A Promise that resolves to the response containing details about the sent SMS messages.

###### Throws

If all SMS messages fail to send.

###### Throws

If some SMS messages fail to send.

###### Example

```ts
const response = await smsClient.send({
  to: TO_NUMBER,
  from: FROM_NUMBER,
  text: 'Hello from Vonage SMS API',
});
console.log(`Number of messages sent: ${response.messageCount}`);); 
```

###### Source

[packages/sms/lib/sms.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/sms.ts#L68)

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

packages/server-client/dist/client.d.ts:44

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

packages/server-client/dist/client.d.ts:52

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

packages/server-client/dist/client.d.ts:60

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

packages/server-client/dist/client.d.ts:70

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

packages/server-client/dist/client.d.ts:80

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

packages/server-client/dist/client.d.ts:90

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

packages/server-client/dist/client.d.ts:110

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

packages/server-client/dist/client.d.ts:101

##### verifySignature()

> **verifySignature**(`signature`, `params`, `signatureSecret`, `algorithm`): `boolean`

Verifies the signature of a request using the specified algorithm and signature secret.

###### Parameters

• **signature**: `string`

The signature to be verified.

• **params**: `Record`\<`string`, `string`\>

The request parameters used to generate the signature.

• **signatureSecret**: `string`

The secret key used for generating the signature.

• **algorithm**: [`AlgorithmTypes`](../Vonage%20Auth/README.md#algorithmtypes)

The algorithm used for generating the signature.

###### Returns

`boolean`

`true` if the signature is valid, `false` otherwise.

###### Remarks

This will not parse the request parameters from the request object, so you will need to do that yourself.

###### Throws

If the provided signature algorithm is not supported.

###### Example

```ts
const params = Object.assign(request.query, request.body);
const { sig } = params;

sms.verifySignature(
  sig,
  {}, // request parameters
  VONAGE_API_SIGNATURE_SECRET, 
  AlgorithmTypes.md5hash,
) === params.sig) {
  console.log("Valid signature");
} else {
  console.log("Invalid signature");
}
```

###### Source

[packages/sms/lib/sms.ts:129](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/sms.ts#L129)

***

### SMSFailure

Class representing a failure response when sending SMS messages.

Extends the built-in Error class and provides methods for accessing and handling failed SMS messages.

#### Extends

- `Error`

#### Extended by

- [`MessageSendAllFailure`](README.md#messagesendallfailure)
- [`MessageSendPartialFailure`](README.md#messagesendpartialfailure)

#### Constructors

##### new SMSFailure()

> **new SMSFailure**(`message`, `response`): [`SMSFailure`](README.md#smsfailure)

Creates an instance of SMSFailure.

###### Parameters

• **message**: `string`

The error message.

• **response**: [`SMSMessages`](README.md#smsmessages)

The response containing details about the SMS messages.

###### Returns

[`SMSFailure`](README.md#smsfailure)

###### Overrides

`Error.constructor`

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L21)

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

##### response

> `protected` **response**: [`SMSMessages`](README.md#smsmessages)

The response containing details about the SMS messages.

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L13)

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

##### getFailedMessages()

> **getFailedMessages**(): [`ErrorMessage`](README.md#errormessage)[]

Retrieves an array of failed messages in the response.

###### Returns

[`ErrorMessage`](README.md#errormessage)[]

An array of failed messages in the response.

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L40)

##### getMessages()

> **getMessages**(): [`ErrorMessage`](README.md#errormessage) & [`SMSMessageResponse`](README.md#smsmessageresponse) & `object`[]

Retrieves an array of all messages in the response.

###### Returns

[`ErrorMessage`](README.md#errormessage) & [`SMSMessageResponse`](README.md#smsmessageresponse) & `object`[]

An array of all messages in the response.

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L31)

##### getResponse()

> **getResponse**(): [`SMSMessages`](README.md#smsmessages)

Retrieves the original response containing details about the SMS messages.

###### Returns

[`SMSMessages`](README.md#smsmessages)

The original response containing details about the SMS messages.

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L51)

##### getSuccessfulMessages()

> **getSuccessfulMessages**(): [`Message`](README.md#message-3)[]

Retrieves an array of successfully sent messages in the response.

###### Returns

[`Message`](README.md#message-3)[]

An array of successfully sent messages in the response.

###### Source

[packages/sms/lib/classes/Error/SMSFailure.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/classes/Error/SMSFailure.ts#L60)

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

### DeliveryReceipt

> **DeliveryReceipt**: `object`

Interface representing a delivery receipt for an SMS message.

Describes the structure of a delivery receipt containing information about the message's delivery status.

#### Type declaration

##### apiKey?

> `optional` **apiKey**: `string`

The API key that sent the SMS (optional).

##### clientRef?

> `optional` **clientRef**: `string`

Your client reference for the message (optional).

##### errCode?

> `optional` **errCode**: `string`

The status of the request (optional).

##### messageId?

> `optional` **messageId**: `string`

The Vonage ID for this message (optional).

##### messageTimestamp?

> `optional` **messageTimestamp**: `string`

The time when Vonage started to push this Delivery Receipt to your webhook endpoint (optional).

##### msisdn?

> `optional` **msisdn**: `string`

The recipient's phone number in E.164 format (optional).

##### networkCode?

> `optional` **networkCode**: `string`

The Mobile Country Code Mobile Network Code (MCCMNC) of the carrier (optional).

##### nonce?

> `optional` **nonce**: `string`

A random string forming part of the signed set of parameters for validation (optional).

##### price?

> `optional` **price**: `string`

The cost of the message (optional).

##### scts?

> `optional` **scts**: `string`

When the Delivery Receipt was received from the carrier in YYMMDDHHMM format (optional).

##### sig?

> `optional` **sig**: `string`

The hash of the request parameters, a timestamp, and the signature secret (optional).

##### status?

> `optional` **status**: `string`

A code explaining the message's delivery status (optional).

##### timestamp?

> `optional` **timestamp**: `string`

A Unix timestamp representation of 'messageTimestamp' (optional).

##### to?

> `optional` **to**: `string`

The SenderID set in the 'from' field of the request (optional).

#### Source

[packages/sms/lib/types/Responses/DeliveryReceipt.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/Responses/DeliveryReceipt.ts#L6)

***

### ErrorMessage

> **ErrorMessage**: `object`

Interface representing an error message.

Describes the structure of an error message containing status and error text.

#### Type declaration

##### errorText?

> `optional` **errorText**: `string`

The error text providing details about the error (optional).

##### status?

> `optional` **status**: `string`

The status code indicating the error (optional).

#### Source

[packages/sms/lib/types/ErrorMessage.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/ErrorMessage.ts#L6)

***

### InboundMessage

> **InboundMessage**: `object`

Interface representing an inbound SMS message.

Describes the structure of an inbound SMS message, including its properties and details.

#### Type declaration

##### api-key

> **api-key**: `string`

The Vonage API Key of the receiving account.

##### concat

> **concat**: `string`

Indicates whether this is a concatenated message.

##### concat-part

> **concat-part**: `string`

The number of this part in the concatenated message.

##### concat-ref

> **concat-ref**: `string`

The transaction reference for concatenated messages.

##### concat-total

> **concat-total**: `string`

The total number of parts in this concatenated message.

##### data

> **data**: `string`

The content of this message, if the type is binary.

##### keyword

> **keyword**: `string`

The first word in the message body, converted to uppercase.

##### message-timestamp

> **message-timestamp**: `string`

The time when Vonage started to push this Inbound SMS to your webhook endpoint.

##### messageId

> **messageId**: `string`

The unique ID of the inbound message.

##### msisdn

> **msisdn**: `string`

The phone number that this inbound message was sent from in E.164 format.

##### nonce

> **nonce**: `string`

A random string that forms part of the signed set of parameters for validation.

##### text

> **text**: `string`

The message body for this inbound message.

##### timestamp

> **timestamp**: `string`

A Unix timestamp representation of 'message-timestamp'.

##### to

> **to**: `string`

The phone number the message was sent to (virtual number) in E.164 format.

##### type

> **type**: [`TypeEnum`](README.md#typeenum) \| `string`

The format of the message body.

##### udh

> **udh**: `string`

The hex encoded User Data Header, if the type is binary.

#### Source

[packages/sms/lib/types/InboundMessage.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/InboundMessage.ts#L8)

***

### Message

> **Message**: [`SMSMessageResponse`](README.md#smsmessageresponse) & `object`

Type representing an SMS message.

Extends the structure of an SMS message response and includes additional optional properties.

#### Type declaration

##### accountRef?

> `optional` **accountRef**: `string`

An optional string used to identify separate accounts using the SMS endpoint for billing purposes (optional).

##### clientRef?

> `optional` **clientRef**: `string`

Your client reference for the message (optional).

##### messageId?

> `optional` **messageId**: `string`

The unique ID of the SMS message (optional).

##### messagePrice?

> `optional` **messagePrice**: `string`

The estimated cost of the SMS message (optional).

##### remainingBalance?

> `optional` **remainingBalance**: `string`

Your estimated remaining balance after sending the SMS (optional).

#### Source

[packages/sms/lib/types/Message.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/Message.ts#L8)

***

### ~~SMSEmptyResponse~~

> **SMSEmptyResponse**: `object`

Deprecated interface for an empty SMS response.

#### Deprecated

There is no substitution for this interface.

#### Type declaration

##### ~~errorCode?~~

> `optional` **errorCode**: `string`

The error code, if applicable (optional).

##### ~~errorCodeLabel?~~

> `optional` **errorCodeLabel**: `string`

A label for the error code, if provided (optional).

#### Source

[packages/sms/lib/types/Responses/SMSEmptyResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/Responses/SMSEmptyResponse.ts#L6)

***

### ~~SMSGeneralResponse~~

> **SMSGeneralResponse**: [`SMSResponse`](README.md#smsresponse)

Deprecated type alias for `SMSResponse`.

Please use `SMSResponse` instead.

#### Deprecated

Use `SMSResponse` instead.

#### Source

[packages/sms/lib/types/Responses/SMSGeneralResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/Responses/SMSGeneralResponse.ts#L10)

***

### SMSMessageResponse

> **SMSMessageResponse**: `object`

Interface representing an SMS message response.

Describes the structure of a response containing information about an SMS message's status and details.

#### Type declaration

##### account-ref?

> `optional` **account-ref**: `string`

An optional string used to identify separate accounts using the SMS endpoint for billing purposes (optional).

##### client-ref?

> `optional` **client-ref**: `string`

Your client reference for the message (optional).

##### message-id

> **message-id**: `string`

The unique ID of the SMS message.

##### message-price

> **message-price**: `string`

The estimated cost of the SMS message.

##### network

> **network**: `string`

The estimated ID of the network of the recipient.

##### remaining-balance

> **remaining-balance**: `string`

Your estimated remaining balance after sending the SMS.

##### status

> **status**: [`SMSStatus`](README.md#smsstatus)

The status of the SMS message.

##### to

> **to**: `string`

The recipient's phone number in E.164 format.

#### Source

[packages/sms/lib/types/Responses/SMSMessageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/Responses/SMSMessageResponse.ts#L7)

***

### SMSMessages

> **SMSMessages**: [`SMSResponse`](README.md#smsresponse) & `object`

Interface representing an SMS response containing multiple messages, including errors.

Extends the structure of an SMS response and includes additional properties for message count
and an array of messages, which can include both valid messages and error messages.

#### Type declaration

##### messageCount

> **messageCount**: `number`

The count of messages included in the response.

##### messages

> **messages**: [`Message`](README.md#message-3) & [`ErrorMessage`](README.md#errormessage)[]

An array of messages, which can include both valid messages and error messages.

#### Source

[packages/sms/lib/types/SMSMessages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/SMSMessages.ts#L13)

***

### SMSParams

> **SMSParams**: `object`

Type representing parameters for sending an SMS.

Describes the structure of parameters that can be used when sending an SMS, including sender, recipient,
message content, and additional options.

#### Type declaration

##### accountRef?

> `optional` **accountRef**: `string`

An optional string used to identify separate accounts using the SMS endpoint for billing purposes (optional).

##### body?

> `optional` **body**: `string`

The binary body of the message (optional).

##### callback?

> `optional` **callback**: `string`

The webhook callback URL for receiving delivery receipts (optional).

##### clientRef?

> `optional` **clientRef**: `string`

Your client reference for the message (optional).

##### contentId?

> `optional` **contentId**: `string`

An optional content ID for regulatory requirements (optional).

##### entityId?

> `optional` **entityId**: `string`

An optional entity ID for regulatory requirements (optional).

##### from

> **from**: `string`

The sender's phone number or name.

##### messageClass?

> `optional` **messageClass**: [`MessageClassEnum`](README.md#messageclassenum)

The message class (optional).

##### protocolId?

> `optional` **protocolId**: `number`

The protocol identifier for binary messages (optional).

##### statusReportReq?

> `optional` **statusReportReq**: `boolean`

Indicates if a delivery receipt is requested (optional).

##### text?

> `optional` **text**: `string`

The text content of the SMS message (optional).

##### title?

> `optional` **title**: `string`

The title of the message (optional).

##### to

> **to**: `string`

The recipient's phone number in E.164 format.

##### ttl?

> `optional` **ttl**: `number`

The time-to-live (TTL) duration in milliseconds for delivery attempts (optional).

##### type?

> `optional` **type**: [`TypeEnum`](README.md#typeenum)

The format of the message body (optional).

##### udh?

> `optional` **udh**: `string`

The User Data Header (UDH) for binary messages (optional).

##### url?

> `optional` **url**: `string`

The URL for WAP Push messages (optional).

##### validity?

> `optional` **validity**: `string`

The validity period of the message (optional).

#### Source

[packages/sms/lib/types/SMSParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/SMSParams.ts#L9)

***

### SMSRequestBody

> **SMSRequestBody**: `object`

Interface representing the request body for sending an SMS.

Describes the structure of the request body used when sending an SMS message.

#### Type declaration

##### body?

> `optional` **body**: `string`

Hex-encoded binary data (optional).

##### callback?

> **callback?**: `string`

The webhook endpoint for the delivery receipt (optional).

##### client-ref?

> `optional` **client-ref**: `string`

Your own reference for the message (optional).

##### client\_ref?

> **client\_ref?**: `string`

Your own reference for the message (optional).

##### content-id?

> `optional` **content-id**: `string`

A string parameter for regulatory requirements (optional).

##### entity-id?

> `optional` **entity-id**: `string`

A string parameter for regulatory requirements (optional).

##### from

> **from**: `string`

The Alphanumeric senderID (if supported for the destination) or virtual number (specified in E.164 format) that
the SMS is being sent from.

##### message-class?

> `optional` **message-class**: [`MessageClassEnum`](README.md#messageclassenum)

The Data Coding Scheme value of the message (optional).

##### message\_class?

> **message\_class?**: `number`

The Data Coding Scheme value of the message (optional).

##### protocol-id?

> `optional` **protocol-id**: `number`

The value of the protocol identifier to use (optional).

##### status-report-req?

> `optional` **status-report-req**: `boolean`

Boolean indicating if a Delivery Receipt is requested (optional).

##### text?

> `optional` **text**: `string`

The body of the message being sent (optional).

##### to

> **to**: `string`

The recipient's phone number in E.164 format.

##### ttl?

> **ttl?**: `number`

The duration in milliseconds for delivery attempts (optional).

##### type?

> **type?**: [`TypeEnum`](README.md#typeenum)

The format of the message body (optional).

##### udh?

> **udh?**: `string`

Custom Hex-encoded User Data Header (optional).

#### Source

[packages/sms/lib/types/Requests/SMSRequestBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/Requests/SMSRequestBody.ts#L8)

***

### SMSResponse

> **SMSResponse**: `object`

Interface representing an SMS response.

Describes the structure of a response containing information about SMS messages or error messages.

#### Type declaration

##### message-count

> **message-count**: `number`

The count of messages included in the response.

##### messages

> **messages**: [`SMSMessageResponse`](README.md#smsmessageresponse)[] \| `SMSErrorMessageResponse`[]

An array of SMS message responses or SMS error message responses.

#### Source

[packages/sms/lib/types/Responses/SMSResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/Responses/SMSResponse.ts#L9)

***

### ~~SendSMSResponse~~

> **SendSMSResponse**: [`SMSResponse`](README.md#smsresponse)

Deprecated type alias for `SMSResponse`.

Please use `SMSResponse` instead.

#### Deprecated

Use `SMSResponse` instead.

#### Source

[packages/sms/lib/types/Responses/SendSMSResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/types/Responses/SendSMSResponse.ts#L10)

## Variables

### COLLECTION\_FORMATS

> `const` **COLLECTION\_FORMATS**: `object`

Collection Formats for API Parameter Serialization.

Defines various collection formats used for serializing API parameters.

#### Type declaration

##### csv

> **csv**: `string` = `','`

Comma-separated values collection format.

##### pipes

> **pipes**: `string` = `'|'`

Pipe-separated values collection format.

##### ssv

> **ssv**: `string` = `' '`

Space-separated values collection format.

##### tsv

> **tsv**: `string` = `'\t'`

Tab-separated values collection format.

#### Source

[packages/sms/lib/enums/CollectionFormats.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/sms/lib/enums/CollectionFormats.ts#L6)
