[**Vonage Number Insights V2**](index.md)

***

[Documentation](./HOME) / Vonage Number Insights V2

# Vonage Number Insights V2

## Enumerations

### Insight

Defined in: [number-insight-v2/lib/enums/insight.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/insight.ts#L4)

Enum representing the types of insights available for phone number checks.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="fraud_score"></a> `FRAUD_SCORE` | `"fraud_score"` | Use this insight to check the fraud score associated with a phone number. | [number-insight-v2/lib/enums/insight.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/insight.ts#L8) |
| <a id="sim_swap"></a> `SIM_SWAP` | `"sim_swap"` | Use this insight to check if a SIM swap has occurred for a phone number in the last 7 days. | [number-insight-v2/lib/enums/insight.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/insight.ts#L13) |

***

### Label

Defined in: [number-insight-v2/lib/enums/label.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/label.ts#L4)

Enum representing the labels for risk scores.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="high"></a> `HIGH` | `"high"` | Represents a high risk score. | [number-insight-v2/lib/enums/label.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/label.ts#L18) |
| <a id="low"></a> `LOW` | `"low"` | Represents a low risk score. | [number-insight-v2/lib/enums/label.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/label.ts#L8) |
| <a id="medium"></a> `MEDIUM` | `"medium"` | Represents a medium risk score. | [number-insight-v2/lib/enums/label.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/label.ts#L13) |

***

### RiskRecommendation

Defined in: [number-insight-v2/lib/enums/riskRecommendation.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/riskRecommendation.ts#L4)

Enum representing the recommendations based on risk scores.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="allow"></a> `ALLOW` | `"allow"` | Indicates that it is recommended to allow the action based on the risk score. | [number-insight-v2/lib/enums/riskRecommendation.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/riskRecommendation.ts#L8) |
| <a id="block"></a> `BLOCK` | `"block"` | Indicates that it is recommended to block the action based on the risk score. | [number-insight-v2/lib/enums/riskRecommendation.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/riskRecommendation.ts#L18) |
| <a id="flag"></a> `FLAG` | `"flag"` | Indicates that it is recommended to flag the action based on the risk score. | [number-insight-v2/lib/enums/riskRecommendation.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/riskRecommendation.ts#L13) |

***

### Status

Defined in: [number-insight-v2/lib/enums/status.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/status.ts#L4)

Enum representing the possible status values for an operation.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="completed"></a> `COMPLETED` | `"completed"` | Indicates that the operation has been completed successfully. | [number-insight-v2/lib/enums/status.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/status.ts#L8) |
| <a id="failed"></a> `FAILED` | `"failed"` | Indicates that the operation has failed. | [number-insight-v2/lib/enums/status.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/enums/status.ts#L13) |

## Classes

### NumberInsightV2

Defined in: [number-insight-v2/lib/numberInsightV2.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/numberInsightV2.ts#L8)

Number Insight v2 is designed to give fraud scores for Application Integrations.
This class represents the client for making fraud check requests.

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new NumberInsightV2()

```ts
new NumberInsightV2(credentials, options?): NumberInsightV2
```

Defined in: server-client/dist/lib/client.d.ts:35

Creates a new instance of the Client.

###### Parameters

###### credentials

The authentication credentials or an authentication instance.

[`AuthInterface`](./Vonage%20Auth/globals.md#authinterface) | [`AuthParams`](../Vonage%20Auth#authparams)

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`NumberInsightV2`](./Vonage-Number-Insights-V2.md)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

Defined in: server-client/dist/lib/client.d.ts:24

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.BASIC;
```

Defined in: [number-insight-v2/lib/numberInsightV2.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/numberInsightV2.ts#L9)

The type of authentication used for the client's requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

##### config

```ts
protected config: ConfigParams;
```

Defined in: server-client/dist/lib/client.d.ts:28

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

##### transformers

```ts
static transformers: object;
```

Defined in: server-client/dist/lib/client.d.ts:11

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

Defined in: server-client/dist/lib/client.d.ts:43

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

Defined in: server-client/dist/lib/client.d.ts:71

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

Defined in: server-client/dist/lib/client.d.ts:64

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

Defined in: server-client/dist/lib/client.d.ts:57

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

Defined in: server-client/dist/lib/client.d.ts:50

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

##### ~~checkForFraud()~~

```ts
checkForFraud(params): Promise<FraudCheck>
```

Defined in: [number-insight-v2/lib/numberInsightV2.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/numberInsightV2.ts#L61)

Make a fraud check request with the provided parameters.

###### Parameters

###### params

[`FraudCheckParameters`](./Vonage-Number-Insights-V2.md)

The parameters for the fraud check request.

###### Returns

`Promise`\<[`FraudCheck`](./Vonage-Number-Insights-V2.md)\>

- A Promise that resolves with the fraud score response.

###### Deprecated

This service is deprecated and will be turned off.

###### Examples

Check for fraud on a phone number.
```ts
import { Insight } from '@vonage/number-insight-v2';
const score = await client.numberInsightV2.checkForFraud({
  type: 'phone',
  number: '447700900000',
  insights: [
    Insight.FRAUD_SCORE,
  ],
});
console.log(`Fraud score: ${score.riskScore}`);
```

Check for SIM swap on a phone number.
```ts
import { Insight } from '@vonage/number-insight-v2';
const score = await client.numberInsightV2.checkForFraud({
  type: 'phone',
  number: '447700900000',
  insights: [
    Insight.SIM_SWAP,
  ],
});
console.log(`SIM swap detected: ${score.simSwap ? 'Yes' : 'No'}`);
```

Check both fraud score and SIM swap on a phone number.
```ts
import { Insight } from '@vonage/number-insight-v2';
const score = await client.numberInsightV2.checkForFraud({
  type: 'phone',
  number: '447700900000',
  insights: [
    Insight.SIM_SWAP,
    Insight.FRAUD_SCORE,
  ],
});
console.log(`SIM swap detected: ${score.simSwap ? 'Yes' : 'No'}`);
console.log(`Fraud score: ${score.riskScore}`);
```

##### getConfig()

```ts
getConfig(): ConfigParams
```

Defined in: server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:168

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

Defined in: server-client/dist/lib/client.d.ts:158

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

Defined in: server-client/dist/lib/client.d.ts:151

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

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:78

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

Defined in: server-client/dist/lib/client.d.ts:86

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

Defined in: server-client/dist/lib/client.d.ts:94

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

Defined in: server-client/dist/lib/client.d.ts:104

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

Defined in: server-client/dist/lib/client.d.ts:114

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

Defined in: server-client/dist/lib/client.d.ts:124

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

Defined in: server-client/dist/lib/client.d.ts:144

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

Defined in: server-client/dist/lib/client.d.ts:135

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

## Type Aliases

### ~~FraudCheck~~

```ts
type FraudCheck = object;
```

Defined in: [number-insight-v2/lib/types/fraudCheck.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/types/fraudCheck.ts#L10)

Represents the result of a fraud check request.

#### Type declaration

##### ~~fraudScore?~~

```ts
optional fraudScore: FraudScore;
```

The result of the 'fraud_score' insight operation (optional).

##### ~~phone~~

```ts
phone: PhoneInfo;
```

An object containing information about the phone number used in the fraud check operation(s).

##### ~~requestId~~

```ts
requestId: string;
```

Unique UUID for this request for reference.

##### ~~simSwap?~~

```ts
optional simSwap: SimSwap;
```

The result of the 'sim_swap' insight operation (optional).

##### ~~type~~

```ts
type: "phone";
```

The type of lookup used in the request. Currently always 'phone'.

#### Deprecated

This service is deprecated and will be turned off.

***

### ~~FraudCheckParameters~~

```ts
type FraudCheckParameters = object;
```

Defined in: [number-insight-v2/lib/types/parameters/fraudParameters.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/types/parameters/fraudParameters.ts#L8)

Represents the parameters for making a fraud check request.

#### Type declaration

##### ~~insights~~

```ts
insights: Insight[];
```

The insight(s) you need, at least one of: 'fraud_score' and 'sim_swap'.

##### ~~phone~~

```ts
phone: string;
```

A single phone number that you need insight about in the E.164 format.
Don't use a leading + or 00 when entering a phone number, start with the country code, e.g., 447700900000.

##### ~~type~~

```ts
type: "phone";
```

The type of lookup used in the request. Currently always 'phone'.

#### Deprecated

This service is deprecated and will be turned off.

***

### FraudCheckRequest

```ts
type FraudCheckRequest = object;
```

Defined in: [number-insight-v2/lib/types/requests/fraudCheckRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/types/requests/fraudCheckRequest.ts#L10)

Represents a fraud check request.

#### Type declaration

##### insights

```ts
insights: Insight[];
```

The insight(s) you need, at least one of: 'fraud_score' and 'sim_swap'.

##### phone

```ts
phone: string;
```

A single phone number that you need insight about in the E.164 format.
Don't use a leading + or 00 when entering a phone number, start with the country code, e.g., 447700900000.

##### type

```ts
type: "phone";
```

The type of lookup used in the request. Currently always 'phone'.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### FraudCheckResponse

```ts
type FraudCheckResponse = object & Omit<FraudCheck, "requestId" | "fraudScore" | "simSwap">;
```

Defined in: [number-insight-v2/lib/types/responses/fraudCheckResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/types/responses/fraudCheckResponse.ts#L12)

Represents the response from a fraud check request.

#### Type declaration

##### fraud\_score

```ts
fraud_score: FraudScoreResponse;
```

The response data for the 'fraud_score' insight operation.

##### request\_id

```ts
request_id: string;
```

Unique UUID for this request for reference.

##### sim\_swap

```ts
sim_swap: SimSwap;
```

The response data for the 'sim_swap' insight operation.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### ~~FraudScore~~

```ts
type FraudScore = object;
```

Defined in: [number-insight-v2/lib/types/fraudScore.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/types/fraudScore.ts#L8)

Represents the result of the fraud_score insight operation.

#### Type declaration

##### ~~label~~

```ts
label: Label;
```

Mapping of risk score to a verbose description.
Must be one of the values from the 'Label' enum.

##### ~~riskRecommendation~~

```ts
riskRecommendation: RiskRecommendation;
```

Recommended action based on the riskScore.
Must be one of the values from the 'RiskRecommendation' enum.

##### ~~riskScore~~

```ts
riskScore: string;
```

Score derived from evaluating fraud-related data associated with the phone number.

##### ~~status~~

```ts
status: Status;
```

The status of the fraud_score call.
Must be one of the values from the 'Status' enum.

#### Deprecated

This service is deprecated and will be turned off.

***

### FraudScoreResponse

```ts
type FraudScoreResponse = object & Omit<FraudScore, "riskRecommendation" | "riskScore">;
```

Defined in: [number-insight-v2/lib/types/responses/fraudScoreResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/types/responses/fraudScoreResponse.ts#L11)

Represents the response data for the 'fraud_score' insight operation.

#### Type declaration

##### risk\_recommendation

```ts
risk_recommendation: RiskRecommendation;
```

Recommended action based on the risk_score.
Must be one of the values from the 'RiskRecommendation' enum.

##### risk\_score

```ts
risk_score: string;
```

Score derived from evaluating fraud-related data associated with the phone number.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### PhoneInfo

```ts
type PhoneInfo = object;
```

Defined in: [number-insight-v2/lib/types/phoneInfo.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/types/phoneInfo.ts#L4)

Represents information about a phone number.

#### Type declaration

##### carrier?

```ts
optional carrier: string;
```

The name of the network carrier (optional).
Included if insights included 'fraud_score'.

##### phone

```ts
phone: string;
```

The phone number.

##### type?

```ts
optional type: string;
```

Type of phone (optional). Examples include Mobile, Landline, VOIP, PrePaid, Personal, Toll-Free.
Included if insights included 'fraud_score'.

***

### SimSwap

```ts
type SimSwap = object;
```

Defined in: [number-insight-v2/lib/types/simSwap.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/number-insight-v2/lib/types/simSwap.ts#L6)

Represents the result of the sim_swap insight operation.

#### Type declaration

##### reason?

```ts
optional reason: string;
```

The reason for a sim swap error response. Returned only if the sim swap check fails.

##### status

```ts
status: Status;
```

The status of the sim_swap call. Must be one of the values from the 'Status' enum.

##### swapped?

```ts
optional swapped: boolean;
```

true if the sim was swapped in the last 7 days, false otherwise.
Returned only if the sim swap check succeeds.
