[**Vonage Media**](Vonage%20Media/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Media](Vonage%20Media/README.md) / Media

# Class: Media

Client class to interact with the Media API which enables users to manage
their media items programmatically.

## Remarks

This client is only available as a standalone client. It cannot be
instantiated from the server-sdk package.

## Example

Create a standalone Secret client

```ts
import { Media } from '@vonage/media';

const mediaClient = new Media({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

## Extends

- `Client`

## Constructors

### new Media()

> **new Media**(`credentials`, `options`?): [`Media`](Vonage%20Media.Class.Media.md)

#### Parameters

• **credentials**: `AuthInterface` \| `AuthParams`

• **options?**: `ConfigParams`

#### Returns

[`Media`](Vonage%20Media.Class.Media.md)

#### Inherited from

`Client.constructor`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:11

## Properties

### auth

> `protected` **auth**: `AuthInterface`

#### Inherited from

`Client.auth`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:9

***

### authType

> `protected` **authType**: `AuthenticationType` = `AuthenticationType.JWT`

#### Overrides

`Client.authType`

#### Source

[lib/media.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/media/lib/media.ts#L33)

***

### config

> `protected` **config**: `ConfigParams`

#### Inherited from

`Client.config`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:10

***

### transformers

> `static` **transformers**: `__module`

#### Inherited from

`Client.transformers`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:7

## Methods

### addAuthenticationToRequest()

> **addAuthenticationToRequest**(`request`): `Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

#### Returns

`Promise`\<[`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)\>

#### Inherited from

`Client.addAuthenticationToRequest`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:12

***

### deleteMediaItem()

> **deleteMediaItem**(`mediaId`): `Promise`\<`void`\>

Deletes a specific media item by its unique identifier.

#### Parameters

• **mediaId**: `string`

The unique identifier of the media item to be deleted.

#### Returns

`Promise`\<`void`\>

A promise that resolves once the media item is successfully deleted.

#### Example

Delete a media item

```ts
await mediaClient.deleteMediaItem('my-media-id');
```

#### Source

[lib/media.ts:172](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/media/lib/media.ts#L172)

***

### getMediaItem()

> **getMediaItem**(`mediaId`): `Promise`\<[`MediaItem`](Vonage%20Media.Type.MediaItem.md)\>

Retrieves information about a specific media item by its unique identifier.

#### Parameters

• **mediaId**: `string`

The unique identifier of the media item.

#### Returns

`Promise`\<[`MediaItem`](Vonage%20Media.Type.MediaItem.md)\>

A promise that resolves to a [MediaItem](Vonage%20Media.Type.MediaItem.md) object representing the retrieved media item.

#### Example

Retrieve a media item by its ID

```ts
const media = await mediaClient.getMediaItem('my-media-id');
console.log(`Media item ${media.id} is ${media.public ? 'public' : 'private'}`);
console.log(`  - Title: ${media.title}`);
console.log(`  - Description: ${media.description}`);
```

#### Source

[lib/media.ts:120](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/media/lib/media.ts#L120)

***

### getMediaPage()

> **getMediaPage**(`params`): `Promise`\<[`MediaItemPageResponse`](Vonage%20Media.Type.MediaItemPageResponse.md)\>

Retrieves a page of media items based on the specified parameters.

#### Parameters

• **params**: [`MediaParameters`](Vonage%20Media.Type.MediaParameters.md)= `{}`

Optional parameters for customizing the media page request.

#### Returns

`Promise`\<[`MediaItemPageResponse`](Vonage%20Media.Type.MediaItemPageResponse.md)\>

A promise that resolves to a [MediaItemPageResponse](Vonage%20Media.Type.MediaItemPageResponse.md) object representing the page of media items.

#### Example

List the first page of media items

```ts
const resp = await mediaClient.getMediaPage();

console.log(`There are ${resp.count} media items in total`);
console.log(`Showing ${resp._embedded.media.length} media items on this page`);
```

#### Source

[lib/media.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/media/lib/media.ts#L93)

***

### listAllMediaItems()

> **listAllMediaItems**(`params`): `AsyncGenerator`\<[`MediaItem`](Vonage%20Media.Type.MediaItem.md), `void` & [`MediaItem`](Vonage%20Media.Type.MediaItem.md), `undefined`\>

Retrieves a paginated list of media items, yielding each item sequentially.

#### Parameters

• **params**: [`MediaParameters`](Vonage%20Media.Type.MediaParameters.md)= `{}`

Optional parameters for customizing the media list request.

#### Returns

`AsyncGenerator`\<[`MediaItem`](Vonage%20Media.Type.MediaItem.md), `void` & [`MediaItem`](Vonage%20Media.Type.MediaItem.md), `undefined`\>

An asynchronous generator that yields [MediaItem](Vonage%20Media.Type.MediaItem.md) objects.

#### Examples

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

#### Source

[lib/media.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/media/lib/media.ts#L61)

***

### sendDeleteRequest()

> **sendDeleteRequest**\<`T`\>(`url`): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Inherited from

`Client.sendDeleteRequest`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:13

***

### sendFormSubmitRequest()

> **sendFormSubmitRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

• **payload?**

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Inherited from

`Client.sendFormSubmitRequest`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:14

***

### sendGetRequest()

> **sendGetRequest**\<`T`\>(`url`, `queryParams`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

• **queryParams?**

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Inherited from

`Client.sendGetRequest`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:17

***

### sendPatchRequest()

> **sendPatchRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

• **payload?**

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Inherited from

`Client.sendPatchRequest`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:20

***

### sendPostRequest()

> **sendPostRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

• **payload?**

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Inherited from

`Client.sendPostRequest`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:23

***

### sendPutRequest()

> **sendPutRequest**\<`T`\>(`url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Type parameters

• **T**

#### Parameters

• **url**: `string`

• **payload?**

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Inherited from

`Client.sendPutRequest`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:26

***

### sendRequest()

> **sendRequest**\<`T`\>(`request`): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Type parameters

• **T**

#### Parameters

• **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Inherited from

`Client.sendRequest`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:32

***

### sendRequestWithData()

> **sendRequestWithData**\<`T`\>(`method`, `url`, `payload`?): `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Type parameters

• **T**

#### Parameters

• **method**: [`HTTPMethods`](Vonage%20Vetch.Enumeration.HTTPMethods.md)

• **url**: `string`

• **payload?**

#### Returns

`Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

#### Inherited from

`Client.sendRequestWithData`

#### Source

node\_modules/@vonage/server-client/dist/client.d.ts:29

***

### updateMediaItem()

> **updateMediaItem**(`media`): `Promise`\<`void`\>

Updates the information of a specific media item based on the provided data.

#### Parameters

• **media**: [`MediaItem`](Vonage%20Media.Type.MediaItem.md)

The updated media item data.

#### Returns

`Promise`\<`void`\>

A promise that resolves once the media item is successfully updated.

#### Example

Update a media item

```ts
const media = await mediaClient.getMediaItem('my-media-id');
media.title = 'My new title';
media.description = 'My new description';
await mediaClient.updateMediaItem(media);
```

#### Source

[lib/media.ts:144](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/media/lib/media.ts#L144)
