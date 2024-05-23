**Vonage Media** • **Docs**

***

[Documentation](../README.md) / Vonage Media

# Vonage Media SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/media?label=%40vonage%2Fmedia&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Media SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

-   [Installation](#installation)
-   [Usage](#usage)
-   [Promises](#promises)
-   [Testing](#testing)

## Installation

### With NPM

```bash
npm install @vonage/media
```

### With Yarn

```bash
yarn add @vonage/media
```

## Usage

Unlike the other SDK's this package is not included in the [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk)

```js
const { Auth } = require('@vonage/auth')
const { Media } = require('@vonage/media')

const credentials = new Auth({
  applicationId: APP_ID,
  privateKey: PRIAVTE_KEY,
})
const options = {}
const mediaClient = new Media(credentials, options)
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await mediaClient.listMediaItem()

mediaClient
  .listMedia()
  .then((resp) => console.log(resp))
  .catch((err) => console.error(err))
```

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: ../../LICENSE.txt

## Classes

### Media

Client class to interact with the Media API which enables users to manage
their media items programmatically.

#### Remarks

This client is only available as a standalone client. It cannot be
instantiated from the server-sdk package.

#### Example

Create a standalone Secret client

```ts
import { Media } from '@vonage/media';

const mediaClient = new Media({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

#### Extends

- `Client`

#### Constructors

##### new Media()

> **new Media**(`credentials`, `options`?): [`Media`](README.md#media)

###### Parameters

• **credentials**: `AuthInterface` \| `AuthParams`

• **options?**: `ConfigParams`

###### Returns

[`Media`](README.md#media)

###### Inherited from

`Client.constructor`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:11

#### Properties

##### auth

> `protected` **auth**: `AuthInterface`

###### Inherited from

`Client.auth`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:9

##### authType

> `protected` **authType**: `AuthenticationType` = `AuthenticationType.JWT`

###### Overrides

`Client.authType`

###### Source

[lib/media.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/media.ts#L33)

##### config

> `protected` **config**: `ConfigParams`

###### Inherited from

`Client.config`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:10

##### transformers

> `static` **transformers**: `__module`

###### Inherited from

`Client.transformers`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:7

#### Methods

##### addAuthenticationToRequest()

> **addAuthenticationToRequest**(`request`): `Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

###### Inherited from

`Client.addAuthenticationToRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:12

##### deleteMediaItem()

> **deleteMediaItem**(`mediaId`): `Promise`\<`void`\>

Deletes a specific media item by its unique identifier.

###### Parameters

• **mediaId**: `string`

The unique identifier of the media item to be deleted.

###### Returns

`Promise`\<`void`\>

A promise that resolves once the media item is successfully deleted.

###### Example

Delete a media item

```ts
await mediaClient.deleteMediaItem('my-media-id');
```

###### Source

[lib/media.ts:172](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/media.ts#L172)

##### getMediaItem()

> **getMediaItem**(`mediaId`): `Promise`\<[`MediaItem`](README.md#mediaitem)\>

Retrieves information about a specific media item by its unique identifier.

###### Parameters

• **mediaId**: `string`

The unique identifier of the media item.

###### Returns

`Promise`\<[`MediaItem`](README.md#mediaitem)\>

A promise that resolves to a [MediaItem](README.md#mediaitem) object representing the retrieved media item.

###### Example

Retrieve a media item by its ID

```ts
const media = await mediaClient.getMediaItem('my-media-id');
console.log(`Media item ${media.id} is ${media.public ? 'public' : 'private'}`);
console.log(`  - Title: ${media.title}`);
console.log(`  - Description: ${media.description}`);
```

###### Source

[lib/media.ts:120](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/media.ts#L120)

##### getMediaPage()

> **getMediaPage**(`params`): `Promise`\<[`MediaItemPageResponse`](README.md#mediaitempageresponse)\>

Retrieves a page of media items based on the specified parameters.

###### Parameters

• **params**: [`MediaParameters`](README.md#mediaparameters)= `{}`

Optional parameters for customizing the media page request.

###### Returns

`Promise`\<[`MediaItemPageResponse`](README.md#mediaitempageresponse)\>

A promise that resolves to a [MediaItemPageResponse](README.md#mediaitempageresponse) object representing the page of media items.

###### Example

List the first page of media items

```ts
const resp = await mediaClient.getMediaPage();

console.log(`There are ${resp.count} media items in total`);
console.log(`Showing ${resp._embedded.media.length} media items on this page`);
```

###### Source

[lib/media.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/media.ts#L93)

##### listAllMediaItems()

> **listAllMediaItems**(`params`): `AsyncGenerator`\<[`MediaItem`](README.md#mediaitem), `void` & [`MediaItem`](README.md#mediaitem), `undefined`\>

Retrieves a paginated list of media items, yielding each item sequentially.

###### Parameters

• **params**: [`MediaParameters`](README.md#mediaparameters)= `{}`

Optional parameters for customizing the media list request.

###### Returns

`AsyncGenerator`\<[`MediaItem`](README.md#mediaitem), `void` & [`MediaItem`](README.md#mediaitem), `undefined`\>

An asynchronous generator that yields [MediaItem](README.md#mediaitem) objects.

###### Examples

List all media items
```ts
for await (const media of mediaClient.listAllMediaItems()) {
  console.log(`Media item ${media.id} is ${media.public ? 'public' : 'private'}`);
  console.log(`  - Title: ${media.title}`);
  console.log(`  - Description: ${media.description}`);
};
```

List all public media items
```ts
for await (const media of mediaClient.listAllMediaItems({ public: true })) {
  console.log(`Media item ${media.id} is public`);
  console.log(`  - Title: ${media.title}`);
  console.log(`  - Description: ${media.description}`);
};
```

###### Source

[lib/media.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/media.ts#L61)

##### sendDeleteRequest()

> **sendDeleteRequest**\<`T`\>(`url`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendDeleteRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:13

##### sendFormSubmitRequest()

> **sendFormSubmitRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendFormSubmitRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:14

##### sendGetRequest()

> **sendGetRequest**\<`T`\>(`url`, `queryParams`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **queryParams?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendGetRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:17

##### sendPatchRequest()

> **sendPatchRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendPatchRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:20

##### sendPostRequest()

> **sendPostRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendPostRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:23

##### sendPutRequest()

> **sendPutRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendPutRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:26

##### sendRequest()

> **sendRequest**\<`T`\>(`request`): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Type parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:32

##### sendRequestWithData()

> **sendRequestWithData**\<`T`\>(`method`, `url`, `payload`?): `Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Type parameters

• **T**

###### Parameters

• **method**: [`HTTPMethods`](../Vonage%20Vetch/README.md#httpmethods)

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendRequestWithData`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:29

##### updateMediaItem()

> **updateMediaItem**(`media`): `Promise`\<`void`\>

Updates the information of a specific media item based on the provided data.

###### Parameters

• **media**: [`MediaItem`](README.md#mediaitem)

The updated media item data.

###### Returns

`Promise`\<`void`\>

A promise that resolves once the media item is successfully updated.

###### Example

Update a media item

```ts
const media = await mediaClient.getMediaItem('my-media-id');
media.title = 'My new title';
media.description = 'My new description';
await mediaClient.updateMediaItem(media);
```

###### Source

[lib/media.ts:144](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/media.ts#L144)

## Type Aliases

### MediaItem

> **MediaItem**: `object`

Represents a media item.

#### Type declaration

##### accountId

> **accountId**: `string`

The ID of your Nexmo account. This is the same as your API key.

##### description?

> `optional` **description**: `string`

An optional description of the media file.

##### etag

> **etag**: `string`

An identifier for the content. This will change if the content of the file has been changed
(i.e., if you upload a new version of the file). For more information, see Wikipedia: HTTP ETag.

##### id

> **id**: `string`

A UUID representing the object.

##### maxDownloadsAllowed

> **maxDownloadsAllowed**: `number`

The maximum number of times the file may be downloaded.

##### mediaSize

> **mediaSize**: `number`

The size of the file in bytes.

##### metadataPrimary

> **metadataPrimary**: `string`

A user-set string containing metadata about the media file.

##### metadataSecondary

> **metadataSecondary**: `string`

A user-set string containing further metadata about the media file.

##### mimeType

> **mimeType**: `string`

The IETF MIME type of the file.

##### originalFileName

> **originalFileName**: `string`

The filename of the object as it was originally uploaded.

##### public

> **public**: `boolean`

Whether the item is available for download without authentication.

##### storeId

> **storeId**: `string`

An internal identifier of how the file is stored.

##### timeCreated

> **timeCreated**: `string`

A timestamp for the time that the file was created.

##### timeLastUpdated

> **timeLastUpdated**: `string`

A timestamp for the time that the file was last modified.

##### timesDownloaded

> **timesDownloaded**: `number`

The number of times the file has been downloaded.

##### title?

> `optional` **title**: `string`

An optional title for the media file.

#### Source

[lib/types/mediaItem.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/types/mediaItem.ts#L4)

***

### MediaItemPageResponse

> **MediaItemPageResponse**: `object`

Represents the response data for a page of media items.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

A collection of media items.

##### \_embedded.media

> **media**: [`MediaItemResponse`](README.md#mediaitemresponse)[]

##### \_links

> **\_links**: `object` & `APILinks`

Links to navigate through pages.

###### Type declaration

###### first?

> `optional` **first**: `APILink`

Link to the first page.

###### last?

> `optional` **last**: `APILink`

Link to the last page.

###### next?

> `optional` **next**: `APILink`

Link to the next page.

###### prev?

> `optional` **prev**: `APILink`

Link to the previous page.

###### start?

> `optional` **start**: `APILink`

Link to the start page.

##### count

> **count**: `number`

The total number of records returned by your request.

##### page\_index

> **page\_index**: `number`

The page_index used in your request.

##### page\_size

> **page\_size**: `number`

The amount of records returned in this response.

#### Source

[lib/types/Responses/mediaItemResponsePage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/types/Responses/mediaItemResponsePage.ts#L11)

***

### MediaItemResponse

> **MediaItemResponse**: `object`

Represents the response data for a media item.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### accountId

> **accountId**: `string`

The ID of your Nexmo account. This is the same as your API key.

##### etag

> **etag**: `string`

An identifier for the content. This will change if the content of the file has been changed
(i.e., if you upload a new version of the file). For more information, see Wikipedia: HTTP ETag.

##### id

> **id**: `string`

A UUID representing the object.

##### maxDownloadsAllowed

> **maxDownloadsAllowed**: `number`

The maximum number of times the file may be downloaded.

##### mediaSize

> **mediaSize**: `number`

The size of the file in bytes.

##### metadataPrimary

> **metadataPrimary**: `string`

A user-set string containing metadata about the media file.

##### metadataSecondary

> **metadataSecondary**: `string`

A user-set string containing further metadata about the media file.

##### mimeType

> **mimeType**: `string`

The IETF MIME type of the file.

##### originalFileName

> **originalFileName**: `string`

The filename of the object as it was originally uploaded.

##### public

> **public**: `boolean`

Whether the item is available for download without authentication.

##### storeId

> **storeId**: `string`

An internal identifier of how the file is stored.

##### timeCreated

> **timeCreated**: `string`

A timestamp for the time that the file was created.

##### timeLastUpdated

> **timeLastUpdated**: `string`

A timestamp for the time that the file was last modified.

##### timesDownloaded

> **timesDownloaded**: `number`

The number of times the file has been downloaded.

#### Source

[lib/types/Responses/mediaItemResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/types/Responses/mediaItemResponse.ts#L8)

***

### MediaParameters

> **MediaParameters**: `object`

Represents parameters for querying media items.

#### Type declaration

##### endTime?

> `optional` **endTime**: `string`

Retrieve results created on or before this timestamp.

##### order?

> `optional` **order**: `"ascending"` \| `"descending"`

The order of search results. Must be one of 'ascending' or 'descending'.

##### pageIndex?

> `optional` **pageIndex**: `number`

Which page to retrieve in pagination.

##### pageSize?

> `optional` **pageSize**: `number`

How many items at most per page.

##### startTime?

> `optional` **startTime**: `string`

Retrieve results created on or after this timestamp.

#### Source

[lib/types/mediaParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/media/lib/types/mediaParameters.ts#L4)
