[**Vonage SMS**](index.md)

***

[Documentation](./HOME) / Vonage SMS

# Vonage SMS

## Enumerations

### MessageClassEnum

Defined in: [packages/sms/lib/enums/MessageClassEnum.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/MessageClassEnum.ts#L6)

Enumeration representing the possible message classes.

Defines different message classes that can be associated with SMS messages.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="number_0"></a> `NUMBER_0` | `0` | Class 0: Flash SMS. | [packages/sms/lib/enums/MessageClassEnum.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/MessageClassEnum.ts#L10) |
| <a id="number_1"></a> `NUMBER_1` | `1` | Class 1: Immediate display (user should be able to read the message instantly). | [packages/sms/lib/enums/MessageClassEnum.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/MessageClassEnum.ts#L15) |
| <a id="number_2"></a> `NUMBER_2` | `2` | Class 2: Mobile equipment-to-mobile equipment (ME-to-ME) communication. | [packages/sms/lib/enums/MessageClassEnum.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/MessageClassEnum.ts#L20) |
| <a id="number_3"></a> `NUMBER_3` | `3` | Class 3: SIM card-based storage. | [packages/sms/lib/enums/MessageClassEnum.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/MessageClassEnum.ts#L25) |

***

### SMSStatus

Defined in: [packages/sms/lib/enums/SMSStatus.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L9)

Enumeration representing possible SMS status codes.

Defines different status codes that can be associated with SMS messages.

#### Remarks

This matches SMSErrors. Since Enums can't be joined, this is here
to help check valid statuses

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="account_not_enabled"></a> `ACCOUNT_NOT_ENABLED` | `"11"` | Account Not Enabled For HTTP: Account is not provisioned for the SMS API. | [packages/sms/lib/enums/SMSStatus.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L68) |
| <a id="barred_number"></a> `BARRED_NUMBER` | `"7"` | Barred Number: The number you're trying to send messages to is blocklisted. | [packages/sms/lib/enums/SMSStatus.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L48) |
| <a id="internal_error"></a> `INTERNAL_ERROR` | `"5"` | Internal Error: An error occurred while processing the message. | [packages/sms/lib/enums/SMSStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L38) |
| <a id="invalid_callback_url"></a> `INVALID_CALLBACK_URL` | `"23"` | Invalid Callback URL: Callback URL is too long or contains illegal characters. | [packages/sms/lib/enums/SMSStatus.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L93) |
| <a id="invalid_credentials"></a> `INVALID_CREDENTIALS` | `"4"` | Invalid Credentials: API key and/or secret are incorrect, invalid, or disabled. | [packages/sms/lib/enums/SMSStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L33) |
| <a id="invalid_message"></a> `INVALID_MESSAGE` | `"6"` | Invalid Message: The platform was unable to process the message. | [packages/sms/lib/enums/SMSStatus.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L43) |
| <a id="invalid_network_code"></a> `INVALID_NETWORK_CODE` | `"22"` | Invalid Network Code: Network code is unrecognized or doesn't match the destination. | [packages/sms/lib/enums/SMSStatus.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L88) |
| <a id="invalid_param"></a> `INVALID_PARAM` | `"3"` | Invalid Parameter: The value of one or more parameters is invalid. | [packages/sms/lib/enums/SMSStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L28) |
| <a id="invalid_sender_address"></a> `INVALID_SENDER_ADDRESS` | `"15"` | Invalid Sender Address: Using a non-authorized sender ID in the 'from' field. | [packages/sms/lib/enums/SMSStatus.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L83) |
| <a id="invalid_signature"></a> `INVALID_SIGNATURE` | `"14"` | Invalid Signature: The supplied signature could not be verified. | [packages/sms/lib/enums/SMSStatus.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L78) |
| <a id="message_too_long"></a> `MESSAGE_TOO_LONG` | `"12"` | Message Too Long: Message length exceeds the maximum allowed. | [packages/sms/lib/enums/SMSStatus.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L73) |
| <a id="missing_required_param"></a> `MISSING_REQUIRED_PARAM` | `"2"` | Missing Required Parameter: One or more required parameters are missing. | [packages/sms/lib/enums/SMSStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L23) |
| <a id="non_whitelisted_destination"></a> `NON_WHITELISTED_DESTINATION` | `"29"` | Non-Whitelisted Destination: Vonage account is in demo mode and requires whitelisted numbers. This error is returned if you attempt to send a message to a number that isn't in your pre-approved destination list. | [packages/sms/lib/enums/SMSStatus.ts:100](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L100) |
| <a id="number_deactivated"></a> `NUMBER_DEACTIVATED` | `"33"` | Number Deactivated: The number you're trying to send messages to is deactivated. | [packages/sms/lib/enums/SMSStatus.ts:110](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L110) |
| <a id="partner_account_barred"></a> `PARTNER_ACCOUNT_BARRED` | `"8"` | Partner Account Barred: Your Vonage account has been suspended. | [packages/sms/lib/enums/SMSStatus.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L53) |
| <a id="partner_quota_violation"></a> `PARTNER_QUOTA_VIOLATION` | `"9"` | Partner Quota Violation: Insufficient credit to send the message. | [packages/sms/lib/enums/SMSStatus.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L58) |
| <a id="signature_and_api_secret_disallowed"></a> `SIGNATURE_AND_API_SECRET_DISALLOWED` | `"32"` | Signature And API Secret Disallowed: A signed request may not present an API secret. | [packages/sms/lib/enums/SMSStatus.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L105) |
| <a id="success"></a> `SUCCESS` | `"0"` | Success: The message was sent successfully. | [packages/sms/lib/enums/SMSStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L13) |
| <a id="throttled"></a> `THROTTLED` | `"1"` | Throttled: Sending SMS faster than the account limit. | [packages/sms/lib/enums/SMSStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L18) |
| <a id="too_many_existing_binds"></a> `TOO_MANY_EXISTING_BINDS` | `"10"` | Too Many Existing Binds: Number of simultaneous connections exceeds account allocation. | [packages/sms/lib/enums/SMSStatus.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/SMSStatus.ts#L63) |

***

### TypeEnum

Defined in: [packages/sms/lib/enums/TypeEnum.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/TypeEnum.ts#L6)

Enumeration representing possible message types for SMS.

Defines different message types that can be associated with SMS messages.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="binary"></a> `BINARY` | `"binary"` | Binary: The message body is in binary format. | [packages/sms/lib/enums/TypeEnum.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/TypeEnum.ts#L15) |
| <a id="text"></a> `TEXT` | `"text"` | Text: The message body contains standard text. | [packages/sms/lib/enums/TypeEnum.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/TypeEnum.ts#L10) |
| <a id="unicode"></a> `UNICODE` | `"unicode"` | Unicode: The message body is URL-encoded Unicode, valid for various character sets. | [packages/sms/lib/enums/TypeEnum.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/TypeEnum.ts#L20) |

## Classes

### MessageSendAllFailure

Defined in: [packages/sms/lib/classes/Error/MessageSendAllFailure.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/MessageSendAllFailure.ts#L9)

Class representing a failure when sending all SMS messages.

Extends the SMSFailure class and is used to indicate that all SMS messages failed to send.

#### Extends

- [`SMSFailure`](./Vonage-SMS.md)

#### Constructors

##### new MessageSendAllFailure()

```ts
new MessageSendAllFailure(response): MessageSendAllFailure
```

Defined in: [packages/sms/lib/classes/Error/MessageSendAllFailure.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/MessageSendAllFailure.ts#L15)

Creates an instance of MessageSendAllFailure.

###### Parameters

###### response

[`SMSMessages`](./Vonage-SMS.md)

The response containing details about the failed SMS messages.

###### Returns

[`MessageSendAllFailure`](./Vonage-SMS.md)

###### Overrides

[`SMSFailure`](./Vonage-SMS.md)

#### Properties

##### cause?

```ts
optional cause: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### response

```ts
protected response: SMSMessages;
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L14)

The response containing details about the SMS messages.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### stack?

```ts
optional stack: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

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

[`SMSFailure`](./Vonage-SMS.md)

##### stackTraceLimit

```ts
static stackTraceLimit: number;
```

Defined in: node\_modules/@types/node/globals.d.ts:145

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

#### Methods

##### getFailedMessages()

```ts
getFailedMessages(): ErrorMessage[]
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L41)

Retrieves an array of failed messages in the response.

###### Returns

[`ErrorMessage`](./Vonage-SMS.md)[]

An array of failed messages in the response.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### getMessages()

```ts
getMessages(): ErrorMessage & SMSMessageResponse & object[]
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L32)

Retrieves an array of all messages in the response.

###### Returns

[`ErrorMessage`](./Vonage-SMS.md) & `object`[]

An array of all messages in the response.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### getResponse()

```ts
getResponse(): SMSMessages
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L52)

Retrieves the original response containing details about the SMS messages.

###### Returns

[`SMSMessages`](./Vonage-SMS.md)

The original response containing details about the SMS messages.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### getSuccessfulMessages()

```ts
getSuccessfulMessages(): Message[]
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L61)

Retrieves an array of successfully sent messages in the response.

###### Returns

[`Message`](./Vonage-SMS.md)[]

An array of successfully sent messages in the response.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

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

[`SMSFailure`](./Vonage-SMS.md)

***

### MessageSendPartialFailure

Defined in: [packages/sms/lib/classes/Error/MessageSendPartialFailure.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/MessageSendPartialFailure.ts#L9)

Class representing a partial failure when sending SMS messages.

Extends the SMSFailure class and is used to indicate that some SMS messages failed to send.

#### Extends

- [`SMSFailure`](./Vonage-SMS.md)

#### Constructors

##### new MessageSendPartialFailure()

```ts
new MessageSendPartialFailure(response): MessageSendPartialFailure
```

Defined in: [packages/sms/lib/classes/Error/MessageSendPartialFailure.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/MessageSendPartialFailure.ts#L15)

Creates an instance of MessageSendPartialFailure.

###### Parameters

###### response

[`SMSMessages`](./Vonage-SMS.md)

The response containing details about the partially failed SMS messages.

###### Returns

[`MessageSendPartialFailure`](./Vonage-SMS.md)

###### Overrides

[`SMSFailure`](./Vonage-SMS.md)

#### Properties

##### cause?

```ts
optional cause: unknown;
```

Defined in: node\_modules/typescript/lib/lib.es2022.error.d.ts:24

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### message

```ts
message: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1077

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### name

```ts
name: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1076

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### response

```ts
protected response: SMSMessages;
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L14)

The response containing details about the SMS messages.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### stack?

```ts
optional stack: string;
```

Defined in: node\_modules/typescript/lib/lib.es5.d.ts:1078

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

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

[`SMSFailure`](./Vonage-SMS.md)

##### stackTraceLimit

```ts
static stackTraceLimit: number;
```

Defined in: node\_modules/@types/node/globals.d.ts:145

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

#### Methods

##### getFailedMessages()

```ts
getFailedMessages(): ErrorMessage[]
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L41)

Retrieves an array of failed messages in the response.

###### Returns

[`ErrorMessage`](./Vonage-SMS.md)[]

An array of failed messages in the response.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### getMessages()

```ts
getMessages(): ErrorMessage & SMSMessageResponse & object[]
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L32)

Retrieves an array of all messages in the response.

###### Returns

[`ErrorMessage`](./Vonage-SMS.md) & `object`[]

An array of all messages in the response.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### getResponse()

```ts
getResponse(): SMSMessages
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L52)

Retrieves the original response containing details about the SMS messages.

###### Returns

[`SMSMessages`](./Vonage-SMS.md)

The original response containing details about the SMS messages.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

##### getSuccessfulMessages()

```ts
getSuccessfulMessages(): Message[]
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L61)

Retrieves an array of successfully sent messages in the response.

###### Returns

[`Message`](./Vonage-SMS.md)[]

An array of successfully sent messages in the response.

###### Inherited from

[`SMSFailure`](./Vonage-SMS.md)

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

[`SMSFailure`](./Vonage-SMS.md)

***

### SMS

Defined in: [packages/sms/lib/sms.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/sms.ts#L47)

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

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new SMS()

```ts
new SMS(credentials, options?): SMS
```

Defined in: packages/server-client/dist/lib/client.d.ts:35

Creates a new instance of the Client.

###### Parameters

###### credentials

The authentication credentials or an authentication instance.

[`AuthInterface`](./Vonage%20Auth/globals.md#authinterface) | [`AuthParams`](../Vonage%20Auth#authparams)

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`SMS`](./Vonage-SMS.md)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

#### Properties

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
protected optional authType: AuthenticationType = AuthenticationType.BASIC;
```

Defined in: [packages/sms/lib/sms.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/sms.ts#L51)

###### See

[Client.authType](./Vonage%20Messages#authtype)

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

##### config

```ts
protected config: ConfigParams;
```

Defined in: packages/server-client/dist/lib/client.d.ts:28

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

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

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Defined in: packages/server-client/dist/lib/client.d.ts:43

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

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

##### send()

```ts
send(params?): Promise<SMSMessages>
```

Defined in: [packages/sms/lib/sms.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/sms.ts#L71)

Sends an SMS message using the legacy Vonage SMS API.

###### Parameters

###### params?

[`SMSParams`](./Vonage-SMS.md)

The parameters for the SMS message.

###### Returns

`Promise`\<[`SMSMessages`](./Vonage-SMS.md)\>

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

##### verifySignature()

```ts
verifySignature(
   signature, 
   params, 
   signatureSecret, 
   algorithm): boolean
```

Defined in: [packages/sms/lib/sms.ts:132](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/sms.ts#L132)

Verifies the signature of a request using the specified algorithm and signature secret.

###### Parameters

###### signature

`string`

The signature to be verified.

###### params

`Record`\<`string`, `string`\>

The request parameters used to generate the signature.

###### signatureSecret

`string`

The secret key used for generating the signature.

###### algorithm

[`AlgorithmTypes`](./Vonage%20Auth#algorithmtypes)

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

***

### SMSFailure

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L10)

Class representing a failure response when sending SMS messages.

Extends the built-in Error class and provides methods for accessing and handling failed SMS messages.

#### Extends

- `Error`

#### Extended by

- [`MessageSendAllFailure`](./Vonage-SMS.md)
- [`MessageSendPartialFailure`](./Vonage-SMS.md)

#### Constructors

##### new SMSFailure()

```ts
new SMSFailure(message, response): SMSFailure
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L22)

Creates an instance of SMSFailure.

###### Parameters

###### message

`string`

The error message.

###### response

[`SMSMessages`](./Vonage-SMS.md)

The response containing details about the SMS messages.

###### Returns

[`SMSFailure`](./Vonage-SMS.md)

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

##### response

```ts
protected response: SMSMessages;
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L14)

The response containing details about the SMS messages.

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

##### getFailedMessages()

```ts
getFailedMessages(): ErrorMessage[]
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L41)

Retrieves an array of failed messages in the response.

###### Returns

[`ErrorMessage`](./Vonage-SMS.md)[]

An array of failed messages in the response.

##### getMessages()

```ts
getMessages(): ErrorMessage & SMSMessageResponse & object[]
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L32)

Retrieves an array of all messages in the response.

###### Returns

[`ErrorMessage`](./Vonage-SMS.md) & `object`[]

An array of all messages in the response.

##### getResponse()

```ts
getResponse(): SMSMessages
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L52)

Retrieves the original response containing details about the SMS messages.

###### Returns

[`SMSMessages`](./Vonage-SMS.md)

The original response containing details about the SMS messages.

##### getSuccessfulMessages()

```ts
getSuccessfulMessages(): Message[]
```

Defined in: [packages/sms/lib/classes/Error/SMSFailure.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/classes/Error/SMSFailure.ts#L61)

Retrieves an array of successfully sent messages in the response.

###### Returns

[`Message`](./Vonage-SMS.md)[]

An array of successfully sent messages in the response.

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

## Type Aliases

### DeliveryReceipt

```ts
type DeliveryReceipt = object;
```

Defined in: [packages/sms/lib/types/Responses/DeliveryReceipt.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/Responses/DeliveryReceipt.ts#L6)

Interface representing a delivery receipt for an SMS message.

Describes the structure of a delivery receipt containing information about the message's delivery status.

#### Type declaration

##### apiKey?

```ts
optional apiKey: string;
```

The API key that sent the SMS (optional).

##### clientRef?

```ts
optional clientRef: string;
```

Your client reference for the message (optional).

##### errCode?

```ts
optional errCode: string;
```

The status of the request (optional).

##### messageId?

```ts
optional messageId: string;
```

The Vonage ID for this message (optional).

##### messageTimestamp?

```ts
optional messageTimestamp: string;
```

The time when Vonage started to push this Delivery Receipt to your webhook endpoint (optional).

##### msisdn?

```ts
optional msisdn: string;
```

The recipient's phone number in E.164 format (optional).

##### networkCode?

```ts
optional networkCode: string;
```

The Mobile Country Code Mobile Network Code (MCCMNC) of the carrier (optional).

##### nonce?

```ts
optional nonce: string;
```

A random string forming part of the signed set of parameters for validation (optional).

##### price?

```ts
optional price: string;
```

The cost of the message (optional).

##### scts?

```ts
optional scts: string;
```

When the Delivery Receipt was received from the carrier in YYMMDDHHMM format (optional).

##### sig?

```ts
optional sig: string;
```

The hash of the request parameters, a timestamp, and the signature secret (optional).

##### status?

```ts
optional status: string;
```

A code explaining the message's delivery status (optional).

##### timestamp?

```ts
optional timestamp: string;
```

A Unix timestamp representation of 'messageTimestamp' (optional).

##### to?

```ts
optional to: string;
```

The SenderID set in the 'from' field of the request (optional).

***

### ErrorMessage

```ts
type ErrorMessage = object;
```

Defined in: [packages/sms/lib/types/ErrorMessage.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/ErrorMessage.ts#L6)

Interface representing an error message.

Describes the structure of an error message containing status and error text.

#### Type declaration

##### errorText?

```ts
optional errorText: string;
```

The error text providing details about the error (optional).

##### status?

```ts
optional status: string;
```

The status code indicating the error (optional).

***

### InboundMessage

```ts
type InboundMessage = object;
```

Defined in: [packages/sms/lib/types/InboundMessage.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/InboundMessage.ts#L8)

Interface representing an inbound SMS message.

Describes the structure of an inbound SMS message, including its properties and details.

#### Type declaration

##### api-key

```ts
api-key: string;
```

The Vonage API Key of the receiving account.

##### concat

```ts
concat: string;
```

Indicates whether this is a concatenated message.

##### concat-part

```ts
concat-part: string;
```

The number of this part in the concatenated message.

##### concat-ref

```ts
concat-ref: string;
```

The transaction reference for concatenated messages.

##### concat-total

```ts
concat-total: string;
```

The total number of parts in this concatenated message.

##### data

```ts
data: string;
```

The content of this message, if the type is binary.

##### keyword

```ts
keyword: string;
```

The first word in the message body, converted to uppercase.

##### message-timestamp

```ts
message-timestamp: string;
```

The time when Vonage started to push this Inbound SMS to your webhook endpoint.

##### messageId

```ts
messageId: string;
```

The unique ID of the inbound message.

##### msisdn

```ts
msisdn: string;
```

The phone number that this inbound message was sent from in E.164 format.

##### nonce

```ts
nonce: string;
```

A random string that forms part of the signed set of parameters for validation.

##### text

```ts
text: string;
```

The message body for this inbound message.

##### timestamp

```ts
timestamp: string;
```

A Unix timestamp representation of 'message-timestamp'.

##### to

```ts
to: string;
```

The phone number the message was sent to (virtual number) in E.164 format.

##### type

```ts
type: TypeEnum | string;
```

The format of the message body.

##### udh

```ts
udh: string;
```

The hex encoded User Data Header, if the type is binary.

***

### Message

```ts
type Message = SMSMessageResponse & object;
```

Defined in: [packages/sms/lib/types/Message.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/Message.ts#L8)

Type representing an SMS message.

Extends the structure of an SMS message response and includes additional optional properties.

#### Type declaration

##### accountRef?

```ts
optional accountRef: string;
```

An optional string used to identify separate accounts using the SMS endpoint for billing purposes (optional).

##### clientRef?

```ts
optional clientRef: string;
```

Your client reference for the message (optional).

##### messageId?

```ts
optional messageId: string;
```

The unique ID of the SMS message (optional).

##### messagePrice?

```ts
optional messagePrice: string;
```

The estimated cost of the SMS message (optional).

##### remainingBalance?

```ts
optional remainingBalance: string;
```

Your estimated remaining balance after sending the SMS (optional).

***

### ~~SendSMSResponse~~

```ts
type SendSMSResponse = SMSResponse;
```

Defined in: [packages/sms/lib/types/Responses/SendSMSResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/Responses/SendSMSResponse.ts#L10)

Deprecated type alias for `SMSResponse`.

Please use `SMSResponse` instead.

#### Deprecated

Use `SMSResponse` instead.

***

### ~~SMSEmptyResponse~~

```ts
type SMSEmptyResponse = object;
```

Defined in: [packages/sms/lib/types/Responses/SMSEmptyResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/Responses/SMSEmptyResponse.ts#L6)

Deprecated interface for an empty SMS response.

#### Type declaration

##### ~~errorCode?~~

```ts
optional errorCode: string;
```

The error code, if applicable (optional).

##### ~~errorCodeLabel?~~

```ts
optional errorCodeLabel: string;
```

A label for the error code, if provided (optional).

#### Deprecated

There is no substitution for this interface.

***

### ~~SMSGeneralResponse~~

```ts
type SMSGeneralResponse = SMSResponse;
```

Defined in: [packages/sms/lib/types/Responses/SMSGeneralResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/Responses/SMSGeneralResponse.ts#L10)

Deprecated type alias for `SMSResponse`.

Please use `SMSResponse` instead.

#### Deprecated

Use `SMSResponse` instead.

***

### SMSMessageResponse

```ts
type SMSMessageResponse = object;
```

Defined in: [packages/sms/lib/types/Responses/SMSMessageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/Responses/SMSMessageResponse.ts#L7)

Interface representing an SMS message response.

Describes the structure of a response containing information about an SMS message's status and details.

#### Type declaration

##### account-ref?

```ts
optional account-ref: string;
```

An optional string used to identify separate accounts using the SMS endpoint for billing purposes (optional).

##### client-ref?

```ts
optional client-ref: string;
```

Your client reference for the message (optional).

##### message-id

```ts
message-id: string;
```

The unique ID of the SMS message.

##### message-price

```ts
message-price: string;
```

The estimated cost of the SMS message.

##### network

```ts
network: string;
```

The estimated ID of the network of the recipient.

##### remaining-balance

```ts
remaining-balance: string;
```

Your estimated remaining balance after sending the SMS.

##### status

```ts
status: SMSStatus;
```

The status of the SMS message.

##### to

```ts
to: string;
```

The recipient's phone number in E.164 format.

***

### SMSMessages

```ts
type SMSMessages = SMSResponse & object;
```

Defined in: [packages/sms/lib/types/SMSMessages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/SMSMessages.ts#L13)

Interface representing an SMS response containing multiple messages, including errors.

Extends the structure of an SMS response and includes additional properties for message count
and an array of messages, which can include both valid messages and error messages.

#### Type declaration

##### messageCount

```ts
messageCount: number;
```

The count of messages included in the response.

##### messages

```ts
messages: Message & ErrorMessage[];
```

An array of messages, which can include both valid messages and error messages.

***

### SMSParams

```ts
type SMSParams = object;
```

Defined in: [packages/sms/lib/types/SMSParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/SMSParams.ts#L9)

Type representing parameters for sending an SMS.

Describes the structure of parameters that can be used when sending an SMS, including sender, recipient,
message content, and additional options.

#### Type declaration

##### accountRef?

```ts
optional accountRef: string;
```

An optional string used to identify separate accounts using the SMS endpoint for billing purposes (optional).

##### body?

```ts
optional body: string;
```

The binary body of the message (optional).

##### callback?

```ts
optional callback: string;
```

The webhook callback URL for receiving delivery receipts (optional).

##### clientRef?

```ts
optional clientRef: string;
```

Your client reference for the message (optional).

##### contentId?

```ts
optional contentId: string;
```

An optional content ID for regulatory requirements (optional).

##### entityId?

```ts
optional entityId: string;
```

An optional entity ID for regulatory requirements (optional).

##### from

```ts
from: string;
```

The sender's phone number or name.

##### messageClass?

```ts
optional messageClass: MessageClassEnum;
```

The message class (optional).

##### protocolId?

```ts
optional protocolId: number;
```

The protocol identifier for binary messages (optional).

##### statusReportReq?

```ts
optional statusReportReq: boolean;
```

Indicates if a delivery receipt is requested (optional).

##### text?

```ts
optional text: string;
```

The text content of the SMS message (optional).

##### title?

```ts
optional title: string;
```

The title of the message (optional).

##### to

```ts
to: string;
```

The recipient's phone number in E.164 format.

##### ttl?

```ts
optional ttl: number;
```

The time-to-live (TTL) duration in milliseconds for delivery attempts (optional).

##### type?

```ts
optional type: TypeEnum;
```

The format of the message body (optional).

##### udh?

```ts
optional udh: string;
```

The User Data Header (UDH) for binary messages (optional).

##### url?

```ts
optional url: string;
```

The URL for WAP Push messages (optional).

##### validity?

```ts
optional validity: string;
```

The validity period of the message (optional).

***

### SMSRequestBody

```ts
type SMSRequestBody = object;
```

Defined in: [packages/sms/lib/types/Requests/SMSRequestBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/Requests/SMSRequestBody.ts#L8)

Interface representing the request body for sending an SMS.

Describes the structure of the request body used when sending an SMS message.

#### Type declaration

##### body?

```ts
optional body: string;
```

Hex-encoded binary data (optional).

##### callback?

```ts
callback?: string;
```

The webhook endpoint for the delivery receipt (optional).

##### client\_ref?

```ts
client_ref?: string;
```

Your own reference for the message (optional).

##### client-ref?

```ts
optional client-ref: string;
```

Your own reference for the message (optional).

##### content-id?

```ts
optional content-id: string;
```

A string parameter for regulatory requirements (optional).

##### entity-id?

```ts
optional entity-id: string;
```

A string parameter for regulatory requirements (optional).

##### from

```ts
from: string;
```

The Alphanumeric senderID (if supported for the destination) or virtual number (specified in E.164 format) that
the SMS is being sent from.

##### message\_class?

```ts
message_class?: number;
```

The Data Coding Scheme value of the message (optional).

##### message-class?

```ts
optional message-class: MessageClassEnum;
```

The Data Coding Scheme value of the message (optional).

##### protocol-id?

```ts
optional protocol-id: number;
```

The value of the protocol identifier to use (optional).

##### status-report-req?

```ts
optional status-report-req: boolean;
```

Boolean indicating if a Delivery Receipt is requested (optional).

##### text?

```ts
optional text: string;
```

The body of the message being sent (optional).

##### to

```ts
to: string;
```

The recipient's phone number in E.164 format.

##### ttl?

```ts
ttl?: number;
```

The duration in milliseconds for delivery attempts (optional).

##### type?

```ts
type?: TypeEnum;
```

The format of the message body (optional).

##### udh?

```ts
udh?: string;
```

Custom Hex-encoded User Data Header (optional).

***

### SMSResponse

```ts
type SMSResponse = object;
```

Defined in: [packages/sms/lib/types/Responses/SMSResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/types/Responses/SMSResponse.ts#L9)

Interface representing an SMS response.

Describes the structure of a response containing information about SMS messages or error messages.

#### Type declaration

##### message-count

```ts
message-count: number;
```

The count of messages included in the response.

##### messages

```ts
messages: 
  | SMSMessageResponse[]
  | SMSErrorMessageResponse[];
```

An array of SMS message responses or SMS error message responses.

## Variables

### COLLECTION\_FORMATS

```ts
const COLLECTION_FORMATS: object;
```

Defined in: [packages/sms/lib/enums/CollectionFormats.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/afca812b29409e72979ef0b854102bbf14848c3e/packages/sms/lib/enums/CollectionFormats.ts#L6)

Collection Formats for API Parameter Serialization.

Defines various collection formats used for serializing API parameters.

#### Type declaration

##### csv

```ts
csv: string = ',';
```

Comma-separated values collection format.

##### pipes

```ts
pipes: string = '|';
```

Pipe-separated values collection format.

##### ssv

```ts
ssv: string = ' ';
```

Space-separated values collection format.

##### tsv

```ts
tsv: string = '\t';
```

Tab-separated values collection format.
