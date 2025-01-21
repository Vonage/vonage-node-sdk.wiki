[**Vonage Network Number Verification**](index.md)

***

[Documentation](./HOME) / Vonage Network Number Verification

# Vonage Network Number Verification

## Classes

### NumberVerificationClient

Defined in: [network-number-verification/lib/numberVerification.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/network-number-verification/lib/numberVerification.ts#L10)

#### Extends

- [`NetworkClient`](./Vonage%20Network%20Auth#networkclient)

#### Constructors

##### new NumberVerificationClient()

```ts
new NumberVerificationClient(auth, config?): NumberVerificationClient
```

Defined in: [network-number-verification/lib/numberVerification.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/network-number-verification/lib/numberVerification.ts#L11)

###### Parameters

###### auth

[`NetworkAuthParameters`](./Vonage%20Network%20Auth#networkauthparameters)

###### config?

[`NetworkConfigParameters`](./Vonage%20Network%20Auth#networkconfigparameters)

###### Returns

[`NumberVerificationClient`](./Vonage-Network-Number-Verification.md)

###### Overrides

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`constructor`](../Vonage%20Network%20Auth#constructors-4)

#### Properties

##### \_msisdn

```ts
protected _msisdn: string;
```

Defined in: network-client/dist/networkClient.d.ts:21

The msisdn that will be used for API calls

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`_msisdn`](../Vonage%20Network%20Auth#_msisdn)

##### \_purpose?

```ts
protected optional _purpose: FRAUD_PREVENTION_AND_DETECTION;
```

Defined in: network-client/dist/networkClient.d.ts:25

The purpose for the scope

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`_purpose`](../Vonage%20Network%20Auth#_purpose)

##### \_scope?

```ts
protected optional _scope: Scope;
```

Defined in: network-client/dist/networkClient.d.ts:29

The scope for the token

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`_scope`](../Vonage%20Network%20Auth#_scope)

##### accessToken?

```ts
protected optional accessToken: string;
```

Defined in: network-client/dist/networkClient.d.ts:13

The current token

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`accessToken`](../Vonage%20Network%20Auth#accesstoken)

##### auth

```ts
protected auth: AuthInterface;
```

Defined in: server-client/dist/lib/client.d.ts:24

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`auth`](../Vonage%20Network%20Auth#auth)

##### authType?

```ts
protected optional authType: AuthenticationType;
```

Defined in: server-client/dist/lib/client.d.ts:20

The type of authentication used for the client's requests.

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`authType`](../Vonage%20Network%20Auth#authtype)

##### config

```ts
protected config: NetworkConfigParameters;
```

Defined in: network-client/dist/networkClient.d.ts:33

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`config`](../Vonage%20Network%20Auth#config)

##### expires

```ts
protected expires: number;
```

Defined in: network-client/dist/networkClient.d.ts:17

Timestamp until the token expires

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`expires`](../Vonage%20Network%20Auth#expires)

##### gettingToken

```ts
protected gettingToken: boolean;
```

Defined in: network-client/dist/networkClient.d.ts:9

Flags if we are currently getting a token

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`gettingToken`](../Vonage%20Network%20Auth#gettingtoken)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`transformers`](../Vonage%20Network%20Auth#transformers)

#### Accessors

##### msisdn

###### Get Signature

```ts
get msisdn(): string
```

Defined in: network-client/dist/networkClient.d.ts:40

Get the msisdn

###### Throws

If the msisdn is not set

###### Returns

`string`

The msisdn

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`msisdn`](../Vonage%20Network%20Auth#msisdn)

##### purpose

###### Get Signature

```ts
get purpose(): FRAUD_PREVENTION_AND_DETECTION
```

Defined in: network-client/dist/networkClient.d.ts:48

Get the purpose

###### Throws

If the purpose is not set

###### Throws

If the purpose is not valid

###### Returns

[`FRAUD_PREVENTION_AND_DETECTION`](./Vonage%20Network%20Auth#fraud_prevention_and_detection)

The purpose

###### Set Signature

```ts
set purpose(value): void
```

Defined in: network-client/dist/networkClient.d.ts:53

Set the purpose

###### Parameters

###### value

[`FRAUD_PREVENTION_AND_DETECTION`](./Vonage%20Network%20Auth#fraud_prevention_and_detection)

The purpose

###### Returns

`void`

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`purpose`](../Vonage%20Network%20Auth#purpose-1)

##### scope

###### Get Signature

```ts
get scope(): Scope
```

Defined in: network-client/dist/networkClient.d.ts:61

Get the scope

###### Throws

If the scope is not set

###### Throws

If the scope is not valid

###### Returns

[`Scope`](./Vonage%20Network%20Auth#scope)

The scope

###### Set Signature

```ts
set scope(value): void
```

Defined in: network-client/dist/networkClient.d.ts:69

Set the scope

###### Throws

If the scope is not valid

###### Throws

If the scope is not set

###### Parameters

###### value

[`Scope`](./Vonage%20Network%20Auth#scope)

The scope

###### Returns

`void`

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`scope`](../Vonage%20Network%20Auth#scope-1)

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Defined in: network-client/dist/networkClient.d.ts:78

Add authentication to the auth

This will make the calls to get a network token if required.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request to add authentication to

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

The request with authentication added

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`addAuthenticationToRequest`](../Vonage%20Network%20Auth#addauthenticationtorequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`addBasicAuthToRequest`](../Vonage%20Network%20Auth#addbasicauthtorequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`addJWTToRequest`](../Vonage%20Network%20Auth#addjwttorequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`addQueryKeySecretToRequest`](../Vonage%20Network%20Auth#addquerykeysecrettorequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`addQueryKeySecretToRequestBody`](../Vonage%20Network%20Auth#addquerykeysecrettorequestbody)

##### buildOIDCURL()

```ts
buildOIDCURL(state?): string
```

Defined in: network-client/dist/networkClient.d.ts:85

Build the URL for the OIDC flow

###### Parameters

###### state?

`string`

The state to use

###### Returns

`string`

The URL for the OIDC flow

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`buildOIDCURL`](../Vonage%20Network%20Auth#buildoidcurl)

##### exchangeCodeForToken()

```ts
exchangeCodeForToken(code): Promise<NetworkTokenResponse>
```

Defined in: network-client/dist/networkClient.d.ts:92

Exchange the code for a network token

###### Parameters

###### code

`string`

The code to exchange

###### Returns

`Promise`\<[`NetworkTokenResponse`](./Vonage%20Network%20Auth#networktokenresponse)\>

The network token token

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`exchangeCodeForToken`](../Vonage%20Network%20Auth#exchangecodefortoken)

##### getCIBAAccessToken()

```ts
protected getCIBAAccessToken(cibaRequestId): Promise<NetworkTokenResponse>
```

Defined in: network-client/dist/networkClient.d.ts:106

Get a network token

###### Parameters

###### cibaRequestId

`string`

The CIBA request id

###### Returns

`Promise`\<[`NetworkTokenResponse`](./Vonage%20Network%20Auth#networktokenresponse)\>

The network token data

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`getCIBAAccessToken`](../Vonage%20Network%20Auth#getcibaaccesstoken)

##### getCIBARequestId()

```ts
protected getCIBARequestId(): Promise<string>
```

Defined in: network-client/dist/networkClient.d.ts:112

Get an CIBA request id

###### Returns

`Promise`\<`string`\>

The CIBA request id

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`getCIBARequestId`](../Vonage%20Network%20Auth#getcibarequestid)

##### getCIBAToken()

```ts
protected getCIBAToken(): Promise<void>
```

Defined in: network-client/dist/networkClient.d.ts:99

Get the access token for the CIBA flow

This is a two step process. First we need to get an CIBA request id,
then we can use that to get a network token.

###### Returns

`Promise`\<`void`\>

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`getCIBAToken`](../Vonage%20Network%20Auth#getcibatoken)

##### getConfig()

```ts
getConfig(): ConfigParams
```

Defined in: server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`getConfig`](../Vonage%20Network%20Auth#getconfig)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`parseResponse`](../Vonage%20Network%20Auth#parseresponse)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`prepareBody`](../Vonage%20Network%20Auth#preparebody)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`prepareRequest`](../Vonage%20Network%20Auth#preparerequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendDeleteRequest`](../Vonage%20Network%20Auth#senddeleterequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendFormSubmitRequest`](../Vonage%20Network%20Auth#sendformsubmitrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendGetRequest`](../Vonage%20Network%20Auth#sendgetrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendPatchRequest`](../Vonage%20Network%20Auth#sendpatchrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendPostRequest`](../Vonage%20Network%20Auth#sendpostrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendPutRequest`](../Vonage%20Network%20Auth#sendputrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendRequest`](../Vonage%20Network%20Auth#sendrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendRequestWithData`](../Vonage%20Network%20Auth#sendrequestwithdata)

##### verifyPhoneNumber()

```ts
verifyPhoneNumber(phoneNumber, accessToken?): Promise<boolean>
```

Defined in: [network-number-verification/lib/numberVerification.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/network-number-verification/lib/numberVerification.ts#L18)

###### Parameters

###### phoneNumber

`string`

###### accessToken?

`string`

###### Returns

`Promise`\<`boolean`\>

## Type Aliases

### NumberVerificationRequest

```ts
type NumberVerificationRequest = object;
```

Defined in: [network-number-verification/lib/types/requests/numberVerificationRequest.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/network-number-verification/lib/types/requests/numberVerificationRequest.ts#L1)

#### Type declaration

##### phoneNumber

```ts
phoneNumber: string;
```

The phone number to verify.

***

### NumberVerificationResponse

```ts
type NumberVerificationResponse = object;
```

Defined in: [network-number-verification/lib/types/responses/numberVerificationResponse.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/7bd92560ff43192b99dba037a617e2fe049b0b3a/packages/network-number-verification/lib/types/responses/numberVerificationResponse.ts#L1)

#### Type declaration

##### devicePhoneNumberVerified

```ts
devicePhoneNumberVerified: boolean;
```

The phone number that was verified.
