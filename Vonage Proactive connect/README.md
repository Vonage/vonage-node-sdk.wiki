**Vonage Proactive connect** • **Docs**

***

[Documentation](../README.md) / Vonage Proactive connect

# Vonage Proactive Connect SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/proactive-connect?label=%40vonage%2Fproactive-connect&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

This is the Vonage Proactive Connect SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

* [Installation](#installation)
* [Usage](#usage)
* [Promise](#promises)
* [Testing](#testing)
* [Supported APIs](#supported-apis)

## Installation

### With NPM

```bash
npm install @vonage/proactive-connect
```

### With Yarn

```bash
yarn add @vonage/proactive-connect
```

## Usage

Unlike the other SDK's this package is not include in the [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk)

You only need to use the Proactive Connect APIs. All you need to do is `require('@vonage/proactive-connect')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/auth');
const { ProactiveConnect } = require('@vonage/proactive-connect');

const credentials = new Auth({
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
});
const options = {};
const proactiveConnectClient = new ProactiveConnect(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

This SDK uses Promises to return data.

```js
(async () =>{
  for await (const list of proactiveConnectClient.findAllLists()) {
    console.log(list);
  }
})();
```

## Testing

Run:

```bash
npm test
```

## Supported APIs

The following is a list of Vonage Proactive APIs and whether the SDK provides support for them:

| API         |  Supported? |
|-------------|:-----------:|
| Lists       | ✅          |
| Items       | ✅          |
| Action      | ❌          |
| Jobs        | ❌          |
| Runs        | ❌          |
| Events      | ✅          |

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: ../../LICENSE.txt

## Enumerations

### EventTypes

Enumeration representing different event types.

#### Enumeration Members

##### ACTION\_CALL\_FAILED

> **ACTION\_CALL\_FAILED**: `"action-call-failed"`

Event type: Action call failed.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L13)

##### ACTION\_CALL\_INFO

> **ACTION\_CALL\_INFO**: `"action-call-info"`

Event type: Action call info.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L18)

##### ACTION\_CALL\_SUCCEEDED

> **ACTION\_CALL\_SUCCEEDED**: `"action-call-succeeded"`

Event type: Action call succeeded.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L8)

##### RECIPIENT\_RESPONSE

> **RECIPIENT\_RESPONSE**: `"recipient-response"`

Event type: Recipient response.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L23)

##### RUN\_ITEMS\_EXCLUDED

> **RUN\_ITEMS\_EXCLUDED**: `"run-items-excluded"`

Event type: Run items excluded.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L53)

##### RUN\_ITEMS\_READY

> **RUN\_ITEMS\_READY**: `"run-items-ready"`

Event type: Run items ready.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L48)

##### RUN\_ITEMS\_TOTAL

> **RUN\_ITEMS\_TOTAL**: `"run-items-total"`

Event type: Run items total.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L43)

##### RUN\_ITEM\_FAILED

> **RUN\_ITEM\_FAILED**: `"run-item-failed"`

Event type: Run item failed.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L33)

##### RUN\_ITEM\_SKIPPED

> **RUN\_ITEM\_SKIPPED**: `"run-item-skipped"`

Event type: Run item skipped.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L28)

##### RUN\_ITEM\_SUBMITTED

> **RUN\_ITEM\_SUBMITTED**: `"run-item-submitted"`

Event type: Run item submitted.

###### Source

[proactive-connect/lib/enums/eventTypes.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/eventTypes.ts#L38)

***

### SortOrder

Enumeration representing sorting order.

#### Enumeration Members

##### ASC

> **ASC**: `"asc"`

Ascending order.

###### Source

[proactive-connect/lib/enums/sortOrder.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/sortOrder.ts#L8)

##### DESC

> **DESC**: `"desc"`

Descending order.

###### Source

[proactive-connect/lib/enums/sortOrder.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/sortOrder.ts#L13)

***

### SyncStatus

Enumeration representing synchronization status between the list content (items) and its data source.

#### Enumeration Members

##### CANCELLED

> **CANCELLED**: `"cancelled"`

Synchronization is cancelled.

###### Source

[proactive-connect/lib/enums/listSyncStatus.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/listSyncStatus.ts#L28)

##### CLEARING

> **CLEARING**: `"clearing"`

Data is being cleared.

###### Source

[proactive-connect/lib/enums/listSyncStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/listSyncStatus.ts#L13)

##### COMPLETED

> **COMPLETED**: `"completed"`

Synchronization is completed.

###### Source

[proactive-connect/lib/enums/listSyncStatus.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/listSyncStatus.ts#L33)

##### CONFIGURED

> **CONFIGURED**: `"configured"`

Configuration is complete.

###### Source

[proactive-connect/lib/enums/listSyncStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/listSyncStatus.ts#L8)

##### FAILED

> **FAILED**: `"failed"`

Synchronization has failed.

###### Source

[proactive-connect/lib/enums/listSyncStatus.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/listSyncStatus.ts#L38)

##### FETCHING

> **FETCHING**: `"fetching"`

Data is being fetched.

###### Source

[proactive-connect/lib/enums/listSyncStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/listSyncStatus.ts#L18)

##### PAUSED

> **PAUSED**: `"paused"`

Synchronization is paused.

###### Source

[proactive-connect/lib/enums/listSyncStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/enums/listSyncStatus.ts#L23)

## Classes

### ProactiveConnect

Represents an API client for interacting with the Vonage Proactive Connect
API. This client provides methods for managing lists, list items, and
performing import/export operations.

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new ProactiveConnect()

> **new ProactiveConnect**(`credentials`, `options`?): [`ProactiveConnect`](README.md#proactiveconnect)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`ProactiveConnect`](README.md#proactiveconnect)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`constructor`](../Vonage%20Server%20Client/README.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Properties

##### FORM\_BOUNDARY

> **FORM\_BOUNDARY**: `string` = `'-------------------------Vonage-Node_SDK'`

###### Source

[proactive-connect/lib/proactiveConnect.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L35)

##### auth

> `protected` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`auth`](../Vonage%20Server%20Client/README.md#auth)

###### Source

server-client/dist/client.d.ts:19

##### authType

> `protected` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[proactive-connect/lib/proactiveConnect.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L37)

##### config

> `protected` **config**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`config`](../Vonage%20Server%20Client/README.md#config)

###### Source

server-client/dist/client.d.ts:23

##### LIST\_WRITE\_KEYS

> `static` **LIST\_WRITE\_KEYS**: `string`[]

###### Source

[proactive-connect/lib/proactiveConnect.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L39)

##### transformers

> `static` **transformers**: `__module`

Static property containing utility transformers.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`transformers`](../Vonage%20Server%20Client/README.md#transformers)

###### Source

server-client/dist/client.d.ts:11

#### Methods

##### addAuthenticationToRequest()

> **addAuthenticationToRequest**(`request`): `Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client/README.md#addauthenticationtorequest)

###### Source

server-client/dist/client.d.ts:37

##### clearList()

> **clearList**(`listId`): `Promise`\<`true`\>

Clears all data from an existing list in the Vonage Proactive Connect API by its unique identifier.

###### Parameters

• **listId**: `string`

The unique identifier of the list to clear.

###### Returns

`Promise`\<`true`\>

A promise that resolves to `true` if the list is successfully cleared.

###### Throws

If there's an issue with the API request or the list clearing fails.

###### Source

[proactive-connect/lib/proactiveConnect.ts:142](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L142)

##### createList()

> **createList**(`list`): `Promise`\<[`List`](README.md#list)\>

Creates a new list in the Vonage Proactive Connect API.

###### Parameters

• **list**: [`List`](README.md#list)

The list object representing the list to be created.

###### Returns

`Promise`\<[`List`](README.md#list)\>

A promise that resolves to the newly created list.

###### Throws

If there's an issue with the API request or the list creation fails.

###### Source

[proactive-connect/lib/proactiveConnect.ts:80](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L80)

##### createListItem()

> **createListItem**\<`T`\>(`listId`, `item`): `Promise`\<[`ListItem`](README.md#listitemdatatype)\<`T`\>\>

Creates a new list item in a specific list of the Vonage Proactive Connect API.

###### Type parameters

• **T**

###### Parameters

• **listId**: `string`

The unique identifier of the list to add the item to.

• **item**: [`ListItem`](README.md#listitemdatatype)\<`T`\>

The list item object representing the item to be created.

###### Returns

`Promise`\<[`ListItem`](README.md#listitemdatatype)\<`T`\>\>

A promise that resolves to the newly created list item.

###### Throws

If there's an issue with the API request or the list item creation fails.

###### Source

[proactive-connect/lib/proactiveConnect.ts:185](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L185)

##### deleteList()

> **deleteList**(`listId`): `Promise`\<`true`\>

Updates an existing list in the Vonage Proactive Connect API by its unique identifier.

###### Parameters

• **listId**: `string`

The unique identifier of the list to update.

###### Returns

`Promise`\<`true`\>

A promise that resolves to the updated list.

###### Throws

If there's an issue with the API request or the list update fails.

###### Source

[proactive-connect/lib/proactiveConnect.ts:127](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L127)

##### deleteListItem()

> **deleteListItem**(`listId`, `itemId`): `Promise`\<`true`\>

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

###### Source

[proactive-connect/lib/proactiveConnect.ts:253](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L253)

##### downloadListItems()

> **downloadListItems**(`listId`, `file`): `Promise`\<`true`\>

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

###### Source

[proactive-connect/lib/proactiveConnect.ts:269](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L269)

##### findAllListItems()

> **findAllListItems**\<`T`\>(`listId`, `params`): `AsyncGenerator`\<[`ListItem`](README.md#listitemdatatype)\<`T`\>, `void` & [`ListItem`](README.md#listitemdatatype)\<`T`\>, `undefined`\>

Retrieves all list items from a specific list in the Vonage Proactive Connect API.

###### Type parameters

• **T**

###### Parameters

• **listId**: `string`

The unique identifier of the list to retrieve items from.

• **params**: [`FindListItemParams`](README.md#findlistitemparams)= `{}`

Optional parameters for pagination and filtering.

###### Returns

`AsyncGenerator`\<[`ListItem`](README.md#listitemdatatype)\<`T`\>, `void` & [`ListItem`](README.md#listitemdatatype)\<`T`\>, `undefined`\>

An async generator that yields list items as they are retrieved.

###### Throws

If there's an issue with the API request.

###### Source

[proactive-connect/lib/proactiveConnect.ts:158](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L158)

##### findAllLists()

> **findAllLists**(`params`): `AsyncGenerator`\<[`List`](README.md#list), `void` & [`List`](README.md#list), `undefined`\>

Retrieves all lists available in the Vonage Proactive Connect API.

###### Parameters

• **params**: [`FindListParams`](README.md#findlistparams)= `{}`

Optional parameters for pagination and filtering.

###### Returns

`AsyncGenerator`\<[`List`](README.md#list), `void` & [`List`](README.md#list), `undefined`\>

An async generator that yields lists as they are retrieved.

###### Throws

If there's an issue with the API request.

###### Source

[proactive-connect/lib/proactiveConnect.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L55)

##### getListById()

> **getListById**(`listId`): `Promise`\<[`List`](README.md#list)\>

Retrieves a list by its unique identifier from the Vonage Proactive Connect API.

###### Parameters

• **listId**: `string`

The unique identifier of the list to retrieve.

###### Returns

`Promise`\<[`List`](README.md#list)\>

A promise that resolves to the retrieved list.

###### Throws

If there's an issue with the API request or the list retrieval fails.

###### Source

[proactive-connect/lib/proactiveConnect.ts:100](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L100)

##### getListItemById()

> **getListItemById**\<`T`\>(`listId`, `itemId`): `Promise`\<[`ListItem`](README.md#listitemdatatype)\<`T`\>\>

Retrieves a specific list item by its unique identifier from a list in the Vonage Proactive Connect API.

###### Type parameters

• **T**

###### Parameters

• **listId**: `string`

The unique identifier of the list containing the item.

• **itemId**: `string`

The unique identifier of the list item to retrieve.

###### Returns

`Promise`\<[`ListItem`](README.md#listitemdatatype)\<`T`\>\>

A promise that resolves to the retrieved list item.

###### Throws

If there's an issue with the API request or the list item retrieval fails.

###### Source

[proactive-connect/lib/proactiveConnect.ts:208](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L208)

##### importListItems()

> **importListItems**(`listId`, `file`): `Promise`\<[`ImportFileResponse`](README.md#importfileresponse)\>

Imports list items from a CSV file into a specific list in the Vonage Proactive Connect API.

###### Parameters

• **listId**: `string`

The unique identifier of the list to import items into.

• **file**: `string`

The path to the CSV file containing the list items to import.

###### Returns

`Promise`\<[`ImportFileResponse`](README.md#importfileresponse)\>

A promise that resolves to an import response containing details on the number of items inserted, updated, and deleted.

###### Throws

If there's an issue with the API request or the import process fails.

###### Source

[proactive-connect/lib/proactiveConnect.ts:287](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L287)

##### parseResponse()

> `protected` **parseResponse**\<`T`\>(`request`, `response`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Parses the response based on its content type.

###### Type parameters

• **T**

The expected type of the parsed response data.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options.

• **response**: `Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`parseResponse`](../Vonage%20Server%20Client/README.md#parseresponse)

###### Source

server-client/dist/client.d.ts:134

##### prepareBody()

> `protected` **prepareBody**(`request`): `undefined` \| `string`

Prepares the body for the request based on the content type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`prepareBody`](../Vonage%20Server%20Client/README.md#preparebody)

###### Source

server-client/dist/client.d.ts:124

##### prepareRequest()

> `protected` **prepareRequest**(`request`): `Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`prepareRequest`](../Vonage%20Server%20Client/README.md#preparerequest)

###### Source

server-client/dist/client.d.ts:117

##### sendDeleteRequest()

> **sendDeleteRequest**\<`T`\>(`url`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a DELETE request to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client/README.md#senddeleterequest)

###### Source

server-client/dist/client.d.ts:44

##### sendFormSubmitRequest()

> **sendFormSubmitRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a POST request with form data to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client/README.md#sendformsubmitrequest)

###### Source

server-client/dist/client.d.ts:52

##### sendGetRequest()

> **sendGetRequest**\<`T`\>(`url`, `queryParams`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a GET request to the specified URL with optional query parameters.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendGetRequest`](../Vonage%20Server%20Client/README.md#sendgetrequest)

###### Source

server-client/dist/client.d.ts:60

##### sendPatchRequest()

> **sendPatchRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a PATCH request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client/README.md#sendpatchrequest)

###### Source

server-client/dist/client.d.ts:70

##### sendPostRequest()

> **sendPostRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a POST request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendPostRequest`](../Vonage%20Server%20Client/README.md#sendpostrequest)

###### Source

server-client/dist/client.d.ts:80

##### sendPutRequest()

> **sendPutRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a PUT request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendPutRequest`](../Vonage%20Server%20Client/README.md#sendputrequest)

###### Source

server-client/dist/client.d.ts:90

##### sendRequest()

> **sendRequest**\<`T`\>(`request`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendRequest`](../Vonage%20Server%20Client/README.md#sendrequest)

###### Source

server-client/dist/client.d.ts:110

##### sendRequestWithData()

> **sendRequestWithData**\<`T`\>(`method`, `url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type parameters

• **T**

###### Parameters

• **method**: [`POST`](../Vonage%20Vetch/README.md#post) \| [`PUT`](../Vonage%20Vetch/README.md#put) \| [`PATCH`](../Vonage%20Vetch/README.md#patch)

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client/README.md#sendrequestwithdata)

###### Source

server-client/dist/client.d.ts:101

##### updateList()

> **updateList**(`listId`, `list`): `Promise`\<[`List`](README.md#list)\>

###### Parameters

• **listId**: `string`

• **list**: [`List`](README.md#list)

###### Returns

`Promise`\<[`List`](README.md#list)\>

###### Source

[proactive-connect/lib/proactiveConnect.ts:107](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L107)

##### updateListItem()

> **updateListItem**\<`T`\>(`listId`, `itemId`, `item`): `Promise`\<[`ListItem`](README.md#listitemdatatype)\<`T`\>\>

Updates an existing list item in a specific list of the Vonage Proactive Connect API by its unique identifier.

###### Type parameters

• **T**

###### Parameters

• **listId**: `string`

The unique identifier of the list containing the item.

• **itemId**: `string`

The unique identifier of the list item to update.

• **item**: [`ListItem`](README.md#listitemdatatype)\<`T`\>

The list item object representing the updated item.

###### Returns

`Promise`\<[`ListItem`](README.md#listitemdatatype)\<`T`\>\>

A promise that resolves to the updated list item.

###### Throws

If there's an issue with the API request or the list item update fails.

###### Source

[proactive-connect/lib/proactiveConnect.ts:229](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/proactiveConnect.ts#L229)

## Type Aliases

### Event

> **Event**: `object`

Represents an event that captures various activities or changes in the
system, such as changes to user subscribe status, the creation of a new
list based on a response, the invocation of a chat bot agent, or the
triggering of certain analytics.

#### Type declaration

##### data

> **data**: `unknown`

The data associated with the event (unknown type).

##### id

> **id**: `string`

The unique identifier for the event.

##### jobId

> **jobId**: `string`

The unique identifier for the job related to the event.

##### occurredAt

> **occurredAt**: `string`

The date and time when the event occurred.

##### recipientId

> **recipientId**: `string`

The string identifier of a recipient, such as an email or phone number.

##### runId

> **runId**: `string`

The unique identifier for the run related to the event.

##### srcCtx

> **srcCtx**: `string`

The name of the segment or matcher related to the event.

##### type

> **type**: [`EventTypes`](README.md#eventtypes)

The type of the event, which should be one of the values from the 'EventTypes' enum.

#### Source

[proactive-connect/lib/types/event.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/event.ts#L9)

***

### FindListItemParams

> **FindListItemParams**: `object`

Represents parameters for finding list items.

#### Type declaration

##### order?

> `optional` **order**: [`SortOrder`](README.md#sortorder)

The sorting order for the list items.
Should be one of the values from the 'SortOrder' enum (ASC or DESC).

##### page?

> `optional` **page**: `number`

The page number for pagination.

##### pageSize?

> `optional` **pageSize**: `number`

The number of items per page for pagination.

#### Source

[proactive-connect/lib/types/findListItemParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/findListItemParams.ts#L6)

***

### FindListParams

> **FindListParams**: `object`

Represents parameters for finding lists.

#### Type declaration

##### order?

> `optional` **order**: [`SortOrder`](README.md#sortorder)

The sorting order for the lists.
Should be one of the values from the 'SortOrder' enum (ASC or DESC).

##### page?

> `optional` **page**: `number`

The page number for pagination.

##### pageSize?

> `optional` **pageSize**: `number`

The number of lists per page for pagination.

#### Source

[proactive-connect/lib/types/findListParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/findListParams.ts#L6)

***

### ImportFileResponse

> **ImportFileResponse**: `object`

Represents the response when importing data from a file.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### deleted?

> `optional` **deleted**: `number`

The number of items deleted during the import process.

##### inserted?

> `optional` **inserted**: `number`

The number of items successfully inserted during the import process.

##### updated?

> `optional` **updated**: `number`

The number of items updated during the import process.

#### Source

[proactive-connect/lib/types/responses/importFileResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/responses/importFileResponse.ts#L7)

***

### List

> **List**: `object`

Represents a list with associated metadata and synchronization details.

#### Type declaration

##### attributes?

> `optional` **attributes**: [`ListAttribute`](README.md#listattribute)[]

An array of attributes associated with the list (optional).

##### createdAt

> **createdAt**: `string`

The creation date and time of the list.

##### datasource?

> `optional` **datasource**: [`ListSalesForceDataSource`](README.md#listsalesforcedatasource) \| [`ListManualDatasource`](README.md#listmanualdatasource)

The data source for the list, which can be either a Salesforce data source
or a manual data source.

##### description?

> `optional` **description**: `string`

The description of the list (optional).

##### id

> **id**: `string`

The unique identifier for the list.

##### itemsCount

> **itemsCount**: `number`

The number of items in the list.

##### name

> **name**: `string`

The name of the list.

##### syncStatus

> **syncStatus**: [`ListSyncStatus`](README.md#listsyncstatus)

The synchronization status of the list.

##### tags?

> `optional` **tags**: `string`[]

An array of tags associated with the list (optional).

##### updatedAt

> **updatedAt**: `string`

The last update date and time of the list.

#### Source

[proactive-connect/lib/types/list.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/list.ts#L9)

***

### ListAttribute

> **ListAttribute**: `object`

Represents an attribute associated with a list.

#### Type declaration

##### alias?

> `optional` **alias**: `string`

An optional alias for the attribute.

##### key?

> `optional` **key**: `boolean`

Indicates whether the attribute is a key attribute (optional).
Set to `true` if this attribute should be used as a key to correlate lists.

##### name

> **name**: `string`

The name of the attribute.

#### Source

[proactive-connect/lib/types/listAttribute.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/listAttribute.ts#L4)

***

### ListItem\<DataType\>

> **ListItem**\<`DataType`\>: `object`

Represents an item within a list, with associated metadata and data of a generic type.

#### Type parameters

• **DataType**

The type of data associated with the list item.

#### Type declaration

##### createdAt?

> `optional` **createdAt**: `string`

The creation date and time of the list item (optional).

##### data

> **data**: `DataType`

The data associated with the list item.

##### id

> **id**: `string`

The unique identifier for the list item.

##### listId

> **listId**: `string`

The unique identifier of the list to which this item belongs.

##### updatedAt?

> `optional` **updatedAt**: `string`

The last update date and time of the list item (optional).

#### Source

[proactive-connect/lib/types/listItem.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/listItem.ts#L5)

***

### ListItemPageResponse\<DataType\>

> **ListItemPageResponse**\<`DataType`\>: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents a paginated response containing a list of items with associated metadata.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

An embedded object containing an array of list items and their associated data.

##### \_embedded.items

> **items**: [`ListItemResponse`](README.md#listitemresponsedatatype)\<`DataType`\>[]

An array of list item responses with associated data.

##### order

> **order**: [`SortOrder`](README.md#sortorder)

The sorting order applied to the list items.

##### page

> **page**: `number`

The page number of the current page.

##### page\_size

> **page\_size**: `number`

The number of items per page.

##### total\_items

> **total\_items**: `number`

The total number of items across all pages.

##### total\_pages

> **total\_pages**: `number`

The total number of pages.

#### Type parameters

• **DataType**

The type of data associated with the list items.

#### Source

[proactive-connect/lib/types/responses/listItemPageResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/responses/listItemPageResponse.ts#L12)

***

### ListItemResponse\<DataType\>

> **ListItemResponse**\<`DataType`\>: `Omit`\<[`ListItem`](README.md#listitemdatatype)\<`DataType`\>, `"createdAt"` \| `"updatedAt"` \| `"listId"`\> & `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents a response object for a list item with associated data.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### created\_at

> **created\_at**: `string`

The creation date and time of the list item.

##### list\_id

> **list\_id**: `string`

The unique identifier of the list to which this item belongs.

##### updated\_at

> **updated\_at**: `string`

The last update date and time of the list item.

#### Type parameters

• **DataType**

The type of data associated with the list item.

#### Source

[proactive-connect/lib/types/responses/listItemResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/responses/listItemResponse.ts#L11)

***

### ListManualDatasource

> **ListManualDatasource**: `object`

Represents a manual data source for a list.

#### Type declaration

##### type

> **type**: `"manual"`

The type of the data source, which is always 'manual'.

#### Source

[proactive-connect/lib/types/listManualDatasource.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/listManualDatasource.ts#L4)

***

### ListPageResponse

> **ListPageResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents a paginated response containing a list of lists with associated metadata.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

An embedded object containing an array of list responses with associated metadata.

##### \_embedded.lists

> **lists**: [`ListResponse`](README.md#listresponse)[]

An array of list responses with associated metadata.

##### order

> **order**: [`SortOrder`](README.md#sortorder)

The sorting order applied to the lists.

##### page

> **page**: `number`

The page number of the current page.

##### page\_size

> **page\_size**: `number`

The number of lists per page.

##### total\_items

> **total\_items**: `number`

The total number of lists across all pages.

##### total\_pages

> **total\_pages**: `number`

The total number of pages.

#### Source

[proactive-connect/lib/types/responses/listPageResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/responses/listPageResponse.ts#L11)

***

### ListResponse

> **ListResponse**: `Omit`\<[`List`](README.md#list), `"createdAt"` \| `"updatedAt"` \| `"itemsCount"`\> & `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents a response object for a list with associated metadata and synchronization details.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### created\_at

> **created\_at**: `string`

The creation date and time of the list.

##### datasource?

> `optional` **datasource**: [`ListManualDatasource`](README.md#listmanualdatasource) \| [`SaleForceDataSourceResponse`](README.md#saleforcedatasourceresponse)

The data source for the list, which can be either a manual data source or a Salesforce data source.

##### items\_count

> **items\_count**: `number`

The number of items in the list.

##### sync\_status

> **sync\_status**: [`SyncStatusResponse`](README.md#syncstatusresponse)

The synchronization status of the list.

##### updated\_at

> **updated\_at**: `string`

The last update date and time of the list.

#### Source

[proactive-connect/lib/types/responses/listResponse.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/responses/listResponse.ts#L50)

***

### ListSalesForceDataSource

> **ListSalesForceDataSource**: `object`

Represents a Salesforce data source for a list.

#### Type declaration

##### integrationId

> **integrationId**: `string`

The integration ID defining Salesforce credentials to use for this data source.

##### soql

> **soql**: `string`

The SOQL query defining which data to fetch from Salesforce.

##### type

> **type**: `"salesforce"`

The type of the data source, which is always 'salesforce'.

#### Source

[proactive-connect/lib/types/listSalesForceDataSource.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/listSalesForceDataSource.ts#L4)

***

### ListSyncStatus

> **ListSyncStatus**: `object`

Represents the synchronization status of a list.

#### Type declaration

##### dataModified

> **dataModified**: `boolean`

Indicates whether one or more list items were added, removed, and/or modified since the latest sync.

##### details?

> `optional` **details**: `string`

Additional details on the synchronization status (optional).

##### dirty

> **dirty**: `boolean`

Indicates whether the list content or metadata were modified since the last sync.

##### metadataModified

> **metadataModified**: `boolean`

Indicates whether the list metadata (definition) is modified since the latest sync.

##### value

> **value**: [`SyncStatus`](README.md#syncstatus)

The synchronization status value, which should be one of the values from the 'SyncStatus' enum.

#### Source

[proactive-connect/lib/types/listSyncStatus.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/listSyncStatus.ts#L6)

***

### SaleForceDataSourceRequest

> **SaleForceDataSourceRequest**: `Omit`\<[`ListSalesForceDataSource`](README.md#listsalesforcedatasource), `"integrationId"`\> & `object`

Represents a response object for a Salesforce data source with modified integration ID.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### integration\_id

> **integration\_id**: `string`

The integration ID defining Salesforce credentials to use for this data source.

#### Source

[proactive-connect/lib/types/requests/writeListRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/requests/writeListRequest.ts#L11)

***

### SaleForceDataSourceResponse

> **SaleForceDataSourceResponse**: `Omit`\<[`ListSalesForceDataSource`](README.md#listsalesforcedatasource), `"integrationId"`\> & `object`

Represents a response object for a Salesforce data source with modified integration ID.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### integration\_id

> **integration\_id**: `string`

The integration ID defining Salesforce credentials to use for this data source.

#### Source

[proactive-connect/lib/types/responses/listResponse.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/responses/listResponse.ts#L34)

***

### SyncStatusResponse

> **SyncStatusResponse**: `Omit`\<[`ListSyncStatus`](README.md#listsyncstatus), `"metadataModified"` \| `"dataModified"`\> & `object`

Represents a response object for synchronization status with modified metadata and data flags.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### data\_modified

> **data\_modified**: `boolean`

Indicates whether one or more list items were added, removed, and/or modified since the latest sync.

##### metadata\_modified

> **metadata\_modified**: `boolean`

Indicates whether the list metadata (definition) is modified since the latest sync.

#### Source

[proactive-connect/lib/types/responses/listResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/responses/listResponse.ts#L13)

***

### WriteListRequest

> **WriteListRequest**: `Pick`\<[`List`](README.md#list), `"name"` \| `"description"` \| `"tags"` \| `"attributes"`\> & `object`

Represents a request object for creating or updating a list with associated metadata.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### datasource?

> `optional` **datasource**: [`ListManualDatasource`](README.md#listmanualdatasource) \| [`SaleForceDataSourceRequest`](README.md#saleforcedatasourcerequest)

The data source for the list, which can be either a manual data source or a Salesforce data source.

#### Source

[proactive-connect/lib/types/requests/writeListRequest.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/proactive-connect/lib/types/requests/writeListRequest.ts#L27)
