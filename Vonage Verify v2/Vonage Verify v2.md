[**Vonage Verify v2**](index.md) • **Docs**

***

[Documentation](./HOME) / Vonage Verify v2

# Vonage Verify v2

## Enumerations

### Channels

Enum representing different communication channels for verification.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `EMAIL` | `"email"` | Email channel for verification. | [verify2/lib/enums/channels.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/channels.ts#L28) |
| `SMS` | `"sms"` | SMS channel for verification. | [verify2/lib/enums/channels.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/channels.ts#L8) |
| `VOICE` | `"voice"` | Voice channel for verification. | [verify2/lib/enums/channels.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/channels.ts#L23) |
| `WHATSAPP` | `"whatsapp"` | WhatsApp channel for verification. | [verify2/lib/enums/channels.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/channels.ts#L13) |
| `WHATSAPP_INTERACTIVE` | `"whatsapp_interactive"` | Interactive WhatsApp channel for verification. | [verify2/lib/enums/channels.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/channels.ts#L18) |

***

### EventStatus

Enum representing the status of an event in the verification process.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `COMPLETED` | `"completed"` | The event has been completed successfully. | [verify2/lib/enums/eventStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/eventStatus.ts#L8) |
| `FAILED` | `"failed"` | The event has failed. | [verify2/lib/enums/eventStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/eventStatus.ts#L13) |
| `REJECTED` | `"rejected"` | The event has been rejected. | [verify2/lib/enums/eventStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/eventStatus.ts#L23) |
| `USER_REJECTED` | `"user_rejected"` | The user has rejected the event. | [verify2/lib/enums/eventStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/eventStatus.ts#L18) |

***

### RequestStatus

Enum representing the status of a verification request.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `COMPLETED` | `"completed"` | The verification request has been completed successfully. | [verify2/lib/enums/requestStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/requestStatus.ts#L8) |
| `EXPIRED` | `"expired"` | The verification request has expired. | [verify2/lib/enums/requestStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/requestStatus.ts#L18) |
| `FAILED` | `"failed"` | The verification request has failed. | [verify2/lib/enums/requestStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/requestStatus.ts#L13) |

***

### RequestWorkflowStatus

Enum representing the status of a verification request workflow step.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `COMPLETED` | `"completed"` | The workflow step has been completed successfully. | [verify2/lib/enums/requestWorkflowsStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L13) |
| `EXPIRED` | `"expired"` | The workflow step has expired. | [verify2/lib/enums/requestWorkflowsStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L23) |
| `FAILED` | `"failed"` | The workflow step has failed. | [verify2/lib/enums/requestWorkflowsStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L18) |
| `UNUSED` | `"unused"` | The workflow step is unused. | [verify2/lib/enums/requestWorkflowsStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L8) |
| `USER_REJECTED` | `"user_rejected"` | The user has rejected the workflow step. | [verify2/lib/enums/requestWorkflowsStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/requestWorkflowsStatus.ts#L28) |

***

### SilenAuthStatus

Enum representing the status of Silent Authentication.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `ACTION_PENDING` | `"action_pending"` | An action is pending for Silent Authentication. | [verify2/lib/enums/silentAuthStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/silentAuthStatus.ts#L28) |
| `COMPLETED` | `"completed"` | Silent Authentication has been completed successfully. | [verify2/lib/enums/silentAuthStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/silentAuthStatus.ts#L8) |
| `EXPIRED` | `"expired"` | Silent Authentication has expired. | [verify2/lib/enums/silentAuthStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/silentAuthStatus.ts#L23) |
| `FAILED` | `"failed"` | Silent Authentication has failed. | [verify2/lib/enums/silentAuthStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/silentAuthStatus.ts#L13) |
| `USER_REJECTED` | `"user_rejected"` | The user has rejected Silent Authentication. | [verify2/lib/enums/silentAuthStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/silentAuthStatus.ts#L18) |

***

### SilentAuthChannel

Enum representing the Silent Authentication channel.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `SILENT_AUTH` | `"silent_auth"` | Silent Authentication channel for verification. | [verify2/lib/enums/channels.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/channels.ts#L38) |

***

### VerifyLocale

Enum representing different locales for verification.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `DE_DE` | `"de-de"` | German (Germany) locale. | [verify2/lib/enums/verifyLocale.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L43) |
| `EN_GB` | `"en-gb"` | English (United Kingdom) locale. | [verify2/lib/enums/verifyLocale.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L13) |
| `EN_US` | `"en-us"` | English (United States) locale. | [verify2/lib/enums/verifyLocale.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L8) |
| `ES_ES` | `"es-es"` | Spanish (Spain) locale. | [verify2/lib/enums/verifyLocale.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L18) |
| `ES_MX` | `"es-mx"` | Spanish (Mexico) locale. | [verify2/lib/enums/verifyLocale.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L23) |
| `ES_US` | `"es-us"` | Spanish (United States) locale. | [verify2/lib/enums/verifyLocale.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L28) |
| `FR_FR` | `"fr-fr"` | French (France) locale. | [verify2/lib/enums/verifyLocale.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L38) |
| `HI_IN` | `"hi-in"` | Hindi (India) locale. | [verify2/lib/enums/verifyLocale.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L53) |
| `ID_ID` | `"id-id"` | Indonesian (Indonesia) locale. | [verify2/lib/enums/verifyLocale.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L68) |
| `IT_IT` | `"it-it"` | Italian (Italy) locale. | [verify2/lib/enums/verifyLocale.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L33) |
| `PT_BR` | `"pt-br"` | Portuguese (Brazil) locale. | [verify2/lib/enums/verifyLocale.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L58) |
| `PT_PT` | `"pt-pt"` | Portuguese (Portugal) locale. | [verify2/lib/enums/verifyLocale.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L63) |
| `RU_RU` | `"ru-ru"` | Russian (Russia) locale. | [verify2/lib/enums/verifyLocale.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyLocale.ts#L48) |

## Classes

### Verify2

A class for interacting with the Vonage Verify API (Version 2).

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Verify2()

```ts
new Verify2(credentials, options?): Verify2
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](./Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`Verify2`](./Vonage-Verify-v2.md)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

###### Defined in

server-client/dist/lib/client.d.ts:35

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

###### Defined in

server-client/dist/lib/client.d.ts:24

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.JWT;
```

The authentication type used for this client (JWT).

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

###### Defined in

[verify2/lib/verify2.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/verify2.ts#L16)

##### config

```ts
protected config: ConfigParams;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

###### Defined in

server-client/dist/lib/client.d.ts:28

##### transformers

```ts
static transformers: object;
```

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

• **keys**: `string`[]

• **obj**: [`ObjectToTransform`](./Vonage%20Server%20Client#objecttotransform)

###### Returns

[`TransformedObject`](./Vonage%20Server%20Client#transformedobject)

###### snakeCaseObjectKeys

```ts
snakeCaseObjectKeys: PartialTransformFunction;
```

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client#transformers)

###### Defined in

server-client/dist/lib/client.d.ts:11

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client#addauthenticationtorequest)

###### Defined in

server-client/dist/lib/client.d.ts:43

##### addBasicAuthToRequest()

```ts
protected addBasicAuthToRequest(request): Promise<VetchOptions>
```

Adds basic authentication headers to the request.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addBasicAuthToRequest`](../Vonage%20Server%20Client#addbasicauthtorequest)

###### Defined in

server-client/dist/lib/client.d.ts:71

##### addJWTToRequest()

```ts
protected addJWTToRequest(request): Promise<VetchOptions>
```

Adds a JWT to the request.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addJWTToRequest`](../Vonage%20Server%20Client#addjwttorequest)

###### Defined in

server-client/dist/lib/client.d.ts:64

##### addQueryKeySecretToRequest()

```ts
protected addQueryKeySecretToRequest(request): Promise<VetchOptions>
```

Adds API key and secret to the request.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequest`](../Vonage%20Server%20Client#addquerykeysecrettorequest)

###### Defined in

server-client/dist/lib/client.d.ts:57

##### addQueryKeySecretToRequestBody()

```ts
protected addQueryKeySecretToRequestBody(request): Promise<VetchOptions>
```

Adds API key and secret to the request body.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequestBody`](../Vonage%20Server%20Client#addquerykeysecrettorequestbody)

###### Defined in

server-client/dist/lib/client.d.ts:50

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

###### Defined in

[verify2/lib/verify2.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/verify2.ts#L59)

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

###### Defined in

[verify2/lib/verify2.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/verify2.ts#L43)

##### getConfig()

```ts
getConfig(): ConfigParams
```

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

###### Defined in

server-client/dist/lib/client.d.ts:36

##### newRequest()

```ts
newRequest(params): Promise<Request>
```

Creates a new verification request.

###### Parameters

• **params**: [`VerificationRequestParams`](./Vonage-Verify-v2.md)

The parameters for the
 verification request.

###### Returns

`Promise`\<[`Request`](./Vonage-Verify-v2.md)\>

A `Request` object containing the request ID.

###### Defined in

[verify2/lib/verify2.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/verify2.ts#L25)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Parses the response based on its content type.

###### Type Parameters

• **T**

The expected type of the parsed response data.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

• **response**: `Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`parseResponse`](../Vonage%20Server%20Client#parseresponse)

###### Defined in

server-client/dist/lib/client.d.ts:168

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

Prepares the body for the request based on the content type.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareBody`](../Vonage%20Server%20Client#preparebody)

###### Defined in

server-client/dist/lib/client.d.ts:158

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareRequest`](../Vonage%20Server%20Client#preparerequest)

###### Defined in

server-client/dist/lib/client.d.ts:151

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Sends a DELETE request to the specified URL.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client#senddeleterequest)

###### Defined in

server-client/dist/lib/client.d.ts:78

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request with form data to the specified URL.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client#sendformsubmitrequest)

###### Defined in

server-client/dist/lib/client.d.ts:86

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Sends a GET request to the specified URL with optional query parameters.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendGetRequest`](../Vonage%20Server%20Client#sendgetrequest)

###### Defined in

server-client/dist/lib/client.d.ts:94

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PATCH request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client#sendpatchrequest)

###### Defined in

server-client/dist/lib/client.d.ts:104

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPostRequest`](../Vonage%20Server%20Client#sendpostrequest)

###### Defined in

server-client/dist/lib/client.d.ts:114

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PUT request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPutRequest`](../Vonage%20Server%20Client#sendputrequest)

###### Defined in

server-client/dist/lib/client.d.ts:124

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type Parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequest`](../Vonage%20Server%20Client#sendrequest)

###### Defined in

server-client/dist/lib/client.d.ts:144

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type Parameters

• **T**

###### Parameters

• **method**: `POST` \| `PUT` \| `PATCH`

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client#sendrequestwithdata)

###### Defined in

server-client/dist/lib/client.d.ts:135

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

#### Defined in

[verify2/lib/types/checkCodeRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/checkCodeRequest.ts#L4)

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

#### Defined in

[verify2/lib/types/checkRequestResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/checkRequestResponse.ts#L4)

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

#### Defined in

[verify2/lib/types/emailWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/emailWorkflow.ts#L6)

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

#### Defined in

[verify2/lib/types/eventCallback.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/eventCallback.ts#L6)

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

#### Defined in

[verify2/lib/types/request.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/request.ts#L4)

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

#### Defined in

[verify2/lib/types/requestStatusCallback.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/requestStatusCallback.ts#L8)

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

#### Defined in

[verify2/lib/types/requestStatusCallbackWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/requestStatusCallbackWorkflow.ts#L6)

***

### SilenAuthChannel

```ts
type SilenAuthChannel: SilentAuthChannel;
```

Type alias for the Silent Authentication channel.

#### Defined in

[verify2/lib/enums/channels.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/channels.ts#L44)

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
action.check_url: string;
```

The URL for Silent Authentication Verify workflow completion.

##### action.type

```ts
action.type: "check";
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

#### Defined in

[verify2/lib/types/silentAuthCallback.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/silentAuthCallback.ts#L6)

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

#### Defined in

[verify2/lib/types/silentAuthWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/silentAuthWorkflow.ts#L6)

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

#### Defined in

[verify2/lib/types/verifcationRequest.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/verifcationRequest.ts#L17)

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

#### Defined in

[verify2/lib/types/smsWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/smsWorkflow.ts#L6)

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

#### Defined in

[verify2/lib/types/verifcationRequest.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/verifcationRequest.ts#L9)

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

#### Defined in

[verify2/lib/types/verifcationRequest.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/verifcationRequest.ts#L24)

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

#### Defined in

[verify2/lib/types/verifcationRequestParams.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/verifcationRequestParams.ts#L13)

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

#### Defined in

[verify2/lib/types/verificationResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/verificationResponse.ts#L4)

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

#### Defined in

[verify2/lib/enums/verifyErrors.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/enums/verifyErrors.ts#L6)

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

#### Defined in

[verify2/lib/types/voiceWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/voiceWorkflow.ts#L6)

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

#### Defined in

[verify2/lib/types/whatsAppInteractiveWorkflow.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/whatsAppInteractiveWorkflow.ts#L7)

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

#### Defined in

[verify2/lib/types/whatsAppWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8c20609da783ad6b54780486156ad87622478f52/packages/verify2/lib/types/whatsAppWorkflow.ts#L6)
