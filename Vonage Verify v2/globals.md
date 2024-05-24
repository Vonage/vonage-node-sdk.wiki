[**Vonage Verify v2**](index.md) • **Docs**

***

[Documentation](../packages.md) / Vonage Verify v2

# Vonage Verify v2

## Enumerations

### Channels

Enum representing different communication channels for verification.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `EMAIL` | `"email"` | Email channel for verification. |
| `SMS` | `"sms"` | SMS channel for verification. |
| `VOICE` | `"voice"` | Voice channel for verification. |
| `WHATSAPP` | `"whatsapp"` | WhatsApp channel for verification. |
| `WHATSAPP_INTERACTIVE` | `"whatsapp_interactive"` | Interactive WhatsApp channel for verification. |

***

### EventStatus

Enum representing the status of an event in the verification process.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `COMPLETED` | `"completed"` | The event has been completed successfully. |
| `FAILED` | `"failed"` | The event has failed. |
| `REJECTED` | `"rejected"` | The event has been rejected. |
| `USER_REJECTED` | `"user_rejected"` | The user has rejected the event. |

***

### RequestStatus

Enum representing the status of a verification request.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `COMPLETED` | `"completed"` | The verification request has been completed successfully. |
| `EXPIRED` | `"expired"` | The verification request has expired. |
| `FAILED` | `"failed"` | The verification request has failed. |

***

### RequestWorkflowStatus

Enum representing the status of a verification request workflow step.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `COMPLETED` | `"completed"` | The workflow step has been completed successfully. |
| `EXPIRED` | `"expired"` | The workflow step has expired. |
| `FAILED` | `"failed"` | The workflow step has failed. |
| `UNUSED` | `"unused"` | The workflow step is unused. |
| `USER_REJECTED` | `"user_rejected"` | The user has rejected the workflow step. |

***

### SilenAuthStatus

Enum representing the status of Silent Authentication.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `ACTION_PENDING` | `"action_pending"` | An action is pending for Silent Authentication. |
| `COMPLETED` | `"completed"` | Silent Authentication has been completed successfully. |
| `EXPIRED` | `"expired"` | Silent Authentication has expired. |
| `FAILED` | `"failed"` | Silent Authentication has failed. |
| `USER_REJECTED` | `"user_rejected"` | The user has rejected Silent Authentication. |

***

### SilentAuthChannel

Enum representing the Silent Authentication channel.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `SILENT_AUTH` | `"silent_auth"` | Silent Authentication channel for verification. |

***

### VerifyLocale

Enum representing different locales for verification.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `DE_DE` | `"de-de"` | German (Germany) locale. |
| `EN_GB` | `"en-gb"` | English (United Kingdom) locale. |
| `EN_US` | `"en-us"` | English (United States) locale. |
| `ES_ES` | `"es-es"` | Spanish (Spain) locale. |
| `ES_MX` | `"es-mx"` | Spanish (Mexico) locale. |
| `ES_US` | `"es-us"` | Spanish (United States) locale. |
| `FR_FR` | `"fr-fr"` | French (France) locale. |
| `HI_IN` | `"hi-in"` | Hindi (India) locale. |
| `ID_ID` | `"id-id"` | Indonesian (Indonesia) locale. |
| `IT_IT` | `"it-it"` | Italian (Italy) locale. |
| `PT_BR` | `"pt-br"` | Portuguese (Brazil) locale. |
| `PT_PT` | `"pt-pt"` | Portuguese (Portugal) locale. |
| `RU_RU` | `"ru-ru"` | Russian (Russia) locale. |

## Classes

### Verify2

A class for interacting with the Vonage Verify API (Version 2).

#### Extends

- [`Client`](../Vonage%20Server%20Client/globals.md#client)

#### Constructors

##### new Verify2()

```ts
new Verify2(credentials, options?): Verify2
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/globals.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/globals.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Verify2`](globals.md#verify2)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client/globals.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client/globals.md#auth)

###### Source

server-client/dist/client.d.ts:19

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.JWT;
```

The authentication type used for this client (JWT).

###### Overrides

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client/globals.md#authtype)

###### Source

[verify2/lib/verify2.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/verify2.ts#L16)

##### config

```ts
protected config: ConfigParams;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client/globals.md#config)

###### Source

server-client/dist/client.d.ts:23

##### transformers

```ts
static transformers: __module;
```

Static property containing utility transformers.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client/globals.md#transformers)

###### Source

server-client/dist/client.d.ts:11

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client/globals.md#addauthenticationtorequest)

###### Source

server-client/dist/client.d.ts:37

##### cancel()

```ts
cancel(requestId): Promise<boolean>
```

Cancels a verification request.

###### Parameters

• **requestId**: `string`

The ID of the verification request to cancel.

###### Returns

`Promise`\<`boolean`\>

`true` if the cancellation was successful.

###### Source

[verify2/lib/verify2.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/verify2.ts#L59)

##### checkCode()

```ts
checkCode(requestId, code): Promise<string>
```

Checks a verification code against a verification request.

###### Parameters

• **requestId**: `string`

The ID of the verification request.

• **code**: `string`

The verification code to check.

###### Returns

`Promise`\<`string`\>

The status of the verification code check.

###### Source

[verify2/lib/verify2.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/verify2.ts#L43)

##### newRequest()

```ts
newRequest(params): Promise<Request>
```

Creates a new verification request.

###### Parameters

• **params**: [`VerificationRequestParams`](globals.md#verificationrequestparams)

The parameters for the
 verification request.

###### Returns

`Promise`\<[`Request`](globals.md#request)\>

A `Request` object containing the request ID.

###### Source

[verify2/lib/verify2.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/verify2.ts#L25)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Parses the response based on its content type.

###### Type parameters

• **T**

The expected type of the parsed response data.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The request options.

• **response**: `Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`parseResponse`](../Vonage%20Server%20Client/globals.md#parseresponse)

###### Source

server-client/dist/client.d.ts:134

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

Prepares the body for the request based on the content type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`prepareBody`](../Vonage%20Server%20Client/globals.md#preparebody)

###### Source

server-client/dist/client.d.ts:124

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`prepareRequest`](../Vonage%20Server%20Client/globals.md#preparerequest)

###### Source

server-client/dist/client.d.ts:117

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Sends a DELETE request to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client/globals.md#senddeleterequest)

###### Source

server-client/dist/client.d.ts:44

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request with form data to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client/globals.md#sendformsubmitrequest)

###### Source

server-client/dist/client.d.ts:52

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Sends a GET request to the specified URL with optional query parameters.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendGetRequest`](../Vonage%20Server%20Client/globals.md#sendgetrequest)

###### Source

server-client/dist/client.d.ts:60

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PATCH request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client/globals.md#sendpatchrequest)

###### Source

server-client/dist/client.d.ts:70

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendPostRequest`](../Vonage%20Server%20Client/globals.md#sendpostrequest)

###### Source

server-client/dist/client.d.ts:80

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PUT request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendPutRequest`](../Vonage%20Server%20Client/globals.md#sendputrequest)

###### Source

server-client/dist/client.d.ts:90

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendRequest`](../Vonage%20Server%20Client/globals.md#sendrequest)

###### Source

server-client/dist/client.d.ts:110

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type parameters

• **T**

###### Parameters

• **method**: `POST` \| `PUT` \| `PATCH`

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client/globals.md#sendrequestwithdata)

###### Source

server-client/dist/client.d.ts:101

## Type Aliases

### CheckCodeRequest

```ts
type CheckCodeRequest: object;
```

Represents a request to check a code against a verification request.

#### Type declaration

##### code

```ts
code: string;
```

The code to be checked against the verification request.

#### Source

[verify2/lib/types/checkCodeRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/checkCodeRequest.ts#L4)

***

### CheckRequestResponse

```ts
type CheckRequestResponse: object;
```

Represents the response for checking a code against a verification request.

#### Type declaration

##### request\_id

```ts
request_id: string;
```

The ID of the verification request.

##### status

```ts
status: string;
```

The status of the verification request.

#### Source

[verify2/lib/types/checkRequestResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/checkRequestResponse.ts#L4)

***

### EmailWorkflow

```ts
type EmailWorkflow: object;
```

Represents a workflow for sending a verification code via email.

#### Type declaration

##### channel

```ts
channel: Channels.EMAIL;
```

The communication channel for sending the verification code.

##### from?

```ts
optional from: string;
```

(Optional) The sender's email address for the verification email.

##### to

```ts
to: string;
```

The recipient's email address where the verification code will be sent.

#### Source

[verify2/lib/types/emailWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/emailWorkflow.ts#L6)

***

### EventCallback

```ts
type EventCallback: object;
```

Represents an event callback received for a verification request.

#### Type declaration

##### channel

```ts
channel: Channels;
```

The communication channel for the verification request.

##### client\_ref?

```ts
optional client_ref: string;
```

(Optional) The client reference given in the original Verify request.

##### finalized\_at

```ts
finalized_at: string;
```

The date and time when the verification request was completed
in ISO 8601 format.

##### request\_id

```ts
request_id: string;
```

The ID of the verification request associated with the event.

##### status

```ts
status: EventStatus;
```

The status of the event.

##### triggerd\_at

```ts
triggerd_at: string;
```

The date and time when the event was triggered in ISO 8601 format.

##### type

```ts
type: string;
```

The type of response for the event.

#### Source

[verify2/lib/types/eventCallback.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/eventCallback.ts#L6)

***

### Request

```ts
type Request: object;
```

Represents a request object with a unique request ID.

#### Type declaration

##### checkUrl?

```ts
optional checkUrl: string;
```

The URL to check the status of the request.

##### requestId

```ts
requestId: string;
```

The unique identifier for the request.

#### Source

[verify2/lib/types/request.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/request.ts#L4)

***

### RequestStatusCallback

```ts
type RequestStatusCallback: object;
```

Represents a callback received for the status update of a
verification request.

#### Type declaration

##### channel\_timeout

```ts
channel_timeout: number;
```

The number of seconds before the current step in the verification
request times out.

##### request\_id

```ts
request_id: string;
```

The ID of the verification request associated with the callback.

##### status

```ts
status: RequestStatus;
```

The status of the verification request.

##### submitted\_at

```ts
submitted_at: string;
```

The date and time when the verification request was submitted
in ISO 8601 format.

##### type

```ts
type: string;
```

The type of response for the callback.

##### workflow

```ts
workflow: RequestStatusCallbackWorkflow[];
```

An array of workflow details for the verification request.

#### Source

[verify2/lib/types/requestStatusCallback.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/requestStatusCallback.ts#L8)

***

### RequestStatusCallbackWorkflow

```ts
type RequestStatusCallbackWorkflow: object;
```

Represents a workflow step within a verification request's status callback.

#### Type declaration

##### channel

```ts
channel: Channels;
```

The communication channel associated with this workflow step.

##### initiated\_at

```ts
initiated_at: string;
```

The date and time when this workflow step was initiated in ISO 8601 format.

##### status

```ts
status: RequestWorkflowStatus;
```

The status of this workflow step within the verification request.

#### Source

[verify2/lib/types/requestStatusCallbackWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/requestStatusCallbackWorkflow.ts#L6)

***

### SMSWorkflow

```ts
type SMSWorkflow: object;
```

Represents a workflow for sending a verification code via SMS.

#### Type declaration

##### appHash?

```ts
optional appHash: string;
```

(Optional) An application-specific hash value for the SMS workflow.

##### channel

```ts
channel: Channels.SMS;
```

The communication channel for sending the verification code.

##### contentId?

```ts
optional contentId: string;
```

Optional value corresponding to a TemplateID for SMS delivery using Indian Carriers

##### entityId?

```ts
optional entityId: string;
```

Optional PEID required for SMS delivery using Indian Carriers

##### from?

```ts
optional from: string;
```

An optional sender number, in the E.164 format.
Don't use a leading + or 00 when entering a phone number, start with the
country code, for example, 447700900000.

###### Remarks

If no from number is given, the request will default to the brand.

##### to

```ts
to: string;
```

The recipient's phone number where the verification code will be sent,
in the E.164 format.

#### Source

[verify2/lib/types/smsWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/smsWorkflow.ts#L6)

***

### SMSWorkflowRequest

```ts
type SMSWorkflowRequest: object & Omit<SMSWorkflow, "appHash">;
```

#### Type declaration

##### app\_hash?

```ts
optional app_hash: string;
```

##### content\_id?

```ts
optional content_id: string;
```

##### entity\_id?

```ts
optional entity_id: string;
```

#### Source

[verify2/lib/types/verifcationRequest.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/verifcationRequest.ts#L9)

***

### SilenAuthChannel

```ts
type SilenAuthChannel: SilentAuthChannel;
```

Type alias for the Silent Authentication channel.

#### Source

[verify2/lib/enums/channels.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/enums/channels.ts#L44)

***

### SilentAuthCallback

```ts
type SilentAuthCallback: object;
```

Represents a callback received for Silent Authentication.

#### Type declaration

##### action

```ts
action: object;
```

Information about the action in the Silent Authentication event.

##### action.check\_url

```ts
check_url: string;
```

The URL for Silent Authentication Verify workflow completion.

##### action.type

```ts
type: "check";
```

The type of action, which is 'check' for Silent Authentication.

##### channel

```ts
channel: SilentAuthChannel.SILENT_AUTH;
```

The communication channel for Silent Authentication (always 'silent_auth').

##### request\_id

```ts
request_id: string;
```

The ID of the Silent Authentication request associated with the callback.

##### status

```ts
status: SilenAuthStatus;
```

The status of the Silent Authentication event.

##### triggerd\_at

```ts
triggerd_at: string;
```

The date and time when the Silent Authentication event was triggered
in ISO 8601 format.

##### type

```ts
type: string;
```

The type of response for the Silent Authentication event.

#### Source

[verify2/lib/types/silentAuthCallback.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/silentAuthCallback.ts#L6)

***

### SilentAuthWorkflow

```ts
type SilentAuthWorkflow: object;
```

Represents a workflow for Silent Authentication.

#### Type declaration

##### channel

```ts
channel: SilentAuthChannel;
```

The communication channel for Silent Authentication.

##### redirectUrl

```ts
redirectUrl: string;
```

The redirect URL for Silent Authentication.

##### to

```ts
to: string;
```

The target identifier for Silent Authentication.

#### Source

[verify2/lib/types/silentAuthWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/silentAuthWorkflow.ts#L6)

***

### SilentAuthWorkflowRequest

```ts
type SilentAuthWorkflowRequest: object & Omit<SilentAuthWorkflow, "redirectUrl">;
```

#### Type declaration

##### redirect\_url

```ts
redirect_url: string;
```

#### Source

[verify2/lib/types/verifcationRequest.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/verifcationRequest.ts#L17)

***

### VerificationRequest

```ts
type VerificationRequest: object;
```

Represents a verification request for sending verification codes via
different communication channels.

#### Type declaration

##### brand

```ts
brand: string;
```

The brand associated with the verification request.

##### channel\_timeout?

```ts
optional channel_timeout: number;
```

(Optional) The timeout duration for the verification channel in seconds.

##### client\_ref?

```ts
optional client_ref: string;
```

(Optional) The client reference associated with the verification request.

##### code?

```ts
optional code: string;
```

(Optional) The verification code to be sent.

##### code\_length?

```ts
optional code_length: 
  | 4
  | 5
  | 6
  | 7
  | 8
  | 9
  | 10;
```

(Optional) The length of the verification code, if not provided,
defaults to 4 digits.

##### fraud\_check?

```ts
optional fraud_check: boolean;
```

(Optional) Indicates whether fraud checking is enabled for the
verification request.

##### locale?

```ts
optional locale: VerifyLocale | string;
```

(Optional) The locale for the verification request.

##### workflow

```ts
workflow: (
  | EmailWorkflow
  | SMSWorkflowRequest
  | SilentAuthWorkflowRequest
  | VoiceWorkflow
  | WhatsAppInteractiveWorkflow
  | WhatsAppWorkflow)[];
```

An array of workflow configurations for sending verification codes via
different channels. Each element in the array corresponds to a specific
channel workflow.

#### Source

[verify2/lib/types/verifcationRequest.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/verifcationRequest.ts#L24)

***

### VerificationRequestParams

```ts
type VerificationRequestParams: object;
```

Represents parameters for creating a verification request for sending
verification codes via different communication channels.

#### Type declaration

##### brand

```ts
brand: string;
```

The brand associated with the verification request.

##### channelTimeout?

```ts
optional channelTimeout: number;
```

(Optional) The timeout duration for the verification channel in seconds.

##### clientRef?

```ts
optional clientRef: string;
```

(Optional) The client reference associated with the verification request.

##### code?

```ts
optional code: string;
```

(Optional) The verification code to be sent.

##### codeLength?

```ts
optional codeLength: 
  | 4
  | 5
  | 6
  | 7
  | 8
  | 9
  | 10;
```

(Optional) The length of the verification code, if not provided,
defaults to 4 digits.

##### fraudCheck?

```ts
optional fraudCheck: boolean;
```

(Optional) Indicates whether fraud checking is enabled for the
verification request.

##### locale?

```ts
optional locale: VerifyLocale | string;
```

(Optional) The locale for the verification request.

##### workflow

```ts
workflow: (
  | EmailWorkflow
  | SMSWorkflow
  | SilentAuthWorkflow
  | VoiceWorkflow
  | WhatsAppInteractiveWorkflow
  | WhatsAppWorkflow)[];
```

An array of workflow configurations for sending verification codes via
different channels. Each element in the array corresponds to a specific
channel workflow.

#### Source

[verify2/lib/types/verifcationRequestParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/verifcationRequestParams.ts#L13)

***

### VerificationResponse

```ts
type VerificationResponse: object;
```

Represents a response for a verification request.

#### Type declaration

##### check\_url?

```ts
optional check_url: string;
```

The URL for checking the status of the verification request.

##### request\_id

```ts
request_id: string;
```

The unique identifier for the verification request.

#### Source

[verify2/lib/types/verificationResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/verificationResponse.ts#L4)

***

### VerifyErrors

```ts
type VerifyErrors: object & GenericErrors;
```

Type representing possible errors related to verification requests.

#### Type declaration

##### CONFLICT

```ts
CONFLICT: "conflict";
```

Indicates a conflict error in the verification request.

##### EXPIRED

```ts
EXPIRED: "expired";
```

Indicates that the verification request has expired.

#### Source

[verify2/lib/enums/verifyErrors.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/enums/verifyErrors.ts#L6)

***

### VoiceWorkflow

```ts
type VoiceWorkflow: object;
```

Represents a workflow for sending a verification code via voice call.

#### Type declaration

##### channel

```ts
channel: Channels.VOICE;
```

The communication channel for sending the verification code.

##### to

```ts
to: string;
```

The recipient's phone number where the verification code will be sent,
in the E.164 format.

#### Source

[verify2/lib/types/voiceWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/voiceWorkflow.ts#L6)

***

### WhatsAppInteractiveWorkflow

```ts
type WhatsAppInteractiveWorkflow: object;
```

Represents a workflow for sending a verification code via interactive
WhatsApp.

#### Type declaration

##### channel

```ts
channel: Channels.WHATSAPP_INTERACTIVE;
```

The communication channel for sending the verification code.

##### to

```ts
to: string;
```

The recipient's phone number where the verification code will be sent,
typically in the E.164 format.

#### Source

[verify2/lib/types/whatsAppInteractiveWorkflow.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/whatsAppInteractiveWorkflow.ts#L7)

***

### WhatsAppWorkflow

```ts
type WhatsAppWorkflow: object;
```

Represents a workflow for sending a verification code via WhatsApp.

#### Type declaration

##### channel

```ts
channel: Channels.WHATSAPP;
```

The communication channel for sending the verification code.

##### from?

```ts
optional from: string;
```

(Optional) The sender's phone number or identifier for the WhatsApp
message.

##### to

```ts
to: string;
```

The recipient's phone number where the verification code will be sent,
typically in the E.164 format.

#### Source

[verify2/lib/types/whatsAppWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/verify2/lib/types/whatsAppWorkflow.ts#L6)
