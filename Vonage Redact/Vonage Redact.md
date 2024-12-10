[**Vonage Redact**](index.md)

***

[Documentation](./HOME) / Vonage Redact

# Vonage Redact

## Enumerations

### ProductType

Enum representing different product types for redaction requests.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `NumberInsight` | `"NumberInsight"` | Represents the Number Insight product. | [redact/lib/enums/product.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/enums/product.ts#L18) |
| `SMS` | `"SMS"` | Represents the SMS product. | [redact/lib/enums/product.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/enums/product.ts#L8) |
| `Verify` | `"Verify"` | Represents the Verify product. | [redact/lib/enums/product.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/enums/product.ts#L23) |
| `VerifySDK` | `"VerifySDK"` | Represents the Verify SDK product. | [redact/lib/enums/product.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/enums/product.ts#L28) |
| `Voice` | `"Voice"` | Represents the Voice product. | [redact/lib/enums/product.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/enums/product.ts#L13) |

***

### Type

Enum representing different message types for redaction requests.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `INBOUND` | `"Inbound"` | Represents an inbound message type. | [redact/lib/enums/type.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/enums/type.ts#L8) |
| `OUTBOUND` | `"Outbound"` | Represents an outbound message type. | [redact/lib/enums/type.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/enums/type.ts#L13) |

## Classes

### Redact

Represents a client for the Redact API that extends the Vonage Client.

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Redact()

```ts
new Redact(credentials, options?): Redact
```

Creates a new instance of the Client.

###### Parameters

###### credentials

The authentication credentials or an authentication instance.

[`AuthInterface`](./Vonage%20Auth/globals.md#authinterface) | [`AuthParams`](../Vonage%20Auth#authparams)

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`Redact`](./Vonage-Redact.md)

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
protected authType: AuthenticationType = AuthenticationType.BASIC;
```

The authentication type used for Redact API requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

###### Defined in

[redact/lib/redact.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/redact.ts#L11)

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

###### Defined in

server-client/dist/lib/client.d.ts:11

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:43

##### addBasicAuthToRequest()

```ts
protected addBasicAuthToRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:71

##### addJWTToRequest()

```ts
protected addJWTToRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:64

##### addQueryKeySecretToRequest()

```ts
protected addQueryKeySecretToRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:57

##### addQueryKeySecretToRequestBody()

```ts
protected addQueryKeySecretToRequestBody(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:50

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

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:168

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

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

###### Defined in

server-client/dist/lib/client.d.ts:158

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:151

##### redactMessage()

```ts
redactMessage(params): Promise<void>
```

Redacts a specific message using the provided parameters.

###### Parameters

###### params

[`TransactionParams`](./Vonage-Redact.md)

Parameters for redacting a message.

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the redaction is successful.

###### Throws

If there is an error in processing the redaction request.

###### Defined in

[redact/lib/redact.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/redact.ts#L21)

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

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

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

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

###### method

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

`POST` | `PUT` | `PATCH`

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

###### Defined in

server-client/dist/lib/client.d.ts:135

## Interfaces

### ErrorResponse

Represents an error response.

#### Properties

##### detail

```ts
detail: string;
```

A detailed description of the error.

###### Defined in

[redact/lib/interfaces/response/errorResponse.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/interfaces/response/errorResponse.ts#L18)

##### instance

```ts
instance: string;
```

An instance identifier associated with the error.

###### Defined in

[redact/lib/interfaces/response/errorResponse.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/interfaces/response/errorResponse.ts#L23)

##### title

```ts
title: string;
```

A short title or summary of the error.

###### Defined in

[redact/lib/interfaces/response/errorResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/interfaces/response/errorResponse.ts#L13)

##### type

```ts
type: string;
```

The type of error.

###### Defined in

[redact/lib/interfaces/response/errorResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/interfaces/response/errorResponse.ts#L8)

***

### TransactionRequest

Represents a request to redact a specific message.

#### Properties

##### id

```ts
id: string;
```

The transaction ID to redact.

###### Defined in

[redact/lib/interfaces/request/transactionRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/interfaces/request/transactionRequest.ts#L10)

##### product

```ts
product: ProductType;
```

Product name that the ID provided relates to.
Must be one of: sms, voice, number-insight, verify, verify-sdk, messages.

###### Defined in

[redact/lib/interfaces/request/transactionRequest.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/interfaces/request/transactionRequest.ts#L16)

##### type

```ts
type: Type;
```

Required if redacting SMS data. Must be one of: inbound, outbound.

###### Defined in

[redact/lib/interfaces/request/transactionRequest.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/interfaces/request/transactionRequest.ts#L21)

## Type Aliases

### TransactionParams

```ts
type TransactionParams: object;
```

Represents parameters for a transaction redaction request.

#### Type declaration

##### id

```ts
id: string;
```

The transaction ID to redact.

##### product

```ts
product: ProductType;
```

Product name that the ID provided relates to.
Must be one of: sms, voice, number-insight, verify, verify-sdk, messages.

##### type?

```ts
optional type: Type;
```

Required if redacting SMS data. Must be one of: inbound, outbound.

#### Defined in

[redact/lib/types/transactionParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/redact/lib/types/transactionParams.ts#L6)
