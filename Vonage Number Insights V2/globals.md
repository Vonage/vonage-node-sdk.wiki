[**Vonage Number Insights V2**](index.md) • **Docs**

***

[Documentation](../packages.md) / Vonage Number Insights V2

# Vonage Number Insights V2

## Enumerations

### Insight

Enum representing the types of insights available for phone number checks.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `FRAUD_SCORE` | `"fraud_score"` | Use this insight to check the fraud score associated with a phone number. |
| `SIM_SWAP` | `"sim_swap"` | Use this insight to check if a SIM swap has occurred for a phone number in the last 7 days. |

***

### Label

Enum representing the labels for risk scores.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `HIGH` | `"high"` | Represents a high risk score. |
| `LOW` | `"low"` | Represents a low risk score. |
| `MEDIUM` | `"medium"` | Represents a medium risk score. |

***

### RiskRecommendation

Enum representing the recommendations based on risk scores.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `ALLOW` | `"allow"` | Indicates that it is recommended to allow the action based on the risk score. |
| `BLOCK` | `"block"` | Indicates that it is recommended to block the action based on the risk score. |
| `FLAG` | `"flag"` | Indicates that it is recommended to flag the action based on the risk score. |

***

### Status

Enum representing the possible status values for an operation.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `COMPLETED` | `"completed"` | Indicates that the operation has been completed successfully. |
| `FAILED` | `"failed"` | Indicates that the operation has failed. |

## Classes

### NumberInsightV2

Number Insight v2 is designed to give fraud scores for Application Integrations.
This class represents the client for making fraud check requests.

#### Extends

- [`Client`](../Vonage%20Server%20Client/globals.md#client)

#### Constructors

##### new NumberInsightV2()

```ts
new NumberInsightV2(credentials, options?): NumberInsightV2
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/globals.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/globals.md#configparams)

Optional configuration settings for the client.

###### Returns

[`NumberInsightV2`](globals.md#numberinsightv2)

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
protected authType: AuthenticationType = AuthenticationType.BASIC;
```

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client/globals.md#authtype)

###### Source

[number-insight-v2/lib/numberInsightV2.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/numberInsightV2.ts#L9)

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

##### checkForFraud()

```ts
checkForFraud(params): Promise<FraudCheck>
```

Make a fraud check request with the provided parameters.

###### Parameters

• **params**: [`FraudCheckParameters`](globals.md#fraudcheckparameters)

The parameters for the fraud check request.

###### Returns

`Promise`\<[`FraudCheck`](globals.md#fraudcheck)\>

- A Promise that resolves with the fraud score response.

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

###### Source

[number-insight-v2/lib/numberInsightV2.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/numberInsightV2.ts#L60)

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

### FraudCheck

```ts
type FraudCheck: object;
```

Represents the result of a fraud check request.

#### Type declaration

##### fraudScore?

```ts
optional fraudScore: FraudScore;
```

The result of the 'fraud_score' insight operation (optional).

##### phone

```ts
phone: PhoneInfo;
```

An object containing information about the phone number used in the fraud check operation(s).

##### requestId

```ts
requestId: string;
```

Unique UUID for this request for reference.

##### simSwap?

```ts
optional simSwap: SimSwap;
```

The result of the 'sim_swap' insight operation (optional).

##### type

```ts
type: "phone";
```

The type of lookup used in the request. Currently always 'phone'.

#### Source

[number-insight-v2/lib/types/fraudCheck.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/types/fraudCheck.ts#L8)

***

### FraudCheckParameters

```ts
type FraudCheckParameters: object;
```

Represents the parameters for making a fraud check request.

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

#### Source

[number-insight-v2/lib/types/parameters/fraudParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/types/parameters/fraudParameters.ts#L6)

***

### FraudCheckRequest

```ts
type FraudCheckRequest: object;
```

Represents a fraud check request.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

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

#### Source

[number-insight-v2/lib/types/requests/fraudCheckRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/types/requests/fraudCheckRequest.ts#L10)

***

### FraudCheckResponse

```ts
type FraudCheckResponse: object & Omit<FraudCheck, "requestId" | "fraudScore" | "simSwap">;
```

Represents the response from a fraud check request.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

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

#### Source

[number-insight-v2/lib/types/responses/fraudCheckResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/types/responses/fraudCheckResponse.ts#L12)

***

### FraudScore

```ts
type FraudScore: object;
```

Represents the result of the fraud_score insight operation.

#### Type declaration

##### label

```ts
label: Label;
```

Mapping of risk score to a verbose description.
Must be one of the values from the 'Label' enum.

##### riskRecommendation

```ts
riskRecommendation: RiskRecommendation;
```

Recommended action based on the riskScore.
Must be one of the values from the 'RiskRecommendation' enum.

##### riskScore

```ts
riskScore: string;
```

Score derived from evaluating fraud-related data associated with the phone number.

##### status

```ts
status: Status;
```

The status of the fraud_score call.
Must be one of the values from the 'Status' enum.

#### Source

[number-insight-v2/lib/types/fraudScore.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/types/fraudScore.ts#L6)

***

### FraudScoreResponse

```ts
type FraudScoreResponse: object & Omit<FraudScore, "riskRecommendation" | "riskScore">;
```

Represents the response data for the 'fraud_score' insight operation.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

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

#### Source

[number-insight-v2/lib/types/responses/fraudScoreResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/types/responses/fraudScoreResponse.ts#L11)

***

### PhoneInfo

```ts
type PhoneInfo: object;
```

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

#### Source

[number-insight-v2/lib/types/phoneInfo.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/types/phoneInfo.ts#L4)

***

### SimSwap

```ts
type SimSwap: object;
```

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

#### Source

[number-insight-v2/lib/types/simSwap.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/number-insight-v2/lib/types/simSwap.ts#L6)
