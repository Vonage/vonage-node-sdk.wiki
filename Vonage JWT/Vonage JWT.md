[**Vonage JWT**](index.md)

***

[Documentation](./HOME) / Vonage JWT

# Vonage JWT

## Enumerations

### CallerType

Enum representing the type of caller for a phone number.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `BUSINESS` | `"business"` | The value will be "business" if the owner of a phone number is a business. | [number-insights/lib/enums/CallerType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/CallerType.ts#L13) |
| `CONSUMER` | `"consumer"` | The value will be "consumer" if the owner of a phone number is an individual. | [number-insights/lib/enums/CallerType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/CallerType.ts#L18) |
| `UNKNOWN` | `"unknown"` | The value will be "unknown" if the information about the caller type is not available. | [number-insights/lib/enums/CallerType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/CallerType.ts#L8) |

***

### LookupOutcome

Enum representing the outcomes of a lookup operation.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `FAILED` | `2` | The lookup operation failed. | [number-insights/lib/enums/LookupOutcome.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/LookupOutcome.ts#L18) |
| `PARTIAL_SUCCESS` | `1` | The lookup operation partially succeeded. | [number-insights/lib/enums/LookupOutcome.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/LookupOutcome.ts#L13) |
| `SUCCESS` | `0` | The lookup operation was successful. | [number-insights/lib/enums/LookupOutcome.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/LookupOutcome.ts#L8) |

***

### NetworkType

Enum representing the type of network associated with a phone number.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `LANDLINE` | `"landline"` | The phone number is associated with a landline network. | [number-insights/lib/enums/NetworkType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/NetworkType.ts#L13) |
| `LANDLINE_PREMIUM` | `"landline_premium"` | The phone number is associated with a premium landline network. | [number-insights/lib/enums/NetworkType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/NetworkType.ts#L18) |
| `LANDLINE_TOLLFREE` | `"landline_tollfree"` | The phone number is associated with a toll-free landline network. | [number-insights/lib/enums/NetworkType.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/NetworkType.ts#L23) |
| `MOBILE` | `"mobile"` | The phone number is associated with a mobile network. | [number-insights/lib/enums/NetworkType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/NetworkType.ts#L8) |
| `PAGER` | `"pager"` | The phone number is associated with a pager network. | [number-insights/lib/enums/NetworkType.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/NetworkType.ts#L38) |
| `UNKNOWN` | `"unknown"` | The type of network associated with the phone number is unknown. | [number-insights/lib/enums/NetworkType.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/NetworkType.ts#L33) |
| `VIRTUAL` | `"virtual"` | The phone number is associated with a virtual network. | [number-insights/lib/enums/NetworkType.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/NetworkType.ts#L28) |

***

### Reachable

Enum representing the reachability status of a phone number.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `ABSENT` | `"absent"` | The phone number's owner is absent. | [number-insights/lib/enums/Reachable.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/Reachable.ts#L23) |
| `BAD_NUMBER` | `"bad_number"` | The phone number is invalid or a bad number. | [number-insights/lib/enums/Reachable.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/Reachable.ts#L28) |
| `BLACKLISTED` | `"blacklisted"` | The phone number is blacklisted. | [number-insights/lib/enums/Reachable.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/Reachable.ts#L33) |
| `REACHABLE` | `"reachable"` | The phone number is reachable. | [number-insights/lib/enums/Reachable.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/Reachable.ts#L13) |
| `UNDELIVERABLE` | `"undeliverable"` | The phone number is undeliverable. | [number-insights/lib/enums/Reachable.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/Reachable.ts#L18) |
| `UNKNOWN` | `"unknown"` | The reachability status is unknown. | [number-insights/lib/enums/Reachable.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/Reachable.ts#L8) |

***

### ValidNumber

Enum representing the validity status of a phone number.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `INFERRED` | `"inferred"` | The validity of the phone number is inferred. | [number-insights/lib/enums/ValidNumber.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/ValidNumber.ts#L23) |
| `INFERRED_NOT_VALID` | `"inferred_not_valid"` | The inferred validity of the phone number is not valid. | [number-insights/lib/enums/ValidNumber.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/ValidNumber.ts#L28) |
| `NOT_VALID` | `"not_valid"` | The phone number is not valid. | [number-insights/lib/enums/ValidNumber.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/ValidNumber.ts#L18) |
| `UNKNOWN` | `"unknown"` | The validity status is unknown. | [number-insights/lib/enums/ValidNumber.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/ValidNumber.ts#L8) |
| `VALID` | `"valid"` | The phone number is valid. | [number-insights/lib/enums/ValidNumber.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/enums/ValidNumber.ts#L13) |

## Classes

### NumberInsights

Client for the Vonage Number Insights API.

#### Examples

Create a standalone Number Insight client

```ts
import { NumberInsights } from '@vonage/numberInsight';

const numberInsightClient = new NumberInsights({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Number Insight client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const numberInsightClient = vonage.numberInsight;
```

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new NumberInsights()

```ts
new NumberInsights(credentials, options?): NumberInsights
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

[`NumberInsights`](./Vonage-JWT.md)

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

##### authType?

```ts
protected optional authType: AuthenticationType;
```

The type of authentication used for the client's requests.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

###### Defined in

server-client/dist/lib/client.d.ts:20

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

##### advancedLookup()

```ts
advancedLookup(phoneNumber, options?): Promise<AdvancedResponse>
```

Perform an advanced number lookup operation.

###### Parameters

###### phoneNumber

`string`

The phone number to perform the lookup for.

###### options?

[`AdvancedLookupOptions`](./Vonage-JWT.md)

Additional options for the lookup.

###### Returns

`Promise`\<[`AdvancedResponse`](./Vonage-JWT.md)\>

A promise that resolves to the advanced lookup response.

###### Example

```ts
const lookup = await numberInsightsClient.advancedLookup('15555551212');
console.log(`Ths number is ${lookup.valid_number}`);
```

###### Defined in

[number-insights/lib/number-insights.ts:54](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/number-insights.ts#L54)

##### asyncAdvancedLookup()

```ts
asyncAdvancedLookup(
   phoneNumber, 
   callback, 
options?): Promise<AsyncAdvancedResponse>
```

Perform an asynchronous advanced number lookup operation.

###### Parameters

###### phoneNumber

`string`

The phone number to perform the lookup for.

###### callback

`string`

The callback URL for receiving the async lookup response.

###### options?

[`StandardLookupOptions`](./Vonage-JWT.md)

Additional options for the lookup.

###### Returns

`Promise`\<[`AsyncAdvancedResponse`](./Vonage-JWT.md)\>

A promise that resolves to the async advanced lookup response.

###### Examples

```ts
const lookup = await numberInsightsClient.asyncAdvancedLookup(
  '15555551212',
  'https://example.com/number-insights',
);
console.log(`The request ID is ${lookup.request_id}`);
```

Lookup with the CNAME option:
```ts
const lookup = await numberInsightsClient.asyncAdvancedLookup(
  '15555551212',
  'https://example.com/number-insights',
  { cname: true },
);
console.log(`The request ID is ${lookup.request_id}`);
```

###### Defined in

[number-insights/lib/number-insights.ts:94](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/number-insights.ts#L94)

##### basicLookup()

```ts
basicLookup(phoneNumber, options?): Promise<BasicResponse>
```

Perform a basic number lookup operation.

###### Parameters

###### phoneNumber

`string`

The phone number to perform the lookup for.

###### options?

[`BasicLookupOptions`](./Vonage-JWT.md)

Additional options for the lookup.

###### Returns

`Promise`\<[`BasicResponse`](./Vonage-JWT.md)\>

A promise that resolves to the basic lookup response.

###### Examples

```ts
const lookup = await numberInsightsClient.basicLookup(
  '15555551212',
);
console.log(`The request ID is ${lookup.request_id}`);
```

Lookup with the country option:
```ts
const lookup = await numberInsightsClient.basicLookup(
  '15555551212',
  { country: 'US' },
);
console.log(`The request ID is ${lookup.request_id}`);
```

###### Defined in

[number-insights/lib/number-insights.ts:132](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/number-insights.ts#L132)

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

##### standardLookup()

```ts
standardLookup(phoneNumber, options?): Promise<StandardResponse>
```

Perform a standard number lookup operation.

###### Parameters

###### phoneNumber

`string`

The phone number to perform the lookup for.

###### options?

[`StandardLookupOptions`](./Vonage-JWT.md)

Additional options for the lookup.

###### Returns

`Promise`\<[`StandardResponse`](./Vonage-JWT.md)\>

A promise that resolves to the standard lookup response.

###### Examples

```ts
const lookup = await numberInsightsClient.standardLookup(
  '15555551212',
);
console.log(`The request ID is ${lookup.request_id}`);
```

Lookup with the cname option:
```ts
const lookup = await numberInsightsClient.standardLookup(
  '15555551212',
  { cname: true },
);
console.log(`The request ID is ${lookup.request_id}`);
```

###### Defined in

[number-insights/lib/number-insights.ts:169](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/number-insights.ts#L169)

## Type Aliases

### AdvancedLookupOptions

```ts
type AdvancedLookupOptions: StandardLookupOptions & object;
```

Interface representing advanced lookup options for a phone number lookup operation.

#### Type declaration

##### real\_time\_data?

```ts
optional real_time_data: boolean;
```

Indicates whether real-time data should be included in the lookup.
If `true`, real-time data is included; otherwise, it's not included.

#### Defined in

[number-insights/lib/types/AdvancedLookupOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/AdvancedLookupOptions.ts#L6)

***

### AdvancedResponse

```ts
type AdvancedResponse: StandardResponse & object;
```

Type representing an advanced response from a phone number lookup operation.

#### Type declaration

##### lookup\_outcome

```ts
lookup_outcome: LookupOutcome;
```

The outcome of the lookup operation, represented by a `LookupOutcome` enum value.

##### lookup\_outcome\_message

```ts
lookup_outcome_message: string;
```

A message describing the outcome of the lookup operation.

##### reachable

```ts
reachable: Reachable;
```

The reachability status of the phone number, represented by a `Reachable` enum value.

##### real\_time\_data

```ts
real_time_data: RealTimeDataResponse;
```

Real-time data related to the phone number.

##### roaming

```ts
roaming: RoamingDataResponse | string;
```

Information about the roaming status of the phone number.

##### valid\_number

```ts
valid_number: ValidNumber;
```

The validity status of the phone number, represented by a `ValidNumber` enum value.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[number-insights/lib/types/Responses/AdvancedResponse.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/Responses/AdvancedResponse.ts#L18)

***

### AsyncAdvancedLookupOptions

```ts
type AsyncAdvancedLookupOptions: StandardLookupOptions & object;
```

Interface representing asynchronous advanced lookup options for a phone number lookup operation.

#### Type declaration

##### callback

```ts
callback: string;
```

The callback URL to which the lookup response will be sent asynchronously.

#### Defined in

[number-insights/lib/types/AsyncAdvancedLookupOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/AsyncAdvancedLookupOptions.ts#L6)

***

### AsyncAdvancedResponse

```ts
type AsyncAdvancedResponse: object;
```

Type representing an asynchronous advanced response from a phone number lookup operation.
This response may include additional details about the request and its status.

#### Type declaration

##### error\_text

```ts
error_text: string;
```

Any error text or message associated with the response.

##### number

```ts
number: string;
```

The phone number associated with the response.

##### remaining\_balance

```ts
remaining_balance: string;
```

Your account balance in EUR after this request.

##### request\_id

```ts
request_id: string;
```

The unique identifier for the request.

##### request\_price

```ts
request_price: string;
```

The amount in EUR charged to your account for this request.

##### status

```ts
status: number;
```

The status code of the response.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[number-insights/lib/types/Responses/AsyncAdvancedResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/Responses/AsyncAdvancedResponse.ts#L9)

***

### BasicLookupOptions

```ts
type BasicLookupOptions: object;
```

Basic lookup options for a phone number lookup operation.

#### Type declaration

##### country?

```ts
optional country: string;
```

The two-character country code for the phone number's country.

#### Defined in

[number-insights/lib/types/BasicLookupOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/BasicLookupOptions.ts#L4)

***

### BasicResponse

```ts
type BasicResponse: object;
```

Type representing a basic response from a phone number lookup operation.

#### Type declaration

##### country\_code

```ts
country_code: string;
```

The two-character country code for the phone number.

##### country\_code\_iso3

```ts
country_code_iso3: string;
```

The three-character country code for the phone number.

##### country\_name

```ts
country_name: string;
```

The full name of the country that the phone number is registered in.

##### country\_prefix

```ts
country_prefix: string;
```

The numeric prefix for the country that the phone number is registered in.

##### international\_format\_number

```ts
international_format_number: string;
```

The phone number in international format.

##### national\_format\_number

```ts
national_format_number: string;
```

The phone number in the format used by the country.

##### request\_id

```ts
request_id: string;
```

The unique identifier for the request.

##### status

```ts
status: number;
```

The status code of the response.

##### status\_message

```ts
status_message: string;
```

The status message of the response.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[number-insights/lib/types/Responses/BasicResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/Responses/BasicResponse.ts#L8)

***

### CallerIdentityResponse

```ts
type CallerIdentityResponse: object;
```

Type representing the identity of a caller.

#### Type declaration

##### caller\_name

```ts
caller_name: string;
```

The caller's name.

##### caller\_type

```ts
caller_type: CallerType;
```

The type of the caller, either "business," "consumer," or "unknown."

##### first\_name

```ts
first_name: string;
```

The caller's first name.

##### last\_name

```ts
last_name: string;
```

The caller's last name.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[number-insights/lib/types/Responses/CallerIdentityResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/Responses/CallerIdentityResponse.ts#L10)

***

### CarrierInfoResponse

```ts
type CarrierInfoResponse: object;
```

Type representing carrier information.

#### Type declaration

##### country

```ts
country: string;
```

The country in which the carrier operates.

##### name

```ts
name: string;
```

The full name of the carrier.

##### network\_code

```ts
network_code: string;
```

The network code associated with the carrier.

##### network\_type

```ts
network_type: NetworkType;
```

The type of network associated with the carrier.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[number-insights/lib/types/Responses/CarrierInforResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/Responses/CarrierInforResponse.ts#L10)

***

### NumberInsightsResponse\<T\>

```ts
type NumberInsightsResponse<T>: VetchResponse<T>;
```

Interface representing a response from a number insights operation.
This extends the `VetchResponse<T>` interface.

#### Type Parameters

• **T**

#### Defined in

[number-insights/lib/types/NumberInsightsResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/NumberInsightsResponse.ts#L7)

***

### RealTimeDataResponse

```ts
type RealTimeDataResponse: object;
```

Type representing real-time data related to a phone number.

#### Type declaration

##### active\_status

```ts
active_status: string;
```

##### handset\_status

```ts
handset_status: string;
```

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[number-insights/lib/types/Responses/RealTimeDataResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/Responses/RealTimeDataResponse.ts#L8)

***

### RoamingDataResponse

```ts
type RoamingDataResponse: object;
```

Type representing information about the roaming status of a phone number.

#### Type declaration

##### roaming\_country\_code

```ts
roaming_country_code: string;
```

##### roaming\_network\_code

```ts
roaming_network_code: string;
```

##### roaming\_network\_name

```ts
roaming_network_name: string;
```

##### status

```ts
status: string;
```

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[number-insights/lib/types/Responses/RoamingDataResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/Responses/RoamingDataResponse.ts#L8)

***

### StandardLookupOptions

```ts
type StandardLookupOptions: BasicLookupOptions & object;
```

Interface representing standard lookup options for a phone number lookup operation.

#### Type declaration

##### cname?

```ts
optional cname: boolean;
```

Indicates whether caller name (CNAME) information should be included in the lookup.
If `true`, CNAME information is included; otherwise, it's not included.

#### Defined in

[number-insights/lib/types/StandardLookupOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/StandardLookupOptions.ts#L6)

***

### StandardResponse

```ts
type StandardResponse: BasicResponse & object;
```

Type representing a standard response from a phone number lookup operation.
This response includes various details such as pricing, carrier information, porting status, and caller identity.

#### Type declaration

##### caller\_identity

```ts
caller_identity: CallerIdentityResponse;
```

Information about the caller's identity.

##### caller\_name

```ts
caller_name: string;
```

Full name of the person or business who owns the phone number.

##### caller\_type

```ts
caller_type: CallerType;
```

The type of caller, either "business," "consumer," or "unknown."

##### country\_code

```ts
country_code: string;
```

The two-character country code for the phone number.

##### country\_code\_iso3

```ts
country_code_iso3: string;
```

The three-character country code for the phone number.

##### country\_name

```ts
country_name: string;
```

The full name of the country that the phone number is registered in.

##### country\_prefix

```ts
country_prefix: string;
```

The numeric prefix for the country that the phone number is registered in.

##### current\_carrier

```ts
current_carrier: CarrierInfoResponse;
```

Information about the current carrier of the phone number.

##### first\_name

```ts
first_name: string;
```

First name of the person who owns the phone number.

##### international\_format\_number

```ts
international_format_number: string;
```

The phone number in international format.

##### last\_name

```ts
last_name: string;
```

Last name of the person who owns the phone number.

##### national\_format\_number

```ts
national_format_number: string;
```

The phone number in the format used by the country.

##### original\_carrier

```ts
original_carrier: CarrierInfoResponse;
```

Information about the original carrier of the phone number.

##### ported

```ts
ported: string;
```

Porting status of the phone number.

##### refund\_price

```ts
refund_price: string;
```

The refund amount in EUR, reflecting lookup and CNAM pricing.

##### remaining\_balance

```ts
remaining_balance: string;
```

Your account balance in EUR after this request.

##### request\_id

```ts
request_id: string;
```

The unique identifier for the request.

##### request\_price

```ts
request_price: string;
```

The price charged for the request in EUR.

##### status

```ts
status: number;
```

The status code of the response.

##### status\_message

```ts
status_message: string;
```

The status message of the response.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[number-insights/lib/types/Responses/StandardResponse.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/8fedf2e188ca86bf9a0b2a8f13452f465fc5a3c6/packages/number-insights/lib/types/Responses/StandardResponse.ts#L14)
