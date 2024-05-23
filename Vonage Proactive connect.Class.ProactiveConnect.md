[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / ProactiveConnect

# Class: ProactiveConnect

Represents an API client for interacting with the Vonage Proactive Connect
API. This client provides methods for managing lists, list items, and
performing import/export operations.

## Extends

- [`Client`](Vonage%20Server%20Client.Class.Client.md)

## Constructors

### new ProactiveConnect()

> **new ProactiveConnect**(`credentials`, `options`?): [`ProactiveConnect`](Vonage%20Proactive%20connect.Class.ProactiveConnect.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md) \| [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`ProactiveConnect`](Vonage%20Proactive%20connect.Class.ProactiveConnect.md)

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`constructor`](Vonage%20Server%20Client.Class.Client.md#constructors)

#### Source

server-client/dist/client.d.ts:30

## Properties

### FORM\_BOUNDARY

> **FORM\_BOUNDARY**: `string` = `'-------------------------Vonage-Node_SDK'`

#### Source

[proactive-connect/lib/proactiveConnect.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L35)

***

### auth

> `protected` **auth**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md)

The authentication instance responsible for generating authentication headers and query parameters.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`auth`](Vonage%20Server%20Client.Class.Client.md#auth)

#### Source

server-client/dist/client.d.ts:19

***

### authType

> `protected` **authType**: [`AuthenticationType`](Vonage%20Server%20Client.Enumeration.AuthenticationType.md) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

#### Overrides

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`authType`](Vonage%20Server%20Client.Class.Client.md#authtype)

#### Source

[proactive-connect/lib/proactiveConnect.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L37)

***

### config

> `protected` **config**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Configuration settings for the client, including default hosts for various services and other request settings.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`config`](Vonage%20Server%20Client.Class.Client.md#config)

#### Source

server-client/dist/client.d.ts:23

***

### LIST\_WRITE\_KEYS

> `static` **LIST\_WRITE\_KEYS**: `string`[]

#### Source

[proactive-connect/lib/proactiveConnect.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L39)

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

### clearList()

> **clearList**(`listId`): `Promise`\<`true`\>

Clears all data from an existing list in the Vonage Proactive Connect API by its unique identifier.

#### Parameters

• **listId**: `string`

The unique identifier of the list to clear.

#### Returns

`Promise`\<`true`\>

A promise that resolves to `true` if the list is successfully cleared.

#### Throws

If there's an issue with the API request or the list clearing fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:142](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L142)

***

### createList()

> **createList**(`list`): `Promise`\<[`List`](Vonage%20Proactive%20connect.Type.List.md)\>

Creates a new list in the Vonage Proactive Connect API.

#### Parameters

• **list**: [`List`](Vonage%20Proactive%20connect.Type.List.md)

The list object representing the list to be created.

#### Returns

`Promise`\<[`List`](Vonage%20Proactive%20connect.Type.List.md)\>

A promise that resolves to the newly created list.

#### Throws

If there's an issue with the API request or the list creation fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L80)

***

### createListItem()

> **createListItem**\<`T`\>(`listId`, `item`): `Promise`\<[`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>\>

Creates a new list item in a specific list of the Vonage Proactive Connect API.

#### Type parameters

• **T**

#### Parameters

• **listId**: `string`

The unique identifier of the list to add the item to.

• **item**: [`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>

The list item object representing the item to be created.

#### Returns

`Promise`\<[`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>\>

A promise that resolves to the newly created list item.

#### Throws

If there's an issue with the API request or the list item creation fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:185](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L185)

***

### deleteList()

> **deleteList**(`listId`): `Promise`\<`true`\>

Updates an existing list in the Vonage Proactive Connect API by its unique identifier.

#### Parameters

• **listId**: `string`

The unique identifier of the list to update.

#### Returns

`Promise`\<`true`\>

A promise that resolves to the updated list.

#### Throws

If there's an issue with the API request or the list update fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:127](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L127)

***

### deleteListItem()

> **deleteListItem**(`listId`, `itemId`): `Promise`\<`true`\>

Deletes a specific list item by its unique identifier from a list in the Vonage Proactive Connect API.

#### Parameters

• **listId**: `string`

The unique identifier of the list containing the item to delete.

• **itemId**: `string`

The unique identifier of the list item to delete.

#### Returns

`Promise`\<`true`\>

A promise that resolves to `true` if the list item is successfully deleted.

#### Throws

If there's an issue with the API request or the list item deletion fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:253](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L253)

***

### downloadListItems()

> **downloadListItems**(`listId`, `file`): `Promise`\<`true`\>

Downloads a file containing all list items from a specific list in the Vonage Proactive Connect API.

#### Parameters

• **listId**: `string`

The unique identifier of the list to download items from.

• **file**: `string`

The path to the file where the list items will be saved.

#### Returns

`Promise`\<`true`\>

A promise that resolves to `true` if the list items are successfully downloaded and saved to the file.

#### Throws

If there's an issue with the API request or the file download fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:269](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L269)

***

### findAllListItems()

> **findAllListItems**\<`T`\>(`listId`, `params`): `AsyncGenerator`\<[`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>, `void` & [`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>, `undefined`\>

Retrieves all list items from a specific list in the Vonage Proactive Connect API.

#### Type parameters

• **T**

#### Parameters

• **listId**: `string`

The unique identifier of the list to retrieve items from.

• **params**: [`FindListItemParams`](Vonage%20Proactive%20connect.Type.FindListItemParams.md)= `{}`

Optional parameters for pagination and filtering.

#### Returns

`AsyncGenerator`\<[`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>, `void` & [`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>, `undefined`\>

An async generator that yields list items as they are retrieved.

#### Throws

If there's an issue with the API request.

#### Source

[proactive-connect/lib/proactiveConnect.ts:158](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L158)

***

### findAllLists()

> **findAllLists**(`params`): `AsyncGenerator`\<[`List`](Vonage%20Proactive%20connect.Type.List.md), `void` & [`List`](Vonage%20Proactive%20connect.Type.List.md), `undefined`\>

Retrieves all lists available in the Vonage Proactive Connect API.

#### Parameters

• **params**: [`FindListParams`](Vonage%20Proactive%20connect.Type.FindListParams.md)= `{}`

Optional parameters for pagination and filtering.

#### Returns

`AsyncGenerator`\<[`List`](Vonage%20Proactive%20connect.Type.List.md), `void` & [`List`](Vonage%20Proactive%20connect.Type.List.md), `undefined`\>

An async generator that yields lists as they are retrieved.

#### Throws

If there's an issue with the API request.

#### Source

[proactive-connect/lib/proactiveConnect.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L55)

***

### getListById()

> **getListById**(`listId`): `Promise`\<[`List`](Vonage%20Proactive%20connect.Type.List.md)\>

Retrieves a list by its unique identifier from the Vonage Proactive Connect API.

#### Parameters

• **listId**: `string`

The unique identifier of the list to retrieve.

#### Returns

`Promise`\<[`List`](Vonage%20Proactive%20connect.Type.List.md)\>

A promise that resolves to the retrieved list.

#### Throws

If there's an issue with the API request or the list retrieval fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:100](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L100)

***

### getListItemById()

> **getListItemById**\<`T`\>(`listId`, `itemId`): `Promise`\<[`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>\>

Retrieves a specific list item by its unique identifier from a list in the Vonage Proactive Connect API.

#### Type parameters

• **T**

#### Parameters

• **listId**: `string`

The unique identifier of the list containing the item.

• **itemId**: `string`

The unique identifier of the list item to retrieve.

#### Returns

`Promise`\<[`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>\>

A promise that resolves to the retrieved list item.

#### Throws

If there's an issue with the API request or the list item retrieval fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:208](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L208)

***

### importListItems()

> **importListItems**(`listId`, `file`): `Promise`\<[`ImportFileResponse`](Vonage%20Proactive%20connect.Type.ImportFileResponse.md)\>

Imports list items from a CSV file into a specific list in the Vonage Proactive Connect API.

#### Parameters

• **listId**: `string`

The unique identifier of the list to import items into.

• **file**: `string`

The path to the CSV file containing the list items to import.

#### Returns

`Promise`\<[`ImportFileResponse`](Vonage%20Proactive%20connect.Type.ImportFileResponse.md)\>

A promise that resolves to an import response containing details on the number of items inserted, updated, and deleted.

#### Throws

If there's an issue with the API request or the import process fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:287](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L287)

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

### updateList()

> **updateList**(`listId`, `list`): `Promise`\<[`List`](Vonage%20Proactive%20connect.Type.List.md)\>

#### Parameters

• **listId**: `string`

• **list**: [`List`](Vonage%20Proactive%20connect.Type.List.md)

#### Returns

`Promise`\<[`List`](Vonage%20Proactive%20connect.Type.List.md)\>

#### Source

[proactive-connect/lib/proactiveConnect.ts:107](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L107)

***

### updateListItem()

> **updateListItem**\<`T`\>(`listId`, `itemId`, `item`): `Promise`\<[`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>\>

Updates an existing list item in a specific list of the Vonage Proactive Connect API by its unique identifier.

#### Type parameters

• **T**

#### Parameters

• **listId**: `string`

The unique identifier of the list containing the item.

• **itemId**: `string`

The unique identifier of the list item to update.

• **item**: [`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>

The list item object representing the updated item.

#### Returns

`Promise`\<[`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`T`\>\>

A promise that resolves to the updated list item.

#### Throws

If there's an issue with the API request or the list item update fails.

#### Source

[proactive-connect/lib/proactiveConnect.ts:229](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/proactiveConnect.ts#L229)
