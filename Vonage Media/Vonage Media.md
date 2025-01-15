[**Vonage Media**](index.md)

***

[Documentation](./HOME) / Vonage Media

# Vonage Media

## Classes

### Media

Defined in: [media/lib/media.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/media.ts#L32)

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

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Media()

```ts
new Media(credentials, options?): Media
```

Defined in: server-client/dist/lib/client.d.ts:35

Creates a new instance of the Client.

###### Parameters

###### credentials

The authentication credentials or an authentication instance.

[`AuthInterface`](./Vonage%20Auth/globals.md#authinterface) | [`AuthParams`](../Vonage%20Auth#authparams)

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`Media`](./Vonage-Media.md)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

Defined in: server-client/dist/lib/client.d.ts:24

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.JWT;
```

Defined in: [media/lib/media.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/media.ts#L33)

The type of authentication used for the client's requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

##### config

```ts
protected config: ConfigParams;
```

Defined in: server-client/dist/lib/client.d.ts:28

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

##### transformers

```ts
static transformers: object;
```

Defined in: server-client/dist/lib/client.d.ts:11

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

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client#transformers)

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:43

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client#addauthenticationtorequest)

##### addBasicAuthToRequest()

```ts
protected addBasicAuthToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:71

Adds basic authentication headers to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addBasicAuthToRequest`](../Vonage%20Server%20Client#addbasicauthtorequest)

##### addJWTToRequest()

```ts
protected addJWTToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:64

Adds a JWT to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addJWTToRequest`](../Vonage%20Server%20Client#addjwttorequest)

##### addQueryKeySecretToRequest()

```ts
protected addQueryKeySecretToRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:57

Adds API key and secret to the request.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequest`](../Vonage%20Server%20Client#addquerykeysecrettorequest)

##### addQueryKeySecretToRequestBody()

```ts
protected addQueryKeySecretToRequestBody(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:50

Adds API key and secret to the request body.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`addQueryKeySecretToRequestBody`](../Vonage%20Server%20Client#addquerykeysecrettorequestbody)

##### deleteMediaItem()

```ts
deleteMediaItem(mediaId): Promise<void>
```

Defined in: [media/lib/media.ts:172](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/media.ts#L172)

Deletes a specific media item by its unique identifier.

###### Parameters

###### mediaId

`string`

The unique identifier of the media item to be deleted.

###### Returns

`Promise`\<`void`\>

A promise that resolves once the media item is successfully deleted.

###### Example

Delete a media item

```ts
await mediaClient.deleteMediaItem('my-media-id');
```

##### getConfig()

```ts
getConfig(): ConfigParams
```

Defined in: server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

##### getMediaItem()

```ts
getMediaItem(mediaId): Promise<MediaItem>
```

Defined in: [media/lib/media.ts:120](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/media.ts#L120)

Retrieves information about a specific media item by its unique identifier.

###### Parameters

###### mediaId

`string`

The unique identifier of the media item.

###### Returns

`Promise`\<[`MediaItem`](./Vonage-Media.md)\>

A promise that resolves to a [MediaItem](./Vonage-Media.md) object representing the retrieved media item.

###### Example

Retrieve a media item by its ID

```ts
const media = await mediaClient.getMediaItem('my-media-id');
console.log(`Media item ${media.id} is ${media.public ? 'public' : 'private'}`);
console.log(`  - Title: ${media.title}`);
console.log(`  - Description: ${media.description}`);
```

##### getMediaPage()

```ts
getMediaPage(params): Promise<MediaItemPageResponse>
```

Defined in: [media/lib/media.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/media.ts#L93)

Retrieves a page of media items based on the specified parameters.

###### Parameters

###### params

[`MediaParameters`](./Vonage-Media.md) = `{}`

Optional parameters for customizing the media page request.

###### Returns

`Promise`\<[`MediaItemPageResponse`](./Vonage-Media.md)\>

A promise that resolves to a [MediaItemPageResponse](./Vonage-Media.md) object representing the page of media items.

###### Example

List the first page of media items

```ts
const resp = await mediaClient.getMediaPage();

console.log(`There are ${resp.count} media items in total`);
console.log(`Showing ${resp._embedded.media.length} media items on this page`);
```

##### listAllMediaItems()

```ts
listAllMediaItems(params): AsyncGenerator<MediaItem, void & MediaItem, undefined>
```

Defined in: [media/lib/media.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/media.ts#L61)

Retrieves a paginated list of media items, yielding each item sequentially.

###### Parameters

###### params

[`MediaParameters`](./Vonage-Media.md) = `{}`

Optional parameters for customizing the media list request.

###### Returns

`AsyncGenerator`\<[`MediaItem`](./Vonage-Media.md), `undefined`\>

An asynchronous generator that yields [MediaItem](./Vonage-Media.md) objects.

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

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:168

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

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`parseResponse`](../Vonage%20Server%20Client#parseresponse)

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

Defined in: server-client/dist/lib/client.d.ts:158

Prepares the body for the request based on the content type.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareBody`](../Vonage%20Server%20Client#preparebody)

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Defined in: server-client/dist/lib/client.d.ts:151

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

###### request

[`VetchOptions`](./Vonage%20Vetch#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](./Vonage%20Vetch#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`prepareRequest`](../Vonage%20Server%20Client#preparerequest)

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:78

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

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client#senddeleterequest)

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:86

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

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client#sendformsubmitrequest)

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:94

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

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendGetRequest`](../Vonage%20Server%20Client#sendgetrequest)

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:104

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

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client#sendpatchrequest)

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:114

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

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPostRequest`](../Vonage%20Server%20Client#sendpostrequest)

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:124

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

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendPutRequest`](../Vonage%20Server%20Client#sendputrequest)

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:144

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

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequest`](../Vonage%20Server%20Client#sendrequest)

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Defined in: server-client/dist/lib/client.d.ts:135

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type Parameters

• **T**

###### Parameters

###### method

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

[`POST`](./Vonage%20Vetch/globals.md#post) | [`PUT`](../Vonage%20Vetch/globals.md#put) | [`PATCH`](../Vonage%20Vetch#patch)

###### url

`string`

The URL endpoint for the request.

###### payload?

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](./Vonage%20Vetch#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client#sendrequestwithdata)

##### updateMediaItem()

```ts
updateMediaItem(media): Promise<void>
```

Defined in: [media/lib/media.ts:144](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/media.ts#L144)

Updates the information of a specific media item based on the provided data.

###### Parameters

###### media

[`MediaItem`](./Vonage-Media.md)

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

## Type Aliases

### MediaItem

```ts
type MediaItem = object;
```

Defined in: [media/lib/types/mediaItem.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/types/mediaItem.ts#L4)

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

##### metadataPrimary?

```ts
optional metadataPrimary: string | null;
```

A user-set string containing metadata about the media file.

##### metadataSecondary?

```ts
optional metadataSecondary: string | null;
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

***

### MediaItemPageResponse

```ts
type MediaItemPageResponse = object & APILinks;
```

Defined in: [media/lib/types/Responses/mediaItemResponsePage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/types/Responses/mediaItemResponsePage.ts#L11)

Represents the response data for a page of media items.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

A collection of media items.

###### \_embedded.media

```ts
_embedded.media: MediaItemResponse[];
```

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

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### MediaItemResponse

```ts
type MediaItemResponse = object;
```

Defined in: [media/lib/types/Responses/mediaItemResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/types/Responses/mediaItemResponse.ts#L8)

Represents the response data for a media item.

#### Type declaration

##### account\_id

```ts
account_id: string;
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

##### max\_downloads\_allowed

```ts
max_downloads_allowed: number;
```

The maximum number of times the file may be downloaded.

##### media\_size

```ts
media_size: number;
```

The size of the file in bytes.

##### metadata\_primary?

```ts
optional metadata_primary: string | null;
```

A user-set string containing metadata about the media file.

##### metadata\_secondary?

```ts
optional metadata_secondary: string | null;
```

A user-set string containing further metadata about the media file.

##### mime\_type

```ts
mime_type: string;
```

The IETF MIME type of the file.

##### original\_file\_name

```ts
original_file_name: string;
```

The filename of the object as it was originally uploaded.

##### public

```ts
public: boolean;
```

Whether the item is available for download without authentication.

##### store\_id

```ts
store_id: string;
```

An internal identifier of how the file is stored.

##### time\_created

```ts
time_created: string;
```

A timestamp for the time that the file was created.

##### time\_last\_updated

```ts
time_last_updated: string;
```

A timestamp for the time that the file was last modified.

##### times\_downloaded

```ts
times_downloaded: number;
```

The number of times the file has been downloaded.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### MediaParameters

```ts
type MediaParameters = object;
```

Defined in: [media/lib/types/mediaParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/media/lib/types/mediaParameters.ts#L4)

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
