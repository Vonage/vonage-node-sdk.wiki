[**Vonage Server Client**](Vonage%20Server%20Client/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Server Client](Vonage%20Server%20Client/README.md) / Client

# Class: Client

## Extended by

- [`FileClient`](Vonage%20Server%20Client.Class.FileClient.md)

## Constructors

### new Client()

> **new Client**(`credentials`, `options`?): [`Client`](Vonage%20Server%20Client.Class.Client.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md) \| [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`Client`](Vonage%20Server%20Client.Class.Client.md)

#### Source

[packages/server-client/lib/client.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L46)

## Properties

### auth

> `protected` **auth**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md)

The authentication instance responsible for generating authentication headers and query parameters.

#### Source

[packages/server-client/lib/client.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L33)

***

### authType?

> `protected` `optional` **authType**: [`AuthenticationType`](Vonage%20Server%20Client.Enumeration.AuthenticationType.md) = `AuthenticationType.QUERY_KEY_SECRET`

The type of authentication used for the client's requests.

#### Source

[packages/server-client/lib/client.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L28)

***

### config

> `protected` **config**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Configuration settings for the client, including default hosts for various services and other request settings.

#### Source

[packages/server-client/lib/client.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L38)

***

### transformers

> `static` **transformers**: `__module` = `transfomers`

Static property containing utility transformers.

#### Source

[packages/server-client/lib/client.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L23)

## Methods

### addAuthenticationToRequest()

> **addAuthenticationToRequest**(`request`): `Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The request options to which authentication needs to be added.

#### Returns

`Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

- The request options with the added authentication.

#### Source

[packages/server-client/lib/client.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L71)

***

### parseResponse()

> `protected` **parseResponse**\<`T`\>(`request`, `response`): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Parses the response based on its content type.

#### Type parameters

• **T**

The expected type of the parsed response data.

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The request options.

• **response**: `Response`

The raw response from the request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The parsed response.

#### Source

[packages/server-client/lib/client.ts:359](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L359)

***

### prepareBody()

> `protected` **prepareBody**(`request`): `undefined` \| `string`

Prepares the body for the request based on the content type.

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The request options.

#### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

#### Source

[packages/server-client/lib/client.ts:329](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L329)

***

### prepareRequest()

> `protected` **prepareRequest**(`request`): `Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

Prepares the request with necessary headers, authentication, and query parameters.

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The initial request options.

#### Returns

`Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

- The modified request options.

#### Source

[packages/server-client/lib/client.ts:290](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L290)

***

### sendDeleteRequest()

> **sendDeleteRequest**\<`T`\>(`url`): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a DELETE request to the specified URL.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the DELETE request.

#### Source

[packages/server-client/lib/client.ts:129](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L129)

***

### sendFormSubmitRequest()

> **sendFormSubmitRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a POST request with form data to the specified URL.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the POST request.

#### Source

[packages/server-client/lib/client.ts:145](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L145)

***

### sendGetRequest()

> **sendGetRequest**\<`T`\>(`url`, `queryParams`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a GET request to the specified URL with optional query parameters.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the GET request.

#### Source

[packages/server-client/lib/client.ts:167](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L167)

***

### sendPatchRequest()

> **sendPatchRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a PATCH request to the specified URL with an optional payload.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the PATCH request.

#### Source

[packages/server-client/lib/client.ts:187](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L187)

***

### sendPostRequest()

> **sendPostRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a POST request to the specified URL with an optional payload.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the POST request.

#### Source

[packages/server-client/lib/client.ts:201](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L201)

***

### sendPutRequest()

> **sendPutRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a PUT request to the specified URL with an optional payload.

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the PUT request.

#### Source

[packages/server-client/lib/client.ts:215](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L215)

***

### sendRequest()

> **sendRequest**\<`T`\>(`request`): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a request adding necessary headers, handling authentication, and parsing the response.

#### Type parameters

• **T**

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The options defining the request, including URL, method, headers, and data.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The parsed response from the request.

#### Source

[packages/server-client/lib/client.ts:251](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L251)

***

### sendRequestWithData()

> **sendRequestWithData**\<`T`\>(`method`, `url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

#### Type parameters

• **T**

#### Parameters

• **method**: [`POST`](Vonage%20Vetch.Enumeration.HTTPMethods.md#post) \| [`PUT`](Vonage%20Vetch.Enumeration.HTTPMethods.md#put) \| [`PATCH`](Vonage%20Vetch.Enumeration.HTTPMethods.md#patch)

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

- The response from the request.

#### Source

[packages/server-client/lib/client.ts:230](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/client.ts#L230)
