[**Vonage Network Number Verification**](index.md)

***

[Documentation](./HOME) / Vonage Network Number Verification

# Vonage Network Number Verification

## Classes

### NumberVerificationClient

#### Extends

- [`NetworkClient`](./Vonage%20Network%20Auth#networkclient)

#### Constructors

##### new NumberVerificationClient()

```ts
new NumberVerificationClient(auth, config?): NumberVerificationClient
```

###### Parameters

###### auth

[`NetworkAuthParameters`](./Vonage%20Network%20Auth#networkauthparameters)

###### config?

[`NetworkConfigParameters`](./Vonage%20Network%20Auth#networkconfigparameters)

###### Returns

[`NumberVerificationClient`](./Vonage-Network-Number-Verification.md)

###### Overrides

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`constructor`](../Vonage%20Network%20Auth#constructors-4)

###### Defined in

[network-number-verification/lib/numberVerification.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/network-number-verification/lib/numberVerification.ts#L11)

#### Properties

##### \_msisdn

```ts
protected _msisdn: string;
```

The msisdn that will be used for API calls

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`_msisdn`](../Vonage%20Network%20Auth#_msisdn)

###### Defined in

network-client/dist/networkClient.d.ts:21

##### \_purpose?

```ts
protected optional _purpose: Purpose;
```

The purpose for the scope

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`_purpose`](../Vonage%20Network%20Auth#_purpose)

###### Defined in

network-client/dist/networkClient.d.ts:25

##### \_scope?

```ts
protected optional _scope: Scope;
```

The scope for the token

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`_scope`](../Vonage%20Network%20Auth#_scope)

###### Defined in

network-client/dist/networkClient.d.ts:29

##### accessToken?

```ts
protected optional accessToken: string;
```

The current token

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`accessToken`](../Vonage%20Network%20Auth#accesstoken)

###### Defined in

network-client/dist/networkClient.d.ts:13

##### auth

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`auth`](../Vonage%20Network%20Auth#auth)

###### Defined in

server-client/dist/lib/client.d.ts:24

##### authType?

```ts
protected optional authType: AuthenticationType;
```

The type of authentication used for the client's requests.

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`authType`](../Vonage%20Network%20Auth#authtype)

###### Defined in

server-client/dist/lib/client.d.ts:20

##### config

```ts
protected config: NetworkConfigParameters;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`config`](../Vonage%20Network%20Auth#config)

###### Defined in

network-client/dist/networkClient.d.ts:33

##### expires

```ts
protected expires: number;
```

Timestamp until the token expires

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`expires`](../Vonage%20Network%20Auth#expires)

###### Defined in

network-client/dist/networkClient.d.ts:17

##### gettingToken

```ts
protected gettingToken: boolean;
```

Flags if we are currently getting a token

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`gettingToken`](../Vonage%20Network%20Auth#gettingtoken)

###### Defined in

network-client/dist/networkClient.d.ts:9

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`transformers`](../Vonage%20Network%20Auth#transformers)

###### Defined in

server-client/dist/lib/client.d.ts:11

#### Accessors

##### msisdn

###### Get Signature

```ts
get msisdn(): string
```

Get the msisdn

###### Throws

If the msisdn is not set

###### Returns

`string`

The msisdn

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`msisdn`](../Vonage%20Network%20Auth#msisdn)

###### Defined in

network-client/dist/networkClient.d.ts:40

##### purpose

###### Get Signature

```ts
get purpose(): Purpose
```

Get the purpose

###### Throws

If the purpose is not set

###### Throws

If the purpose is not valid

###### Returns

`Purpose`

The purpose

###### Set Signature

```ts
set purpose(value): void
```

Set the purpose

###### Parameters

###### value

`Purpose`

The purpose

###### Returns

`void`

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`purpose`](../Vonage%20Network%20Auth#purpose-1)

###### Defined in

network-client/dist/networkClient.d.ts:48

##### scope

###### Get Signature

```ts
get scope(): Scope
```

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

###### Defined in

network-client/dist/networkClient.d.ts:61

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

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

###### Defined in

network-client/dist/networkClient.d.ts:78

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`addBasicAuthToRequest`](../Vonage%20Network%20Auth#addbasicauthtorequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`addJWTToRequest`](../Vonage%20Network%20Auth#addjwttorequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`addQueryKeySecretToRequest`](../Vonage%20Network%20Auth#addquerykeysecrettorequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`addQueryKeySecretToRequestBody`](../Vonage%20Network%20Auth#addquerykeysecrettorequestbody)

###### Defined in

server-client/dist/lib/client.d.ts:50

##### buildOIDCURL()

```ts
buildOIDCURL(state?): string
```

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

###### Defined in

network-client/dist/networkClient.d.ts:85

##### exchangeCodeForToken()

```ts
exchangeCodeForToken(code): Promise<NetworkTokenResponse>
```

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

###### Defined in

network-client/dist/networkClient.d.ts:92

##### getCIBAAccessToken()

```ts
protected getCIBAAccessToken(cibaRequestId): Promise<NetworkTokenResponse>
```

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

###### Defined in

network-client/dist/networkClient.d.ts:106

##### getCIBARequestId()

```ts
protected getCIBARequestId(): Promise<string>
```

Get an CIBA request id

###### Returns

`Promise`\<`string`\>

The CIBA request id

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`getCIBARequestId`](../Vonage%20Network%20Auth#getcibarequestid)

###### Defined in

network-client/dist/networkClient.d.ts:112

##### getCIBAToken()

```ts
protected getCIBAToken(): Promise<void>
```

Get the access token for the CIBA flow

This is a two step process. First we need to get an CIBA request id,
then we can use that to get a network token.

###### Returns

`Promise`\<`void`\>

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`getCIBAToken`](../Vonage%20Network%20Auth#getcibatoken)

###### Defined in

network-client/dist/networkClient.d.ts:99

##### getConfig()

```ts
getConfig(): ConfigParams
```

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`getConfig`](../Vonage%20Network%20Auth#getconfig)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`parseResponse`](../Vonage%20Network%20Auth#parseresponse)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`prepareBody`](../Vonage%20Network%20Auth#preparebody)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`prepareRequest`](../Vonage%20Network%20Auth#preparerequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendDeleteRequest`](../Vonage%20Network%20Auth#senddeleterequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendFormSubmitRequest`](../Vonage%20Network%20Auth#sendformsubmitrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendGetRequest`](../Vonage%20Network%20Auth#sendgetrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendPatchRequest`](../Vonage%20Network%20Auth#sendpatchrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendPostRequest`](../Vonage%20Network%20Auth#sendpostrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendPutRequest`](../Vonage%20Network%20Auth#sendputrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendRequest`](../Vonage%20Network%20Auth#sendrequest)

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

[`NetworkClient`](./Vonage%20Network%20Auth/globals.md#networkclient).[`sendRequestWithData`](../Vonage%20Network%20Auth#sendrequestwithdata)

###### Defined in

server-client/dist/lib/client.d.ts:135

##### verifyPhoneNumber()

```ts
verifyPhoneNumber(phoneNumber, accessToken?): Promise<boolean>
```

###### Parameters

###### phoneNumber

`string`

###### accessToken?

`string`

###### Returns

`Promise`\<`boolean`\>

###### Defined in

[network-number-verification/lib/numberVerification.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/network-number-verification/lib/numberVerification.ts#L18)

## Type Aliases

### NumberVerificationRequest

```ts
type NumberVerificationRequest: object;
```

#### Type declaration

##### phoneNumber

```ts
phoneNumber: string;
```

The phone number to verify.

#### Defined in

[network-number-verification/lib/types/requests/numberVerificationRequest.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/network-number-verification/lib/types/requests/numberVerificationRequest.ts#L1)

***

### NumberVerificationResponse

```ts
type NumberVerificationResponse: object;
```

#### Type declaration

##### devicePhoneNumberVerified

```ts
devicePhoneNumberVerified: boolean;
```

The phone number that was verified.

#### Defined in

[network-number-verification/lib/types/responses/numberVerificationResponse.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/3ecb9786e211cfe9d40fb8c54f60b20e340c61b2/packages/network-number-verification/lib/types/responses/numberVerificationResponse.ts#L1)
