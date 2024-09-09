[**Vonage Proactive connect**](index.md) • **Docs**

***

[Documentation](./HOME) / Vonage Proactive connect

# Vonage Proactive connect

## Enumerations

### EventTypes

Enumeration representing different event types.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `ACTION_CALL_FAILED` | `"action-call-failed"` | Event type: Action call failed. | [proactive-connect/lib/enums/eventTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L13) |
| `ACTION_CALL_INFO` | `"action-call-info"` | Event type: Action call info. | [proactive-connect/lib/enums/eventTypes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L18) |
| `ACTION_CALL_SUCCEEDED` | `"action-call-succeeded"` | Event type: Action call succeeded. | [proactive-connect/lib/enums/eventTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L8) |
| `RECIPIENT_RESPONSE` | `"recipient-response"` | Event type: Recipient response. | [proactive-connect/lib/enums/eventTypes.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L23) |
| `RUN_ITEM_FAILED` | `"run-item-failed"` | Event type: Run item failed. | [proactive-connect/lib/enums/eventTypes.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L33) |
| `RUN_ITEM_SKIPPED` | `"run-item-skipped"` | Event type: Run item skipped. | [proactive-connect/lib/enums/eventTypes.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L28) |
| `RUN_ITEM_SUBMITTED` | `"run-item-submitted"` | Event type: Run item submitted. | [proactive-connect/lib/enums/eventTypes.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L38) |
| `RUN_ITEMS_EXCLUDED` | `"run-items-excluded"` | Event type: Run items excluded. | [proactive-connect/lib/enums/eventTypes.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L53) |
| `RUN_ITEMS_READY` | `"run-items-ready"` | Event type: Run items ready. | [proactive-connect/lib/enums/eventTypes.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L48) |
| `RUN_ITEMS_TOTAL` | `"run-items-total"` | Event type: Run items total. | [proactive-connect/lib/enums/eventTypes.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/eventTypes.ts#L43) |

***

### SortOrder

Enumeration representing sorting order.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `ASC` | `"asc"` | Ascending order. | [proactive-connect/lib/enums/sortOrder.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/sortOrder.ts#L8) |
| `DESC` | `"desc"` | Descending order. | [proactive-connect/lib/enums/sortOrder.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/sortOrder.ts#L13) |

***

### SyncStatus

Enumeration representing synchronization status between the list content (items) and its data source.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `CANCELLED` | `"cancelled"` | Synchronization is cancelled. | [proactive-connect/lib/enums/listSyncStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/listSyncStatus.ts#L28) |
| `CLEARING` | `"clearing"` | Data is being cleared. | [proactive-connect/lib/enums/listSyncStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/listSyncStatus.ts#L13) |
| `COMPLETED` | `"completed"` | Synchronization is completed. | [proactive-connect/lib/enums/listSyncStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/listSyncStatus.ts#L33) |
| `CONFIGURED` | `"configured"` | Configuration is complete. | [proactive-connect/lib/enums/listSyncStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/listSyncStatus.ts#L8) |
| `FAILED` | `"failed"` | Synchronization has failed. | [proactive-connect/lib/enums/listSyncStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/listSyncStatus.ts#L38) |
| `FETCHING` | `"fetching"` | Data is being fetched. | [proactive-connect/lib/enums/listSyncStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/listSyncStatus.ts#L18) |
| `PAUSED` | `"paused"` | Synchronization is paused. | [proactive-connect/lib/enums/listSyncStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/enums/listSyncStatus.ts#L23) |

## Classes

### ~~ProactiveConnect~~

Represents an API client for interacting with the Vonage Proactive Connect
API. This client provides methods for managing lists, list items, and
performing import/export operations.

#### Deprecated

the Proactive connect API is officially sunsetted by Vonage.

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new ProactiveConnect()

```ts
new ProactiveConnect(credentials, options?): ProactiveConnect
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](./Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`ProactiveConnect`](./Vonage-Proactive-connect.md)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

###### Defined in

server-client/dist/lib/client.d.ts:35

#### Properties

##### ~~auth~~

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

###### Defined in

server-client/dist/lib/client.d.ts:24

##### ~~authType~~

```ts
protected authType: AuthenticationType = AuthenticationType.JWT;
```

The type of authentication used for the client's requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L43)

##### ~~config~~

```ts
protected config: ConfigParams;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

###### Defined in

server-client/dist/lib/client.d.ts:28

##### ~~FORM\_BOUNDARY~~

```ts
FORM_BOUNDARY: string = '-------------------------Vonage-Node_SDK';
```

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L41)

##### ~~LIST\_WRITE\_KEYS~~

```ts
static LIST_WRITE_KEYS: string[];
```

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L45)

##### ~~transformers~~

```ts
static transformers: object;
```

Static property containing utility transformers.

###### ~~camelCaseObjectKeys~~

```ts
camelCaseObjectKeys: PartialTransformFunction;
```

###### ~~kebabCaseObjectKeys~~

```ts
kebabCaseObjectKeys: PartialTransformFunction;
```

###### ~~omit()~~

```ts
omit: (keys, obj) => TransformedObject;
```

###### Parameters

• **keys**: `string`[]

• **obj**: [`ObjectToTransform`](./Vonage%20Server%20Client#objecttotransform)

###### Returns

[`TransformedObject`](./Vonage%20Server%20Client#transformedobject)

###### ~~snakeCaseObjectKeys~~

```ts
snakeCaseObjectKeys: PartialTransformFunction;
```

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client#transformers)

###### Defined in

server-client/dist/lib/client.d.ts:11

#### Methods

##### ~~addAuthenticationToRequest()~~

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client#addauthenticationtorequest)

###### Defined in

server-client/dist/lib/client.d.ts:43

##### ~~addBasicAuthToRequest()~~

```ts
protected addBasicAuthToRequest(request): Promise<VetchOptions>
```

Adds basic authentication headers to the request.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addBasicAuthToRequest`](../Vonage%20Server%20Client#addbasicauthtorequest)

###### Defined in

server-client/dist/lib/client.d.ts:71

##### ~~addJWTToRequest()~~

```ts
protected addJWTToRequest(request): Promise<VetchOptions>
```

Adds a JWT to the request.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addJWTToRequest`](../Vonage%20Server%20Client#addjwttorequest)

###### Defined in

server-client/dist/lib/client.d.ts:64

##### ~~addQueryKeySecretToRequest()~~

```ts
protected addQueryKeySecretToRequest(request): Promise<VetchOptions>
```

Adds API key and secret to the request.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequest`](../Vonage%20Server%20Client#addquerykeysecrettorequest)

###### Defined in

server-client/dist/lib/client.d.ts:57

##### ~~addQueryKeySecretToRequestBody()~~

```ts
protected addQueryKeySecretToRequestBody(request): Promise<VetchOptions>
```

Adds API key and secret to the request body.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequestBody`](../Vonage%20Server%20Client#addquerykeysecrettorequestbody)

###### Defined in

server-client/dist/lib/client.d.ts:50

##### ~~clearList()~~

```ts
clearList(listId): Promise<true>
```

Clears all data from an existing list in the Vonage Proactive Connect API by its unique identifier.

###### Parameters

• **listId**: `string`

The unique identifier of the list to clear.

###### Returns

`Promise`\<`true`\>

A promise that resolves to `true` if the list is successfully cleared.

###### Throws

If there's an issue with the API request or the list clearing fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:152](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L152)

##### ~~createList()~~

```ts
createList(list): Promise<List>
```

Creates a new list in the Vonage Proactive Connect API.

###### Parameters

• **list**: [`List`](./Vonage-Proactive-connect.md)

The list object representing the list to be created.

###### Returns

`Promise`\<[`List`](./Vonage-Proactive-connect.md)\>

A promise that resolves to the newly created list.

###### Throws

If there's an issue with the API request or the list creation fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:87](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L87)

##### ~~createListItem()~~

```ts
createListItem<T>(listId, item): Promise<ListItem<T>>
```

Creates a new list item in a specific list of the Vonage Proactive Connect API.

###### Type Parameters

• **T**

###### Parameters

• **listId**: `string`

The unique identifier of the list to add the item to.

• **item**: [`ListItem`](./Vonage-Proactive-connect.md)\<`T`\>

The list item object representing the item to be created.

###### Returns

`Promise`\<[`ListItem`](./Vonage-Proactive-connect.md)\<`T`\>\>

A promise that resolves to the newly created list item.

###### Throws

If there's an issue with the API request or the list item creation fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:197](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L197)

##### ~~deleteList()~~

```ts
deleteList(listId): Promise<true>
```

Updates an existing list in the Vonage Proactive Connect API by its unique identifier.

###### Parameters

• **listId**: `string`

The unique identifier of the list to update.

###### Returns

`Promise`\<`true`\>

A promise that resolves to the updated list.

###### Throws

If there's an issue with the API request or the list update fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:136](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L136)

##### ~~deleteListItem()~~

```ts
deleteListItem(listId, itemId): Promise<true>
```

Deletes a specific list item by its unique identifier from a list in the Vonage Proactive Connect API.

###### Parameters

• **listId**: `string`

The unique identifier of the list containing the item to delete.

• **itemId**: `string`

The unique identifier of the list item to delete.

###### Returns

`Promise`\<`true`\>

A promise that resolves to `true` if the list item is successfully deleted.

###### Throws

If there's an issue with the API request or the list item deletion fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:268](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L268)

##### ~~downloadListItems()~~

```ts
downloadListItems(listId, file): Promise<true>
```

Downloads a file containing all list items from a specific list in the Vonage Proactive Connect API.

###### Parameters

• **listId**: `string`

The unique identifier of the list to download items from.

• **file**: `string`

The path to the file where the list items will be saved.

###### Returns

`Promise`\<`true`\>

A promise that resolves to `true` if the list items are successfully downloaded and saved to the file.

###### Throws

If there's an issue with the API request or the file download fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:285](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L285)

##### ~~findAllListItems()~~

```ts
findAllListItems<T>(listId, params): AsyncGenerator<ListItem<T>, void & ListItem<T>, undefined>
```

Retrieves all list items from a specific list in the Vonage Proactive Connect API.

###### Type Parameters

• **T**

###### Parameters

• **listId**: `string`

The unique identifier of the list to retrieve items from.

• **params**: [`FindListItemParams`](./Vonage-Proactive-connect.md) = `{}`

Optional parameters for pagination and filtering.

###### Returns

`AsyncGenerator`\<[`ListItem`](./Vonage-Proactive-connect.md)\<`T`\>, `undefined`\>

An async generator that yields list items as they are retrieved.

###### Throws

If there's an issue with the API request.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:169](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L169)

##### ~~findAllLists()~~

```ts
findAllLists(params): AsyncGenerator<List, void & List, undefined>
```

Retrieves all lists available in the Vonage Proactive Connect API.

###### Parameters

• **params**: [`FindListParams`](./Vonage-Proactive-connect.md) = `{}`

Optional parameters for pagination and filtering.

###### Returns

`AsyncGenerator`\<[`List`](./Vonage-Proactive-connect.md), `undefined`\>

An async generator that yields lists as they are retrieved.

###### Throws

If there's an issue with the API request.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L61)

##### ~~getConfig()~~

```ts
getConfig(): ConfigParams
```

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

###### Defined in

server-client/dist/lib/client.d.ts:36

##### ~~getListById()~~

```ts
getListById(listId): Promise<List>
```

Retrieves a list by its unique identifier from the Vonage Proactive Connect API.

###### Parameters

• **listId**: `string`

The unique identifier of the list to retrieve.

###### Returns

`Promise`\<[`List`](./Vonage-Proactive-connect.md)\>

A promise that resolves to the retrieved list.

###### Throws

If there's an issue with the API request or the list retrieval fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L108)

##### ~~getListItemById()~~

```ts
getListItemById<T>(listId, itemId): Promise<ListItem<T>>
```

Retrieves a specific list item by its unique identifier from a list in the Vonage Proactive Connect API.

###### Type Parameters

• **T**

###### Parameters

• **listId**: `string`

The unique identifier of the list containing the item.

• **itemId**: `string`

The unique identifier of the list item to retrieve.

###### Returns

`Promise`\<[`ListItem`](./Vonage-Proactive-connect.md)\<`T`\>\>

A promise that resolves to the retrieved list item.

###### Throws

If there's an issue with the API request or the list item retrieval fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:221](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L221)

##### ~~importListItems()~~

```ts
importListItems(listId, file): Promise<ImportFileResponse>
```

Imports list items from a CSV file into a specific list in the Vonage Proactive Connect API.

###### Parameters

• **listId**: `string`

The unique identifier of the list to import items into.

• **file**: `string`

The path to the CSV file containing the list items to import.

###### Returns

`Promise`\<[`ImportFileResponse`](./Vonage-Proactive-connect.md)\>

A promise that resolves to an import response containing details on the number of items inserted, updated, and deleted.

###### Throws

If there's an issue with the API request or the import process fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:304](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L304)

##### ~~parseResponse()~~

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Parses the response based on its content type.

###### Type Parameters

• **T**

The expected type of the parsed response data.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

• **response**: `Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`parseResponse`](../Vonage%20Server%20Client#parseresponse)

###### Defined in

server-client/dist/lib/client.d.ts:168

##### ~~prepareBody()~~

```ts
protected prepareBody(request): undefined | string
```

Prepares the body for the request based on the content type.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareBody`](../Vonage%20Server%20Client#preparebody)

###### Defined in

server-client/dist/lib/client.d.ts:158

##### ~~prepareRequest()~~

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareRequest`](../Vonage%20Server%20Client#preparerequest)

###### Defined in

server-client/dist/lib/client.d.ts:151

##### ~~sendDeleteRequest()~~

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Sends a DELETE request to the specified URL.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client#senddeleterequest)

###### Defined in

server-client/dist/lib/client.d.ts:78

##### ~~sendFormSubmitRequest()~~

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request with form data to the specified URL.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client#sendformsubmitrequest)

###### Defined in

server-client/dist/lib/client.d.ts:86

##### ~~sendGetRequest()~~

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Sends a GET request to the specified URL with optional query parameters.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendGetRequest`](../Vonage%20Server%20Client#sendgetrequest)

###### Defined in

server-client/dist/lib/client.d.ts:94

##### ~~sendPatchRequest()~~

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PATCH request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client#sendpatchrequest)

###### Defined in

server-client/dist/lib/client.d.ts:104

##### ~~sendPostRequest()~~

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPostRequest`](../Vonage%20Server%20Client#sendpostrequest)

###### Defined in

server-client/dist/lib/client.d.ts:114

##### ~~sendPutRequest()~~

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PUT request to the specified URL with an optional payload.

###### Type Parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPutRequest`](../Vonage%20Server%20Client#sendputrequest)

###### Defined in

server-client/dist/lib/client.d.ts:124

##### ~~sendRequest()~~

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type Parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequest`](../Vonage%20Server%20Client#sendrequest)

###### Defined in

server-client/dist/lib/client.d.ts:144

##### ~~sendRequestWithData()~~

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

• **method**: `POST` \| `PUT` \| `PATCH`

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client#sendrequestwithdata)

###### Defined in

server-client/dist/lib/client.d.ts:135

##### ~~updateList()~~

```ts
updateList(listId, list): Promise<List>
```

###### Parameters

• **listId**: `string`

• **list**: [`List`](./Vonage-Proactive-connect.md)

###### Returns

`Promise`\<[`List`](./Vonage-Proactive-connect.md)\>

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:116](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L116)

##### ~~updateListItem()~~

```ts
updateListItem<T>(
   listId, 
   itemId, 
item): Promise<ListItem<T>>
```

Updates an existing list item in a specific list of the Vonage Proactive Connect API by its unique identifier.

###### Type Parameters

• **T**

###### Parameters

• **listId**: `string`

The unique identifier of the list containing the item.

• **itemId**: `string`

The unique identifier of the list item to update.

• **item**: [`ListItem`](./Vonage-Proactive-connect.md)\<`T`\>

The list item object representing the updated item.

###### Returns

`Promise`\<[`ListItem`](./Vonage-Proactive-connect.md)\<`T`\>\>

A promise that resolves to the updated list item.

###### Throws

If there's an issue with the API request or the list item update fails.

###### Defined in

[proactive-connect/lib/proactiveConnect.ts:243](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/proactiveConnect.ts#L243)

## Type Aliases

### Event

```ts
type Event: object;
```

Represents an event that captures various activities or changes in the
system, such as changes to user subscribe status, the creation of a new
list based on a response, the invocation of a chat bot agent, or the
triggering of certain analytics.

#### Type declaration

##### data

```ts
data: unknown;
```

The data associated with the event (unknown type).

##### id

```ts
id: string;
```

The unique identifier for the event.

##### jobId

```ts
jobId: string;
```

The unique identifier for the job related to the event.

##### occurredAt

```ts
occurredAt: string;
```

The date and time when the event occurred.

##### recipientId

```ts
recipientId: string;
```

The string identifier of a recipient, such as an email or phone number.

##### runId

```ts
runId: string;
```

The unique identifier for the run related to the event.

##### srcCtx

```ts
srcCtx: string;
```

The name of the segment or matcher related to the event.

##### type

```ts
type: EventTypes;
```

The type of the event, which should be one of the values from the 'EventTypes' enum.

#### Defined in

[proactive-connect/lib/types/event.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/event.ts#L9)

***

### FindListItemParams

```ts
type FindListItemParams: object;
```

Represents parameters for finding list items.

#### Type declaration

##### order?

```ts
optional order: SortOrder;
```

The sorting order for the list items.
Should be one of the values from the 'SortOrder' enum (ASC or DESC).

##### page?

```ts
optional page: number;
```

The page number for pagination.

##### pageSize?

```ts
optional pageSize: number;
```

The number of items per page for pagination.

#### Defined in

[proactive-connect/lib/types/findListItemParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/findListItemParams.ts#L6)

***

### FindListParams

```ts
type FindListParams: object;
```

Represents parameters for finding lists.

#### Type declaration

##### order?

```ts
optional order: SortOrder;
```

The sorting order for the lists.
Should be one of the values from the 'SortOrder' enum (ASC or DESC).

##### page?

```ts
optional page: number;
```

The page number for pagination.

##### pageSize?

```ts
optional pageSize: number;
```

The number of lists per page for pagination.

#### Defined in

[proactive-connect/lib/types/findListParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/findListParams.ts#L6)

***

### ImportFileResponse

```ts
type ImportFileResponse: object;
```

Represents the response when importing data from a file.

#### Type declaration

##### deleted?

```ts
optional deleted: number;
```

The number of items deleted during the import process.

##### inserted?

```ts
optional inserted: number;
```

The number of items successfully inserted during the import process.

##### updated?

```ts
optional updated: number;
```

The number of items updated during the import process.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[proactive-connect/lib/types/responses/importFileResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/responses/importFileResponse.ts#L7)

***

### List

```ts
type List: object;
```

Represents a list with associated metadata and synchronization details.

#### Type declaration

##### attributes?

```ts
optional attributes: ListAttribute[];
```

An array of attributes associated with the list (optional).

##### createdAt

```ts
createdAt: string;
```

The creation date and time of the list.

##### datasource?

```ts
optional datasource: ListSalesForceDataSource | ListManualDatasource;
```

The data source for the list, which can be either a Salesforce data source
or a manual data source.

##### description?

```ts
optional description: string;
```

The description of the list (optional).

##### id

```ts
id: string;
```

The unique identifier for the list.

##### itemsCount

```ts
itemsCount: number;
```

The number of items in the list.

##### name

```ts
name: string;
```

The name of the list.

##### syncStatus

```ts
syncStatus: ListSyncStatus;
```

The synchronization status of the list.

##### tags?

```ts
optional tags: string[];
```

An array of tags associated with the list (optional).

##### updatedAt

```ts
updatedAt: string;
```

The last update date and time of the list.

#### Defined in

[proactive-connect/lib/types/list.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/list.ts#L9)

***

### ListAttribute

```ts
type ListAttribute: object;
```

Represents an attribute associated with a list.

#### Type declaration

##### alias?

```ts
optional alias: string;
```

An optional alias for the attribute.

##### key?

```ts
optional key: boolean;
```

Indicates whether the attribute is a key attribute (optional).
Set to `true` if this attribute should be used as a key to correlate lists.

##### name

```ts
name: string;
```

The name of the attribute.

#### Defined in

[proactive-connect/lib/types/listAttribute.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/listAttribute.ts#L4)

***

### ListItem\<DataType\>

```ts
type ListItem<DataType>: object;
```

Represents an item within a list, with associated metadata and data of a generic type.

#### Type Parameters

• **DataType**

The type of data associated with the list item.

#### Type declaration

##### createdAt?

```ts
optional createdAt: string;
```

The creation date and time of the list item (optional).

##### data

```ts
data: DataType;
```

The data associated with the list item.

##### id

```ts
id: string;
```

The unique identifier for the list item.

##### listId

```ts
listId: string;
```

The unique identifier of the list to which this item belongs.

##### updatedAt?

```ts
optional updatedAt: string;
```

The last update date and time of the list item (optional).

#### Defined in

[proactive-connect/lib/types/listItem.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/listItem.ts#L5)

***

### ListItemPageResponse\<DataType\>

```ts
type ListItemPageResponse<DataType>: object & APILinks;
```

Represents a paginated response containing a list of items with associated metadata.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

An embedded object containing an array of list items and their associated data.

##### \_embedded.items

```ts
_embedded.items: ListItemResponse<DataType>[];
```

An array of list item responses with associated data.

##### order

```ts
order: SortOrder;
```

The sorting order applied to the list items.

##### page

```ts
page: number;
```

The page number of the current page.

##### page\_size

```ts
page_size: number;
```

The number of items per page.

##### total\_items

```ts
total_items: number;
```

The total number of items across all pages.

##### total\_pages

```ts
total_pages: number;
```

The total number of pages.

#### Type Parameters

• **DataType**

The type of data associated with the list items.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[proactive-connect/lib/types/responses/listItemPageResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/responses/listItemPageResponse.ts#L12)

***

### ListItemResponse\<DataType\>

```ts
type ListItemResponse<DataType>: Omit<ListItem<DataType>, "createdAt" | "updatedAt" | "listId"> & object & APILinks;
```

Represents a response object for a list item with associated data.

#### Type declaration

##### created\_at

```ts
created_at: string;
```

The creation date and time of the list item.

##### list\_id

```ts
list_id: string;
```

The unique identifier of the list to which this item belongs.

##### updated\_at

```ts
updated_at: string;
```

The last update date and time of the list item.

#### Type Parameters

• **DataType**

The type of data associated with the list item.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[proactive-connect/lib/types/responses/listItemResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/responses/listItemResponse.ts#L11)

***

### ListManualDatasource

```ts
type ListManualDatasource: object;
```

Represents a manual data source for a list.

#### Type declaration

##### type

```ts
type: "manual";
```

The type of the data source, which is always 'manual'.

#### Defined in

[proactive-connect/lib/types/listManualDatasource.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/listManualDatasource.ts#L4)

***

### ListPageResponse

```ts
type ListPageResponse: object & APILinks;
```

Represents a paginated response containing a list of lists with associated metadata.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

An embedded object containing an array of list responses with associated metadata.

##### \_embedded.lists

```ts
_embedded.lists: ListResponse[];
```

An array of list responses with associated metadata.

##### order

```ts
order: SortOrder;
```

The sorting order applied to the lists.

##### page

```ts
page: number;
```

The page number of the current page.

##### page\_size

```ts
page_size: number;
```

The number of lists per page.

##### total\_items

```ts
total_items: number;
```

The total number of lists across all pages.

##### total\_pages

```ts
total_pages: number;
```

The total number of pages.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[proactive-connect/lib/types/responses/listPageResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/responses/listPageResponse.ts#L11)

***

### ListResponse

```ts
type ListResponse: Omit<List, "createdAt" | "updatedAt" | "itemsCount"> & object & APILinks;
```

Represents a response object for a list with associated metadata and synchronization details.

#### Type declaration

##### created\_at

```ts
created_at: string;
```

The creation date and time of the list.

##### datasource?

```ts
optional datasource: ListManualDatasource | SaleForceDataSourceResponse;
```

The data source for the list, which can be either a manual data source or a Salesforce data source.

##### items\_count

```ts
items_count: number;
```

The number of items in the list.

##### sync\_status

```ts
sync_status: SyncStatusResponse;
```

The synchronization status of the list.

##### updated\_at

```ts
updated_at: string;
```

The last update date and time of the list.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[proactive-connect/lib/types/responses/listResponse.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/responses/listResponse.ts#L50)

***

### ListSalesForceDataSource

```ts
type ListSalesForceDataSource: object;
```

Represents a Salesforce data source for a list.

#### Type declaration

##### integrationId

```ts
integrationId: string;
```

The integration ID defining Salesforce credentials to use for this data source.

##### soql

```ts
soql: string;
```

The SOQL query defining which data to fetch from Salesforce.

##### type

```ts
type: "salesforce";
```

The type of the data source, which is always 'salesforce'.

#### Defined in

[proactive-connect/lib/types/listSalesForceDataSource.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/listSalesForceDataSource.ts#L4)

***

### ListSyncStatus

```ts
type ListSyncStatus: object;
```

Represents the synchronization status of a list.

#### Type declaration

##### dataModified

```ts
dataModified: boolean;
```

Indicates whether one or more list items were added, removed, and/or modified since the latest sync.

##### details?

```ts
optional details: string;
```

Additional details on the synchronization status (optional).

##### dirty

```ts
dirty: boolean;
```

Indicates whether the list content or metadata were modified since the last sync.

##### metadataModified

```ts
metadataModified: boolean;
```

Indicates whether the list metadata (definition) is modified since the latest sync.

##### value

```ts
value: SyncStatus;
```

The synchronization status value, which should be one of the values from the 'SyncStatus' enum.

#### Defined in

[proactive-connect/lib/types/listSyncStatus.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/listSyncStatus.ts#L6)

***

### SaleForceDataSourceRequest

```ts
type SaleForceDataSourceRequest: Omit<ListSalesForceDataSource, "integrationId"> & object;
```

Represents a response object for a Salesforce data source with modified integration ID.

#### Type declaration

##### integration\_id

```ts
integration_id: string;
```

The integration ID defining Salesforce credentials to use for this data source.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[proactive-connect/lib/types/requests/writeListRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/requests/writeListRequest.ts#L11)

***

### SaleForceDataSourceResponse

```ts
type SaleForceDataSourceResponse: Omit<ListSalesForceDataSource, "integrationId"> & object;
```

Represents a response object for a Salesforce data source with modified integration ID.

#### Type declaration

##### integration\_id

```ts
integration_id: string;
```

The integration ID defining Salesforce credentials to use for this data source.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[proactive-connect/lib/types/responses/listResponse.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/responses/listResponse.ts#L34)

***

### SyncStatusResponse

```ts
type SyncStatusResponse: Omit<ListSyncStatus, "metadataModified" | "dataModified"> & object;
```

Represents a response object for synchronization status with modified metadata and data flags.

#### Type declaration

##### data\_modified

```ts
data_modified: boolean;
```

Indicates whether one or more list items were added, removed, and/or modified since the latest sync.

##### metadata\_modified

```ts
metadata_modified: boolean;
```

Indicates whether the list metadata (definition) is modified since the latest sync.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[proactive-connect/lib/types/responses/listResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/responses/listResponse.ts#L13)

***

### WriteListRequest

```ts
type WriteListRequest: Pick<List, "name" | "description" | "tags" | "attributes"> & object;
```

Represents a request object for creating or updating a list with associated metadata.

#### Type declaration

##### datasource?

```ts
optional datasource: ListManualDatasource | SaleForceDataSourceRequest;
```

The data source for the list, which can be either a manual data source or a Salesforce data source.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[proactive-connect/lib/types/requests/writeListRequest.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/7eda9dbcd28b9ad4f90817831095f7b49c0e7b8f/packages/proactive-connect/lib/types/requests/writeListRequest.ts#L27)
