[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / Meetings

# Class: Meetings

Client class to interact with the Meetings API to create and manage meeting rooms.

## Remarks

This client is only available as a standalone client. It cannot be
instantiated from the server-sdk package.

## Example

Create a standalone Meetings Client

```ts
import { Meetings } from '@vonage/meetings';

const meetingsClient = new Meetings({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET,
  applicationId: VONAGE_APPLICATION_ID,
  privateKey: VONAGE_APPLICATION_PRIVATE_KEY_PATH
});
```

## Extends

- [`Client`](Vonage%20Server%20Client.Class.Client.md)

## Constructors

### new Meetings()

> **new Meetings**(`credentials`, `options`?): [`Meetings`](Vonage%20Meetings.Class.Meetings.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md) \| [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`Meetings`](Vonage%20Meetings.Class.Meetings.md)

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`constructor`](Vonage%20Server%20Client.Class.Client.md#constructors)

#### Source

server-client/dist/client.d.ts:30

## Properties

### FORM\_BOUNDARY

> **FORM\_BOUNDARY**: `string` = `'-------------------------Vonage-Node_SDK'`

Used to keep the form boundary consistent when uploading files

#### Source

[meetings/lib/meetings.ts:87](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L87)

***

### ROOM\_WRITE\_KEYS

> **ROOM\_WRITE\_KEYS**: `string`[]

List of properties from the room that can be written

#### Source

[meetings/lib/meetings.ts:92](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L92)

***

### THEME\_WRITE\_KEYS

> **THEME\_WRITE\_KEYS**: `string`[]

List of properties from the theme that can be written

#### Source

[meetings/lib/meetings.ts:114](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L114)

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

> **authType**: [`AuthenticationType`](Vonage%20Server%20Client.Enumeration.AuthenticationType.md) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

#### Overrides

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`authType`](Vonage%20Server%20Client.Class.Client.md#authtype)

#### Source

[meetings/lib/meetings.ts:82](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L82)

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

### \_getIconUploadUrl()

> `protected` **\_getIconUploadUrl**(`logo`): `Promise`\<[`UrlResponse`](Vonage%20Meetings.Type.UrlResponse.md)\>

Retrieves the URL for uploading an icon (logo) to the specified LogoType.

#### Parameters

• **logo**: [`LogoType`](Vonage%20Meetings.Enumeration.LogoType.md)

The LogoType for which the upload URL is requested.

#### Returns

`Promise`\<[`UrlResponse`](Vonage%20Meetings.Type.UrlResponse.md)\>

A promise that resolves to the URLResponse containing the upload URL and fields.

#### Throws

If the upload URL retrieval fails or encounters an error.

#### Source

[meetings/lib/meetings.ts:765](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L765)

***

### \_uploadToAws()

> `protected` **\_uploadToAws**(`urlResponse`, `logoFile`): `Promise`\<`true`\>

Uploads a file to an AWS S3 bucket using the provided URL and fields.

#### Parameters

• **urlResponse**: [`UrlResponse`](Vonage%20Meetings.Type.UrlResponse.md)

The URL and fields required for the AWS S3 upload.

• **logoFile**: `string`

The file path of the file to upload.

#### Returns

`Promise`\<`true`\>

A promise that resolves to `true` when the file is successfully uploaded to AWS S3.

#### Throws

If the upload fails or encounters an error.

#### Source

[meetings/lib/meetings.ts:722](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L722)

***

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

### createRoom()

> **createRoom**(`room`): `Promise`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md)\>

Creates a new meeting room.

#### Parameters

• **room**: [`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md)

The meeting room object to create.

#### Returns

`Promise`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md)\>

A promise that resolves to the created meeting room.

#### Example

Create a new meeting room

```ts
const room = await meetingsClient.createRoom({
  displayName: 'My Room',
  metadata: {
    my_data: 'my_value'
  }
});
console.log(`Created room with ID ${room.id}`);
```

#### Source

[meetings/lib/meetings.ts:245](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L245)

***

### createTheme()

> **createTheme**(`theme`): `Promise`\<[`Theme`](Vonage%20Meetings.Type.Theme.md)\>

Creates a new theme with the provided theme details.

#### Parameters

• **theme**: [`Theme`](Vonage%20Meetings.Type.Theme.md)

The theme details to create.

#### Returns

`Promise`\<[`Theme`](Vonage%20Meetings.Type.Theme.md)\>

A Promise that resolves with the created theme.

#### Example

Create a new themes

```ts
const theme = await meetingsClient.createTheme({
  themeName: 'My Theme',
  mainColor: '#C0FFEE',
  brandText: 'My Brand',
  shortCompanyUrl: 'my-brand'
});
console.log(`Created theme with ID ${theme.id}`);
```

#### Source

[meetings/lib/meetings.ts:496](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L496)

***

### deleteRecording()

> **deleteRecording**(`recordingId`): `Promise`\<`void`\>

Deletes a recording by its ID.

#### Parameters

• **recordingId**: `string`

The ID of the recording to delete.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the recording is successfully deleted.

#### Example

Delete a recording by ID

```ts
await meetingsClient.deleteRecording('my-recording-id');
console.log(`Recording with ID ${recordingId} has been deleted`);
```

#### Source

[meetings/lib/meetings.ts:363](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L363)

***

### deleteTheme()

> **deleteTheme**(`themeId`, `force`?): `Promise`\<`void`\>

Deletes a theme by its theme ID.

#### Parameters

• **themeId**: `string`

The ID of the theme to delete.

• **force?**: `boolean`= `false`

Whether to force the deletion even if it's associated with rooms.

#### Returns

`Promise`\<`void`\>

A Promise that resolves when the theme is successfully deleted.

#### Example

Delete a theme by ID

```ts
await meetingsClient.deleteTheme('my-theme-id');
console.log(`Theme with ID ${themeId} has been deleted`);
```

#### Source

[meetings/lib/meetings.ts:469](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L469)

***

### getDialInNumbers()

> **getDialInNumbers**(): `AsyncGenerator`\<[`DialInNumber`](Vonage%20Meetings.Type.DialInNumber.md), `void` & [`DialInNumber`](Vonage%20Meetings.Type.DialInNumber.md), `undefined`\>

Retrieves a list of dial-in numbers.

#### Returns

`AsyncGenerator`\<[`DialInNumber`](Vonage%20Meetings.Type.DialInNumber.md), `void` & [`DialInNumber`](Vonage%20Meetings.Type.DialInNumber.md), `undefined`\>

An asynchronous generator that yields dial-in numbers.

#### Remarks

All numbers will be returned in one request

#### Example

Get a list of dial-in numbers

```ts
for await (const number of meetingsClient.getDialInNumbers()) {
  console.log(`Dial-in number ${number.number} is in ${number.country}`);
}
```

#### Source

[meetings/lib/meetings.ts:386](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L386)

***

### getRecording()

> **getRecording**(`recordingId`): `Promise`\<[`Recording`](Vonage%20Meetings.Type.Recording.md)\>

Retrieves a recording by its ID.

#### Parameters

• **recordingId**: `string`

The ID of the recording to retrieve.

#### Returns

`Promise`\<[`Recording`](Vonage%20Meetings.Type.Recording.md)\>

A promise that resolves to the recording.

#### Example

Get a recording by ID

```ts
const recording = await meetingsClient.getRecording('my-recording-id');
console.log(`Recording ${recording.id} started at ${recording.startedAt}`);
console.log(`Recording ${recording.id} ended at ${recording.endedAt}`);
```

#### Source

[meetings/lib/meetings.ts:306](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L306)

***

### getRoom()

> **getRoom**(`roomId`): `Promise`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md)\>

Retrieves a meeting room by its ID.

#### Parameters

• **roomId**: `string`

The ID of the meeting room to retrieve.

#### Returns

`Promise`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md)\>

A promise that resolves to the meeting room.

#### Example

Get a meeting room by ID

```ts
const room = await meetingsClient.getRoom('my-room-id');
console.log(`Room ${room.id} has ${room.participants} participants`);
console.log(`Room ${room.id} has ${room.members} members`);
console.log(`Room ${room.id} has ${room.sessions} sessions`);
console.log(`Room ${room.id} has ${room.recordings} recordings`);
```

#### Source

[meetings/lib/meetings.ts:218](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L218)

***

### getRoomPage()

> **getRoomPage**(`params`): `Promise`\<[`MeetingRoomPageResponse`](Vonage%20Meetings.Type.MeetingRoomPageResponse.md)\>

Retrieves a page of meeting rooms based on the provided parameters.

#### Parameters

• **params**: [`MeetingRoomParams`](Vonage%20Meetings.Type.MeetingRoomParams.md)= `{}`

Optional parameters for pagination.

#### Returns

`Promise`\<[`MeetingRoomPageResponse`](Vonage%20Meetings.Type.MeetingRoomPageResponse.md)\>

A promise that resolves to a page of meeting rooms.

#### Examples

Get a page of meeting rooms

```ts
const resp = await meetingsClient.getRoomPage();
console.log(`There are ${resp.totalItems} meeting rooms`);
console.log(`There are ${resp.pageSize} meeting rooms per page`);
```

Get a specific page of meeting rooms

```ts
const resp = await meetingsClient.getRoomPage({pageSize: 10, pageNumber: 2});
console.log(`There are ${resp.totalItems} meeting rooms`);
console.log(`There are ${resp.pageSize} meeting rooms per page`);
```

#### Source

[meetings/lib/meetings.ts:190](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L190)

***

### getRooms()

> **getRooms**(`params`): `AsyncGenerator`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md), `void` & [`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md), `undefined`\>

Retrieves a list of meeting rooms until there are no more pages

#### Parameters

• **params**: [`MeetingRoomParams`](Vonage%20Meetings.Type.MeetingRoomParams.md)= `{}`

Optional parameters for pagination.

#### Returns

`AsyncGenerator`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md), `void` & [`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md), `undefined`\>

An async generator of meeting rooms.

#### Example

Generate a list of meeting rooms

```ts

for await (const room of meetingsClient.getRooms()) {
 console.log(`Room ${room.id} has ${room.participants} participants`);
 console.log(`Room ${room.id} has ${room.sessions} sessions`);
 console.log(`Room ${room.id} has ${room.recordings} recordings`);
 console.log(`Room ${room.id} has ${room.members} members`);
 }
 ```

#### Source

[meetings/lib/meetings.ts:140](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L140)

***

### getRoomsForTheme()

> **getRoomsForTheme**(`themeId`, `params`): `AsyncGenerator`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md), `void` & [`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md), `undefined`\>

Retrieves a list of meeting rooms associated with a specific theme. This will
keep calling the API until there are no more pages

#### Parameters

• **themeId**: `string`

The ID of the theme for which to retrieve meeting rooms.

• **params**: [`MeetingRoomParams`](Vonage%20Meetings.Type.MeetingRoomParams.md)= `{}`

Optional parameters to filter and paginate the results.

#### Returns

`AsyncGenerator`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md), `void` & [`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md), `undefined`\>

An async generator that yields meeting rooms associated with the theme.

#### Example

Get meeting rooms for a theme

```ts
for await (const room of meetingsClient.getRoomsForTheme('my-theme-id')) {
  console.log(`Room ${room.id} has ${room.participants} participants`);
  console.log(`Room ${room.id} has ${room.sessions} sessions`);
  console.log(`Room ${room.id} has ${room.recordings} recordings`);
  console.log(`Room ${room.id} has ${room.members} members`);
}
```

#### Source

[meetings/lib/meetings.ts:564](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L564)

***

### getRoomsForThemePage()

> **getRoomsForThemePage**(`themeId`, `params`): `Promise`\<[`MeetingRoomPageResponse`](Vonage%20Meetings.Type.MeetingRoomPageResponse.md)\>

Retrieves a page of meeting rooms associated with a specific theme.

#### Parameters

• **themeId**: `string`

The ID of the theme for which to retrieve meeting rooms.

• **params**: [`MeetingRoomParams`](Vonage%20Meetings.Type.MeetingRoomParams.md)= `{}`

Optional parameters to filter and paginate the results.

#### Returns

`Promise`\<[`MeetingRoomPageResponse`](Vonage%20Meetings.Type.MeetingRoomPageResponse.md)\>

A promise that resolves to a page of meeting rooms associated with the theme.

#### Examples

Get a page of meeting rooms for a theme

```ts  
const resp = await meetingsClient.getRoomsForThemePage('my-theme-id');
console.log(`There are ${resp.totalItems} meeting rooms`);
console.log(`There are ${resp.pageSize} meeting rooms per page`);
```

Get a specific page of meeting rooms for a theme

```ts  
const resp = await meetingsClient.getRoomsForThemePage('my-theme-id', {pageSize: 10, pageNumber: 2});
console.log(`There are ${resp.totalItems} meeting rooms`);
console.log(`There are ${resp.pageSize} meeting rooms per page`);
```

#### Source

[meetings/lib/meetings.ts:613](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L613)

***

### getSessionRecordings()

> **getSessionRecordings**(`sessionId`): `AsyncGenerator`\<[`Recording`](Vonage%20Meetings.Type.Recording.md), `void` & [`Recording`](Vonage%20Meetings.Type.Recording.md), `undefined`\>

Retrieves recordings associated with a session by its ID until there are no
more recordings

#### Parameters

• **sessionId**: `string`

The ID of the session for which to retrieve recordings.

#### Returns

`AsyncGenerator`\<[`Recording`](Vonage%20Meetings.Type.Recording.md), `void` & [`Recording`](Vonage%20Meetings.Type.Recording.md), `undefined`\>

An async generator that yields recordings associated with the session.

#### Remarks

All the recordings will be returned in one request. There could be a large
number of recordings.

#### Example

Get recordings for a session

```ts
for await (const recording of meetingsClient.getSessionRecordings('my-session-id')) {
 console.log(`Recording ${recording.id} started at ${recording.startedAt}`);
 console.log(`Recording ${recording.id} ended at ${recording.endedAt}`);
}
```

#### Source

[meetings/lib/meetings.ts:335](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L335)

***

### getTheme()

> **getTheme**(`themeId`): `Promise`\<[`Theme`](Vonage%20Meetings.Type.Theme.md)\>

Retrieves a theme by its theme ID.

#### Parameters

• **themeId**: `string`

The ID of the theme to retrieve.

#### Returns

`Promise`\<[`Theme`](Vonage%20Meetings.Type.Theme.md)\>

A Promise that resolves to the retrieved theme.

#### Example

Get a theme by ID

```ts
const theme = await meetingsClient.getTheme('my-theme-id');
console.log(`Theme ${theme.themeName} has ID ${theme.id}`);
```

#### Source

[meetings/lib/meetings.ts:446](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L446)

***

### getThemes()

> **getThemes**(): `AsyncGenerator`\<[`Theme`](Vonage%20Meetings.Type.Theme.md), `void` & [`Theme`](Vonage%20Meetings.Type.Theme.md), `undefined`\>

Retrieves a list of themes.

#### Returns

`AsyncGenerator`\<[`Theme`](Vonage%20Meetings.Type.Theme.md), `void` & [`Theme`](Vonage%20Meetings.Type.Theme.md), `undefined`\>

An asynchronous generator that yields themes.

#### Remarks

All themes are returned in one request

#### Example

Get a list of getThemes
```ts  
for await (const theme of meetingsClient.getThemes()) {
  console.log(`Theme ${theme.themeName} has ID ${theme.id}`);
}
```

#### Source

[meetings/lib/meetings.ts:419](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L419)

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

### setDefaultTheme()

> **setDefaultTheme**(`themeId`): `Promise`\<`true`\>

Sets the default theme for the application.

#### Parameters

• **themeId**: `string`

The ID of the theme to set as the default theme.

#### Returns

`Promise`\<`true`\>

A promise that resolves to `true` when the default theme is set successfully.

#### Example

Set the default theme
 
```ts
await meetingsClient.setDefaultTheme('my-theme-id');
console.log(`Default theme has been set`);
```

#### Source

[meetings/lib/meetings.ts:639](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L639)

***

### updateRoom()

> **updateRoom**(`roomId`, `room`): `Promise`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md)\>

Updates an existing meeting room.

#### Parameters

• **roomId**: `string`

The ID of the meeting room to update.

• **room**: [`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md)

The meeting room object with updated information.

#### Returns

`Promise`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md)\>

A promise that resolves to the updated meeting room.

#### Example

Update a meeting room

```ts
const room = await meetingsClient.updateRoom('my-room-id', {
  displayName: 'My Room',
  metadata: {
    my_data: 'my_value'
  }
});
console.log(`Updated room with ID ${room.id}`);
```

#### Source

[meetings/lib/meetings.ts:277](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L277)

***

### updateTheme()

> **updateTheme**(`themeId`, `theme`): `Promise`\<[`Theme`](Vonage%20Meetings.Type.Theme.md)\>

Updates an existing theme with the provided theme details.

#### Parameters

• **themeId**: `string`

The ID of the theme to update.

• **theme**: [`Theme`](Vonage%20Meetings.Type.Theme.md)

The updated theme details.

#### Returns

`Promise`\<[`Theme`](Vonage%20Meetings.Type.Theme.md)\>

A Promise that resolves with the updated theme.

#### Example

Update a theme

```ts
const theme = await meetingsClient.updateTheme('my-theme-id', {
  themeName: 'My Theme',
  mainColor: '#C0FFEE',
  brandText: 'My Brand',
  shortCompanyUrl: 'my-brand'
});
console.log(`Updated theme with ID ${theme.id}`);
```

#### Source

[meetings/lib/meetings.ts:528](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L528)

***

### uploadIcon()

> **uploadIcon**(`themeId`, `logo`, `logoFile`): `Promise`\<`true`\>

Uploads an icon (logo) to a theme.

#### Parameters

• **themeId**: `string`

The ID of the theme to which the icon will be attached.

• **logo**: [`LogoType`](Vonage%20Meetings.Enumeration.LogoType.md)

The type of logo to upload (e.g., LogoType.WHITE, LogoType.COLORED).

• **logoFile**: `string`

The file path of the logo to upload.

#### Returns

`Promise`\<`true`\>

A promise that resolves to `true` when the icon is uploaded and attached to the theme successfully.

#### Remarks

To add icons and logos to a theme, they first need to be uploaded to the
Meetings API AWS bucket, and then paired with the respective theme. You
should also ensure that your Logos and Favicons adhere to the Image.

#### See

Uploading Icons and Logos [https://developer.vonage.com/en/meetings/guides/upload-icons-logo](https://developer.vonage.com/en/meetings/guides/upload-icons-logo)

#### Throws

If the file specified by `logoFile` does not exist or if the upload fails.

#### Example

Upload an icon to a theme

```ts 
await meetingsClient.uploadIcon('my-theme-id', LogoType.WHITE, '/path/to/white-logo.png');
console.log(`Icon has been uploaded`);
```

#### Source

[meetings/lib/meetings.ts:676](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/meetings.ts#L676)
