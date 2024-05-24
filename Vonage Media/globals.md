[**Vonage Media**](index.md) • **Docs**

***

[Documentation](../packages.md) / Vonage Media

# Vonage Media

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

```ts
new Media(credentials, options?): Media
```

###### Parameters

• **credentials**: `AuthInterface` \| `AuthParams`

• **options?**: `ConfigParams`

###### Returns

[`Media`](globals.md#media)

###### Inherited from

`Client.constructor`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:11

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

###### Inherited from

`Client.auth`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:9

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.JWT;
```

###### Overrides

`Client.authType`

###### Source

[lib/media.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/media.ts#L33)

##### config

```ts
protected config: ConfigParams;
```

###### Inherited from

`Client.config`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:10

##### transformers

```ts
static transformers: __module;
```

###### Inherited from

`Client.transformers`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:7

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)\>

###### Inherited from

`Client.addAuthenticationToRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:12

##### deleteMediaItem()

```ts
deleteMediaItem(mediaId): Promise<void>
```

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

[lib/media.ts:172](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/media.ts#L172)

##### getMediaItem()

```ts
getMediaItem(mediaId): Promise<MediaItem>
```

Retrieves information about a specific media item by its unique identifier.

###### Parameters

• **mediaId**: `string`

The unique identifier of the media item.

###### Returns

`Promise`\<[`MediaItem`](globals.md#mediaitem)\>

A promise that resolves to a [MediaItem](globals.md#mediaitem) object representing the retrieved media item.

###### Example

Retrieve a media item by its ID

```ts
const media = await mediaClient.getMediaItem('my-media-id');
console.log(`Media item ${media.id} is ${media.public ? 'public' : 'private'}`);
console.log(`  - Title: ${media.title}`);
console.log(`  - Description: ${media.description}`);
```

###### Source

[lib/media.ts:120](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/media.ts#L120)

##### getMediaPage()

```ts
getMediaPage(params): Promise<MediaItemPageResponse>
```

Retrieves a page of media items based on the specified parameters.

###### Parameters

• **params**: [`MediaParameters`](globals.md#mediaparameters)= `{}`

Optional parameters for customizing the media page request.

###### Returns

`Promise`\<[`MediaItemPageResponse`](globals.md#mediaitempageresponse)\>

A promise that resolves to a [MediaItemPageResponse](globals.md#mediaitempageresponse) object representing the page of media items.

###### Example

List the first page of media items

```ts
const resp = await mediaClient.getMediaPage();

console.log(`There are ${resp.count} media items in total`);
console.log(`Showing ${resp._embedded.media.length} media items on this page`);
```

###### Source

[lib/media.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/media.ts#L93)

##### listAllMediaItems()

```ts
listAllMediaItems(params): AsyncGenerator<MediaItem, void & MediaItem, undefined>
```

Retrieves a paginated list of media items, yielding each item sequentially.

###### Parameters

• **params**: [`MediaParameters`](globals.md#mediaparameters)= `{}`

Optional parameters for customizing the media list request.

###### Returns

`AsyncGenerator`\<[`MediaItem`](globals.md#mediaitem), `void` & [`MediaItem`](globals.md#mediaitem), `undefined`\>

An asynchronous generator that yields [MediaItem](globals.md#mediaitem) objects.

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

[lib/media.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/media.ts#L61)

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendDeleteRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:13

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendFormSubmitRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:14

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **queryParams?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendGetRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:17

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendPatchRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:20

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendPostRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:23

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendPutRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:26

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

###### Type parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendRequest`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:32

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

###### Type parameters

• **T**

###### Parameters

• **method**: [`HTTPMethods`](../Vonage%20Vetch/globals.md#httpmethods)

• **url**: `string`

• **payload?**

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

###### Inherited from

`Client.sendRequestWithData`

###### Source

node\_modules/@vonage/server-client/dist/client.d.ts:29

##### updateMediaItem()

```ts
updateMediaItem(media): Promise<void>
```

Updates the information of a specific media item based on the provided data.

###### Parameters

• **media**: [`MediaItem`](globals.md#mediaitem)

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

[lib/media.ts:144](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/media.ts#L144)

## Type Aliases

### MediaItem

```ts
type MediaItem: object;
```

Represents a media item.

#### Type declaration

##### accountId

```ts
accountId: string;
```

The ID of your Nexmo account. This is the same as your API key.

##### description?

```ts
optional description: string;
```

An optional description of the media file.

##### etag

```ts
etag: string;
```

An identifier for the content. This will change if the content of the file has been changed
(i.e., if you upload a new version of the file). For more information, see Wikipedia: HTTP ETag.

##### id

```ts
id: string;
```

A UUID representing the object.

##### maxDownloadsAllowed

```ts
maxDownloadsAllowed: number;
```

The maximum number of times the file may be downloaded.

##### mediaSize

```ts
mediaSize: number;
```

The size of the file in bytes.

##### metadataPrimary

```ts
metadataPrimary: string;
```

A user-set string containing metadata about the media file.

##### metadataSecondary

```ts
metadataSecondary: string;
```

A user-set string containing further metadata about the media file.

##### mimeType

```ts
mimeType: string;
```

The IETF MIME type of the file.

##### originalFileName

```ts
originalFileName: string;
```

The filename of the object as it was originally uploaded.

##### public

```ts
public: boolean;
```

Whether the item is available for download without authentication.

##### storeId

```ts
storeId: string;
```

An internal identifier of how the file is stored.

##### timeCreated

```ts
timeCreated: string;
```

A timestamp for the time that the file was created.

##### timeLastUpdated

```ts
timeLastUpdated: string;
```

A timestamp for the time that the file was last modified.

##### timesDownloaded

```ts
timesDownloaded: number;
```

The number of times the file has been downloaded.

##### title?

```ts
optional title: string;
```

An optional title for the media file.

#### Source

[lib/types/mediaItem.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/types/mediaItem.ts#L4)

***

### MediaItemPageResponse

```ts
type MediaItemPageResponse: object;
```

Represents the response data for a page of media items.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

A collection of media items.

##### \_embedded.media

```ts
media: MediaItemResponse[];
```

##### \_links

```ts
_links: object & APILinks;
```

Links to navigate through pages.

###### Type declaration

###### first?

```ts
optional first: APILink;
```

Link to the first page.

###### last?

```ts
optional last: APILink;
```

Link to the last page.

###### next?

```ts
optional next: APILink;
```

Link to the next page.

###### prev?

```ts
optional prev: APILink;
```

Link to the previous page.

###### start?

```ts
optional start: APILink;
```

Link to the start page.

##### count

```ts
count: number;
```

The total number of records returned by your request.

##### page\_index

```ts
page_index: number;
```

The page_index used in your request.

##### page\_size

```ts
page_size: number;
```

The amount of records returned in this response.

#### Source

[lib/types/Responses/mediaItemResponsePage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/types/Responses/mediaItemResponsePage.ts#L11)

***

### MediaItemResponse

```ts
type MediaItemResponse: object;
```

Represents the response data for a media item.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### accountId

```ts
accountId: string;
```

The ID of your Nexmo account. This is the same as your API key.

##### etag

```ts
etag: string;
```

An identifier for the content. This will change if the content of the file has been changed
(i.e., if you upload a new version of the file). For more information, see Wikipedia: HTTP ETag.

##### id

```ts
id: string;
```

A UUID representing the object.

##### maxDownloadsAllowed

```ts
maxDownloadsAllowed: number;
```

The maximum number of times the file may be downloaded.

##### mediaSize

```ts
mediaSize: number;
```

The size of the file in bytes.

##### metadataPrimary

```ts
metadataPrimary: string;
```

A user-set string containing metadata about the media file.

##### metadataSecondary

```ts
metadataSecondary: string;
```

A user-set string containing further metadata about the media file.

##### mimeType

```ts
mimeType: string;
```

The IETF MIME type of the file.

##### originalFileName

```ts
originalFileName: string;
```

The filename of the object as it was originally uploaded.

##### public

```ts
public: boolean;
```

Whether the item is available for download without authentication.

##### storeId

```ts
storeId: string;
```

An internal identifier of how the file is stored.

##### timeCreated

```ts
timeCreated: string;
```

A timestamp for the time that the file was created.

##### timeLastUpdated

```ts
timeLastUpdated: string;
```

A timestamp for the time that the file was last modified.

##### timesDownloaded

```ts
timesDownloaded: number;
```

The number of times the file has been downloaded.

#### Source

[lib/types/Responses/mediaItemResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/types/Responses/mediaItemResponse.ts#L8)

***

### MediaParameters

```ts
type MediaParameters: object;
```

Represents parameters for querying media items.

#### Type declaration

##### endTime?

```ts
optional endTime: string;
```

Retrieve results created on or before this timestamp.

##### order?

```ts
optional order: "ascending" | "descending";
```

The order of search results. Must be one of 'ascending' or 'descending'.

##### pageIndex?

```ts
optional pageIndex: number;
```

Which page to retrieve in pagination.

##### pageSize?

```ts
optional pageSize: number;
```

How many items at most per page.

##### startTime?

```ts
optional startTime: string;
```

Retrieve results created on or after this timestamp.

#### Source

[lib/types/mediaParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/media/lib/types/mediaParameters.ts#L4)
