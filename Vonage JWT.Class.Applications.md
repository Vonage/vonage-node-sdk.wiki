[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / Applications

# Class: Applications

## Extends

- [`Client`](Vonage%20Server%20Client.Class.Client.md)

## Constructors

### new Applications()

> **new Applications**(`credentials`, `options`?): [`Applications`](Vonage%20JWT.Class.Applications.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md) \| [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`Applications`](Vonage%20JWT.Class.Applications.md)

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`constructor`](Vonage%20Server%20Client.Class.Client.md#constructors)

#### Source

server-client/dist/client.d.ts:30

## Properties

### auth

> `protected` **auth**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md)

The authentication instance responsible for generating authentication headers and query parameters.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`auth`](Vonage%20Server%20Client.Class.Client.md#auth)

#### Source

server-client/dist/client.d.ts:19

***

### authType

> **authType**: [`AuthenticationType`](Vonage%20Server%20Client.Enumeration.AuthenticationType.md) = `AuthenticationType.BASIC`

The type of authentication used for the client's requests.

#### Overrides

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`authType`](Vonage%20Server%20Client.Class.Client.md#authtype)

#### Source

[applications/lib/applications.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/applications.ts#L58)

***

### config

> `protected` **config**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Configuration settings for the client, including default hosts for various services and other request settings.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`config`](Vonage%20Server%20Client.Class.Client.md#config)

#### Source

server-client/dist/client.d.ts:23

***

### transformers

> `static` **transformers**: `__module`

Static property containing utility transformers.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`transformers`](Vonage%20Server%20Client.Class.Client.md#transformers)

#### Source

server-client/dist/client.d.ts:11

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`addAuthenticationToRequest`](Vonage%20Server%20Client.Class.Client.md#addauthenticationtorequest)

#### Source

server-client/dist/client.d.ts:37

***

### createApplication()

> **createApplication**(`application`): `Promise`\<[`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md)\>

Creates a new application with the provided details.

#### Parameters

• **application**: [`Application`](Vonage%20JWT.Type.Application.md)

The application details to be created.

#### Returns

`Promise`\<[`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md)\>

- A promise resolving to the created application.

#### See

API Specification [https://developer.vonage.com/en/api/application.v2#createApplication](https://developer.vonage.com/en/api/application.v2#createApplication)

#### Example

Create a new application

```ts
const application = await applicationClient.createApplication({
  name: 'My Application',
  capabilities: {
    voice: {
      webhooks: {
        answerUrl: {
          address: 'https://example.com/answer',
          httpMethod: 'GET'
        },
        eventUrl: {
          address: 'https://example.com/event',
          httpMethod: 'POST'
        }
      }
    }
  }
});

console.log(application.id);
```

#### Source

[applications/lib/applications.ts:205](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/applications.ts#L205)

***

### deleteApplication()

> **deleteApplication**(`applicationId`): `Promise`\<`void`\>

Deletes an application by its unique identifier.

#### Parameters

• **applicationId**: `string`

The unique identifier of the application to delete.

#### Returns

`Promise`\<`void`\>

- A promise indicating the successful deletion of the application.

#### See

API Specification [https://developer.vonage.com/en/api/application.v2#deleteApplication](https://developer.vonage.com/en/api/application.v2#deleteApplication)

#### Example

Delete an application

```ts
await applicationClient.deleteApplication(APPLICATION_ID);
```

#### Source

[applications/lib/applications.ts:286](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/applications.ts#L286)

***

### getApplication()

> **getApplication**(`applicationId`): `Promise`\<[`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md)\>

Retrieves an application by its unique identifier.

#### Parameters

• **applicationId**: `string`

The unique identifier of the application to retrieve.

#### Returns

`Promise`\<[`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md)\>

- A promise resolving to the retrieved application.

#### See

API Specification [https://developer.vonage.com/en/api/application.v2#getApplication](https://developer.vonage.com/en/api/application.v2#getApplication)

#### Example

Retrieve an application  

```ts
const application = await applicationClient.getApplication(APPLICATION_ID);
console.log(application.name);
```

#### Source

[applications/lib/applications.ts:232](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/applications.ts#L232)

***

### getApplicationPage()

> **getApplicationPage**(`filter`): `Promise`\<[`ApplicationPageList`](Vonage%20JWT.Type.ApplicationPageList.md)\>

Retrieves a page of applications based on filter parameters.

#### Parameters

• **filter**: [`ListApplicationParams`](Vonage%20JWT.Type.ListApplicationParams.md)

The filter parameters for pagination.

#### Returns

`Promise`\<[`ApplicationPageList`](Vonage%20JWT.Type.ApplicationPageList.md)\>

- A promise resolving to a page of applications.

#### Remarks

This will return the `snake_case` and the `camelCase` response. Using
`snake_case` is considered deprecated

#### See

API Specification [https://developer.vonage.com/en/api/application.v2#listApplication](https://developer.vonage.com/en/api/application.v2#listApplication)

#### Example

Get a single page of applications

```ts
const applications = await applicationClient.getApplicationPage({
  page: 1,
  size: 10
});

applications.applications.forEach(application => {
  console.log(application.name);
});
```

#### Source

[applications/lib/applications.ts:151](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/applications.ts#L151)

***

### listAllApplications()

> **listAllApplications**(`params`?): `AsyncGenerator`\<[`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md), `void` & [`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md), `undefined`\>

Retrieves all applications, iterating over paginated results.

#### Parameters

• **params?**: [`ListApplicationParams`](Vonage%20JWT.Type.ListApplicationParams.md)= `{}`

Optional filter parameters.

#### Returns

`AsyncGenerator`\<[`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md), `void` & [`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md), `undefined`\>

- An asynchronous generator.

#### Remarks

This will keep calling the API until there are no pages left. This will
return the `snake_case` and the `camelCase` response. Using `snake_case`
is considered deprecated

#### Yields

- Yields application items.

#### Example

List applications with pagination using an iterator

```ts
for await (const application of applicationClient.listAllApplications()) {
  console.log(application.name);
}
```

#### Source

[applications/lib/applications.ts:111](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/applications.ts#L111)

***

### listApplications()

> **listApplications**(`params`): `Promise`\<[`ApplicationPageList`](Vonage%20JWT.Type.ApplicationPageList.md)\>

Retrieves a list of applications with optional pagination parameters.

#### Parameters

• **params**: [`ListApplicationParams`](Vonage%20JWT.Type.ListApplicationParams.md)

The filter parameters.

#### Returns

`Promise`\<[`ApplicationPageList`](Vonage%20JWT.Type.ApplicationPageList.md)\>

- A promise resolving to the list of applications.

#### Remarks

This is used to get a specific page of applications. This will
return the `snake_case` and the `camelCase` response. Using `snake_case`
is considered deprecated

#### See

API Specification [https://developer.vonage.com/en/api/application.v2#listApplication](https://developer.vonage.com/en/api/application.v2#listApplication)

#### Example

List a single page of applications 

```ts
const applications = await applicationClient.listApplications({});

applications.applications.forEach(application => {
  console.log(application.name);
});
```

#### Source

[applications/lib/applications.ts:84](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/applications.ts#L84)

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`parseResponse`](Vonage%20Server%20Client.Class.Client.md#parseresponse)

#### Source

server-client/dist/client.d.ts:134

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`prepareBody`](Vonage%20Server%20Client.Class.Client.md#preparebody)

#### Source

server-client/dist/client.d.ts:124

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`prepareRequest`](Vonage%20Server%20Client.Class.Client.md#preparerequest)

#### Source

server-client/dist/client.d.ts:117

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendDeleteRequest`](Vonage%20Server%20Client.Class.Client.md#senddeleterequest)

#### Source

server-client/dist/client.d.ts:44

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendFormSubmitRequest`](Vonage%20Server%20Client.Class.Client.md#sendformsubmitrequest)

#### Source

server-client/dist/client.d.ts:52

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendGetRequest`](Vonage%20Server%20Client.Class.Client.md#sendgetrequest)

#### Source

server-client/dist/client.d.ts:60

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendPatchRequest`](Vonage%20Server%20Client.Class.Client.md#sendpatchrequest)

#### Source

server-client/dist/client.d.ts:70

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendPostRequest`](Vonage%20Server%20Client.Class.Client.md#sendpostrequest)

#### Source

server-client/dist/client.d.ts:80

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendPutRequest`](Vonage%20Server%20Client.Class.Client.md#sendputrequest)

#### Source

server-client/dist/client.d.ts:90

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendRequest`](Vonage%20Server%20Client.Class.Client.md#sendrequest)

#### Source

server-client/dist/client.d.ts:110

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

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`sendRequestWithData`](Vonage%20Server%20Client.Class.Client.md#sendrequestwithdata)

#### Source

server-client/dist/client.d.ts:101

***

### updateApplication()

> **updateApplication**(`application`): `Promise`\<[`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md)\>

Updates an existing application with the provided details.

#### Parameters

• **application**: [`Application`](Vonage%20JWT.Type.Application.md)

The application details to be updated.

#### Returns

`Promise`\<[`MergedApplication`](Vonage%20JWT.Type.MergedApplication.md)\>

- A promise resolving to the updated application.

#### See

API Specification [https://developer.vonage.com/en/api/application.v2#updateApplication](https://developer.vonage.com/en/api/application.v2#updateApplication)

#### Example

Update an application  

```ts
const application = await applicationClient.updateApplication({
  id: APPLICATION_ID,
  name: 'My Application',
});
console.log(application.name);
```

#### Source

[applications/lib/applications.ts:261](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/applications.ts#L261)
