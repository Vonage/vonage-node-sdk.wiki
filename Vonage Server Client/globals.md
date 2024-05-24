[**Vonage Server Client**](index.md) • **Docs**

***

[Documentation](../packages.md) / Vonage Server Client

# Vonage Server Client

## Enumerations

### AuthenticationType

Enum representing the different types of authentication methods
supported by the Vonage APIs.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `BASIC` | `"basic"` | <p>**Description**</p><p>Basic authentication using a base64-encoded string.</p> |
| `JWT` | `"jwt"` | <p>**Description**</p><p>JSON Web Token (JWT) authentication.</p> |
| `KEY_SECRET` | `"key_secret"` | <p>**Description**</p><p>Authentication using both API key and secret in the request body.</p><p>**Deprecated**</p><p>This method is deprecated.</p> |
| `QUERY_KEY_SECRET` | `"query_key_secret"` | <p>**Description**</p><p>Authentication using API key and secret in the query parameters.</p> |
| `SIGNATURE` | `"signature"` | <p>**Description**</p><p>HMAC signature-based authentication.</p> |

***

### GenericErrors

Enum representing the different types of generic error codes
that might be returned by the Vonage APIs.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `ACCEPT_HEADER` | `"accept-header"` | The provided Accept header in the request is invalid. Invalid Accept header provided. Most Vonage APIs only send back application/json. Check the API documentation for the specific API you're working with for a complete list of supported data types. |
| `ACCOUNT_SUSPENDED` | `"account-suspended"` | The account has been suspended. This account has been suspended. Contact support@api.vonage.com for more information. |
| `APPLICATION_SUSPENDED` | `"application-suspended"` | The application associated with the request has been suspended. This application has been suspended. Re-enable the application or create a new application to use. |
| `CONTENT_TYPE_HEADER` | `"content-type-header"` | The provided Content-Type header in the request is invalid. Invalid Content-Type header provided. Most Vonage APIs only accept application/ json. Check the API documentation for the specific API you're working with for a complete list of supported data types. |
| `FORBIDDEN` | `"forbidden"` | The authenticated user does not have access to the requested resource. Your account does not have permission to perform this action. Check that you're using the correct credentials and that your account has this feature enabled. |
| `INVALID_API_KEY` | `"invalid-api-key"` | The provided API key is invalid. The API key provided does not exist in our system, or you do not have access. Modify your request to provide a valid API key. |
| `INVALID_ID` | `"invalid-id"` | The provided ID in the request is invalid. The ID provided does not exist in our system. Modify your request to provide a valid ID. |
| `INVALID_IP` | `"invalid-ip"` | The request originates from an unauthorized IP address. The source IP address of the request is not in our allow list. Make a request from an allowed IP address, or add your current IP to the list of authorized addresses. |
| `INVALID_JSON` | `"invalid-json"` | The provided JSON in the request body is invalid. The request body did not contain valid JSON. Send a JSON request body, including a Content-Type header of application/json. |
| `INVALID_SIGNATURE` | `"invalid-signature"` | The provided signature is invalid. The signature provided did not validate. Check your signature secret and ensure you're following the correct signing process. |
| `JWT_EXPIRED` | `"jwt-expired"` | The provided JWT has expired. The JWT provided has expired. Generate a new JWT with an expiration date in the future. |
| `JWT_REVOKED` | `"jwt-revoked"` | The provided JWT has been revoked. The JWT provided has been revoked. Generate a new JWT using your private key. |
| `LOW_BALANCE` | `"low-balance"` | The account has insufficient funds. This request could not be performed due to your account balance being low. Top up your account in the Vonage Dashboard. |
| `MULTIPLE_AUTH_METHODS` | `"multiple-auth-methods"` | Multiple authentication methods were provided in the request. Provide exactly one authentication method. |
| `NOT_FOUND` | `"not-found"` | The requested resource could not be found. The requested resource does not exist, or you do not have access to it. Check both the URI that you're requesting and your authentication credentials. |
| `UNAUTHORIZED` | `"unauthorized"` | The provided credentials are incorrect or missing. You did not provide correct credentials. Check your authentication credentials; they can be found in the Vonage Dashboard. |
| `UNAVAILABLE_LEGAL` | `"unavailable-legal"` | The requested service is unavailable due to legal reasons. Vonage APIs are unavailable in the following areas due to international sanctions: Sudan, Syria, Crimea, North Korea, Iran, and Cuba. |
| `UNPROVISIONED` | `"unprovisioned"` | The account is not provisioned for the requested service. The credentials provided do not have access to the requested product. Check that your API key is correct and has been whitelisted. |
| `WRONG_VERB` | `"wrong-verb"` | The HTTP verb used in the request is not allowed. This endpoint does not support the HTTP verb that you requested. Read the API documentation to see which verbs your desired endpoint supports. |

## Classes

### Client

#### Extended by

- [`FileClient`](globals.md#fileclient)

#### Constructors

##### new Client()

```ts
new Client(credentials, options?): Client
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/globals.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](globals.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Client`](globals.md#client)

###### Source

[packages/server-client/lib/client.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L46)

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Source

[packages/server-client/lib/client.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L33)

##### authType?

```ts
protected optional authType: AuthenticationType = AuthenticationType.QUERY_KEY_SECRET;
```

The type of authentication used for the client's requests.

###### Source

[packages/server-client/lib/client.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L28)

##### config

```ts
protected config: ConfigParams;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Source

[packages/server-client/lib/client.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L38)

##### transformers

```ts
static transformers: __module = transfomers;
```

Static property containing utility transformers.

###### Source

[packages/server-client/lib/client.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L23)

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

###### Source

[packages/server-client/lib/client.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L71)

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

###### Source

[packages/server-client/lib/client.ts:359](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L359)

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

###### Source

[packages/server-client/lib/client.ts:329](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L329)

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

###### Source

[packages/server-client/lib/client.ts:290](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L290)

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

###### Source

[packages/server-client/lib/client.ts:129](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L129)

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

###### Source

[packages/server-client/lib/client.ts:145](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L145)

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

###### Source

[packages/server-client/lib/client.ts:167](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L167)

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

###### Source

[packages/server-client/lib/client.ts:187](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L187)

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

###### Source

[packages/server-client/lib/client.ts:201](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L201)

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

###### Source

[packages/server-client/lib/client.ts:215](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L215)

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

###### Source

[packages/server-client/lib/client.ts:251](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L251)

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

###### Source

[packages/server-client/lib/client.ts:230](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L230)

***

### FileClient

A client for downloading files from Vonage.

#### Extends

- [`Client`](globals.md#client)

#### Constructors

##### new FileClient()

```ts
new FileClient(credentials, options?): FileClient
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/globals.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](globals.md#configparams)

Optional configuration settings for the client.

###### Returns

[`FileClient`](globals.md#fileclient)

###### Inherited from

[`Client`](globals.md#client).[`constructor`](globals.md#constructors)

###### Source

[packages/server-client/lib/client.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L46)

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](globals.md#client).[`auth`](globals.md#auth)

###### Source

[packages/server-client/lib/client.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L33)

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.JWT;
```

The type of authentication used for the client's requests.

###### Overrides

[`Client`](globals.md#client).[`authType`](globals.md#authtype)

###### Source

[packages/server-client/lib/fileClient.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/fileClient.ts#L17)

##### config

```ts
protected config: ConfigParams;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](globals.md#client).[`config`](globals.md#config)

###### Source

[packages/server-client/lib/client.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L38)

##### saveFilePath

```ts
protected saveFilePath: string = '';
```

###### Source

[packages/server-client/lib/fileClient.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/fileClient.ts#L19)

##### transformers

```ts
static transformers: __module = transfomers;
```

Static property containing utility transformers.

###### Inherited from

[`Client`](globals.md#client).[`transformers`](globals.md#transformers)

###### Source

[packages/server-client/lib/client.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L23)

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

[`Client`](globals.md#client).[`addAuthenticationToRequest`](globals.md#addauthenticationtorequest)

###### Source

[packages/server-client/lib/client.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L71)

##### downloadFile()

```ts
downloadFile(file, path): Promise<void>
```

Downloads a file from Vonage and saves it to a specified path.

###### Parameters

• **file**: `string`

The URL or ID of the file to be downloaded.

• **path**: `string`

The path where the downloaded file should be saved.

###### Returns

`Promise`\<`void`\>

Resolves when the file is successfully downloaded and saved.

###### Throws

Throws an error if the file could not be downloaded or saved.

###### Source

[packages/server-client/lib/fileClient.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/fileClient.ts#L31)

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

[`Client`](globals.md#client).[`parseResponse`](globals.md#parseresponse)

###### Source

[packages/server-client/lib/client.ts:359](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L359)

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

[`Client`](globals.md#client).[`prepareBody`](globals.md#preparebody)

###### Source

[packages/server-client/lib/client.ts:329](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L329)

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

[`Client`](globals.md#client).[`prepareRequest`](globals.md#preparerequest)

###### Source

[packages/server-client/lib/client.ts:290](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L290)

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

[`Client`](globals.md#client).[`sendDeleteRequest`](globals.md#senddeleterequest)

###### Source

[packages/server-client/lib/client.ts:129](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L129)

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

[`Client`](globals.md#client).[`sendFormSubmitRequest`](globals.md#sendformsubmitrequest)

###### Source

[packages/server-client/lib/client.ts:145](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L145)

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

[`Client`](globals.md#client).[`sendGetRequest`](globals.md#sendgetrequest)

###### Source

[packages/server-client/lib/client.ts:167](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L167)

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

[`Client`](globals.md#client).[`sendPatchRequest`](globals.md#sendpatchrequest)

###### Source

[packages/server-client/lib/client.ts:187](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L187)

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

[`Client`](globals.md#client).[`sendPostRequest`](globals.md#sendpostrequest)

###### Source

[packages/server-client/lib/client.ts:201](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L201)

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

[`Client`](globals.md#client).[`sendPutRequest`](globals.md#sendputrequest)

###### Source

[packages/server-client/lib/client.ts:215](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L215)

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

[`Client`](globals.md#client).[`sendRequest`](globals.md#sendrequest)

###### Source

[packages/server-client/lib/client.ts:251](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L251)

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

[`Client`](globals.md#client).[`sendRequestWithData`](globals.md#sendrequestwithdata)

###### Source

[packages/server-client/lib/client.ts:230](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/client.ts#L230)

## Type Aliases

### APILink

```ts
type APILink: object;
```

Represents a link object in the HAL format.

#### See

[https://tools.ietf.org/html/rfc5988](https://tools.ietf.org/html/rfc5988) for more details on Web Linking.

#### Type declaration

##### href

```ts
href: string;
```

The URL of the link.

#### Source

[packages/server-client/lib/types/APILink.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/types/APILink.ts#L7)

***

### APILinks

```ts
type APILinks: object;
```

Represents a set of links in the HAL format.

#### See

[https://tools.ietf.org/html/draft-kelly-json-hal-08](https://tools.ietf.org/html/draft-kelly-json-hal-08) for more details on HAL format.

#### Type declaration

##### \_links?

```ts
optional _links: object;
```

The set of links.

##### \_links.first?

```ts
optional first: APILink;
```

The link for the first page of resources.

##### \_links.last?

```ts
optional last: APILink;
```

The link for the last page of resources.

##### \_links.next?

```ts
optional next: APILink;
```

The link for the next page of resources.

##### \_links.prev?

```ts
optional prev: APILink;
```

The link for the previous page of resources.

##### \_links.self

```ts
self: APILink;
```

The link for the current resource.

#### Source

[packages/server-client/lib/types/APILinks.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/types/APILinks.ts#L9)

***

### ConfigParams

```ts
type ConfigParams: object;
```

Type defining configuration parameters for API requests.

#### See

[https://github.com/vonage/vetch](https://github.com/vonage/vetch) for more information on ResponseTypes.

#### Type declaration

##### apiHost?

```ts
optional apiHost: string;
```

The host for general API requests.

##### appendUserAgent?

```ts
optional appendUserAgent: string;
```

A string to append to the User-Agent header in API requests.

##### meetingsHost?

```ts
optional meetingsHost: string;
```

The host for meetings-related API requests.

##### proactiveHost?

```ts
optional proactiveHost: string;
```

The host for proactive API requests.

##### ~~responseType?~~

```ts
optional responseType: ResponseTypes;
```

The desired response type for API requests.

###### Deprecated

The client will now use the `content-type` header to decode the
response properly

##### restHost?

```ts
optional restHost: string;
```

The host for REST API requests.

##### timeout?

```ts
optional timeout: number;
```

The maximum time, in milliseconds, to wait for API responses.

##### videoHost?

```ts
optional videoHost: string;
```

The host for video-related API requests.

#### Source

[packages/server-client/lib/types/ConfigParams.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/types/ConfigParams.ts#L8)

***

### TransformFunction()

```ts
type TransformFunction: (key) => string;
```

#### Parameters

• **key**: `string`

#### Returns

`string`

#### Source

[packages/server-client/lib/transformers.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/transformers.ts#L7)

## Functions

### camelCaseObjectKeys()

```ts
function camelCaseObjectKeys(...ts): Record<string | number, unknown>
```

Transforms the keys of an object to camelCase.

#### Parameters

• ...**ts**: [`Record`\<`string` \| `number`, `unknown`\>, `boolean`, `boolean`]

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with camelCased keys.

#### Source

[packages/server-client/lib/transformers.ts:74](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/transformers.ts#L74)

***

### kebabCaseObjectKeys()

```ts
function kebabCaseObjectKeys(...ts): Record<string | number, unknown>
```

Transforms the keys of an object to kebab-case.

#### Parameters

• ...**ts**: [`Record`\<`string` \| `number`, `unknown`\>, `boolean`, `boolean`]

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with kebab-cased keys.

#### Source

[packages/server-client/lib/transformers.ts:94](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/transformers.ts#L94)

***

### omit()

```ts
function omit(keys, obj): Record<string | number, unknown>
```

Omit keys from an object.

#### Parameters

• **keys**: `string`[]

The keys to omit.

• **obj**: `Record`\<`string` \| `number`, `unknown`\>

The object from which to omit keys.

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with omitted keys.

#### Source

[packages/server-client/lib/transformers.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/transformers.ts#L105)

***

### snakeCaseObjectKeys()

```ts
function snakeCaseObjectKeys(...ts): Record<string | number, unknown>
```

Transforms the keys of an object to snake_case.

#### Parameters

• ...**ts**: [`Record`\<`string` \| `number`, `unknown`\>, `boolean`, `boolean`]

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with snake_cased keys.

#### Source

[packages/server-client/lib/transformers.ts:84](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/transformers.ts#L84)

***

### transformObjectKeys()

```ts
function transformObjectKeys(
   transformFn, 
   objectToTransform, 
   deep?, 
preserve?): Record<string | number, unknown>
```

Transforms the keys of an object based on a provided transformation function.

#### Parameters

• **transformFn**: [`TransformFunction`](globals.md#transformfunction)

The function to transform the object's keys.

• **objectToTransform**: `Record`\<`string` \| `number`, `unknown`\>

The object whose keys are to be transformed.

• **deep?**: `boolean`= `false`

Whether to deeply transform nested object keys.

• **preserve?**: `boolean`= `false`

Whether to preserve the original object's keys.

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with transformed keys.

#### Source

[packages/server-client/lib/transformers.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/server-client/lib/transformers.ts#L19)
