[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / Video

# Class: Video

Video Client for managing and interacting with video-related operations in your application.
This client allows you to control sessions, streams, archives, broadcasts, and various video-related features.

Usage:
- Create and manage video sessions with customizable settings.
- Control video streams, including muting, adding, and removing streams.
- Initiate SIP calls and establish WebSockets for real-time communication.
- Enable and disable captions for improved accessibility.
- Start, stop, and manage video archives and broadcasts.
- Render experiences and access detailed information about streams and archives.
- Generate client tokens for secure session connections.
- Perform various video-related operations with ease.

## Remarks

The Video Client is designed to simplify video management tasks within your application.
It provides a comprehensive set of methods and options to configure and control video interactions seamlessly.

## Examples

Create a standalone Video client

```ts
import { Video } from '@vonage/video';

const videoClient = new Video({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Video client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const videoClient = vonage.video;
```

## Extends

- [`Client`](Vonage%20Server%20Client.Class.Client.md)

## Constructors

### new Video()

> **new Video**(`credentials`, `options`?): [`Video`](Vonage%20Video.Class.Video.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthParams`](Vonage%20Auth.Type.AuthParams.md) \| [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`Video`](Vonage%20Video.Class.Video.md)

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

> `protected` **authType**: [`AuthenticationType`](Vonage%20Server%20Client.Enumeration.AuthenticationType.md) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

#### Overrides

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`authType`](Vonage%20Server%20Client.Class.Client.md#authtype)

#### Source

[video/lib/video.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L85)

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

### addArchiveStream()

> **addArchiveStream**(`archiveId`, `streamId`, `audio`?, `video`?): `Promise`\<`void`\>

Adds a stream to an existing archive, allowing you to include additional streams in the archive recording.

#### Parameters

• **archiveId**: `string`

The ID of the archive to which you want to add a stream.

• **streamId**: `string`

The ID of the stream you want to add to the archive.

• **audio?**: `boolean`= `true`

Whether to include audio from the added stream (default: true).

• **video?**: `boolean`= `true`

Whether to include video from the added stream (default: true).

#### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully added to the archive.

#### Throws

If an error occurs while adding the stream to the archive.

#### Example

```ts
await videoClient.addArchiveStream(ARCHIVE_ID, STREAM_ID);
```

#### Source

[video/lib/video.ts:102](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L102)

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

### addStreamToBroadcast()

> **addStreamToBroadcast**(`broadcastId`, `streamId`): `Promise`\<`void`\>

Adds a stream to an existing broadcast, allowing you to include additional streams in the live broadcast.

#### Parameters

• **broadcastId**: `string`

The ID of the broadcast to which you want to add a stream.

• **streamId**: `string`

The ID of the stream you want to add to the broadcast.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully added to the broadcast.

#### Throws

If an error occurs while adding the stream to the broadcast.

#### Example

```ts
await videoClient.addStreamToBroadcast(BROADCAST_ID, STREAM_ID);
```

#### Source

[video/lib/video.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L133)

***

### connectToWebsocket()

> **connectToWebsocket**(`sessionId`, `clientToken`, `config`): `Promise`\<[`WebSocketConnectResponse`](Vonage%20Video.Type.WebSocketConnectResponse.md)\>

Connects to a WebSocket for a specified session using the provided client token and WebSocket configuration.

#### Parameters

• **sessionId**: `string`

The ID of the session to which you want to connect via WebSocket.

• **clientToken**: `string`

The client token generated for authentication.

• **config**: [`WebSocketConfig`](Vonage%20Video.Type.WebSocketConfig.md)

The WebSocket configuration specifying the URI and optional parameters.

#### Returns

`Promise`\<[`WebSocketConnectResponse`](Vonage%20Video.Type.WebSocketConnectResponse.md)\>

A promise that resolves with WebSocket connection details upon successful connection.

#### Throws

If an error occurs during the WebSocket connection process.

#### Example

```ts
const result = await videoClient.connectToWebsocket(
  SESSION_ID,
  CLIENT_TOKEN,
  {
    uri: 'wss://example.com',
  },
)

console.log(result.id);
```

#### Source

[video/lib/video.ts:162](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L162)

***

### createSession()

> **createSession**(`sessionOptions`?): `Promise`\<[`Session`](Vonage%20Video.Type.Session.md)\>

Creates a new session with the specified options.

#### Parameters

• **sessionOptions?**

Optional session configuration options.

• **sessionOptions.archiveMode?**: [`ArchiveMode`](Vonage%20Video.Enumeration.ArchiveMode.md)

The archive mode for the session.

• **sessionOptions.location?**: `string`

The location for the session.

• **sessionOptions.mediaMode?**: [`MediaMode`](Vonage%20Video.Enumeration.MediaMode.md)

The media mode for the session.

#### Returns

`Promise`\<[`Session`](Vonage%20Video.Type.Session.md)\>

A promise that resolves with details of the newly created session.

#### Throws

If an error occurs during the session creation process.

#### Examples

Create a session with default options
```ts
const session = await videoClient.createSession({});
console.log(session.sessionId);
```

Create a session with archive mode set to manual
```ts
import { ArchiveMode } from '@vonage/video';

const session = await videoClient.createSession({
  archiveMode: ArchiveMode.MANUAL,
});
console.log(session.sessionId);
```

Create a session with location set to a specific region
```ts
const session = await videoClient.createSession({
  location: 'eu',
});
console.log(session.sessionId);
```

Create a session with media mode set to routed
```ts
import { MediaMode } from '@vonage/video';

const session = await videoClient.createSession({
  mediaMode: MediaMode.ROUTED,
});
console.log(session.sessionId);
```

#### Source

[video/lib/video.ts:228](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L228)

***

### deleteArchive()

> **deleteArchive**(`archiveId`): `Promise`\<`void`\>

Deletes an archive with the specified archive ID.

#### Parameters

• **archiveId**: `string`

The ID of the archive to delete.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the archive is successfully deleted.

#### Throws

If an error occurs while deleting the archive or if the archive with the given ID does not exist.

#### Example

```ts
await videoClient.deleteArchive(ARCHIVE_ID);
```

#### Source

[video/lib/video.ts:264](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L264)

***

### disableCaptions()

> **disableCaptions**(`captionId`): `Promise`\<`void`\>

Disables captions for a specific caption ID.

#### Parameters

• **captionId**: `string`

The ID of the caption to disable.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the captions are successfully disabled.

#### Throws

If an error occurs while disabling captions or if the caption with the given ID does not exist.

#### Example

```ts
await videoClient.disableCaptions(CAPTION_ID);
```

#### Source

[video/lib/video.ts:282](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L282)

***

### disableForceMute()

> **disableForceMute**(`sessionId`, `excludedStreamIds`): `Promise`\<[`ProjectDetailsResponse`](Vonage%20Video.Type.ProjectDetailsResponse.md)\>

Disables force mute for a session, allowing audio for all streams.

#### Parameters

• **sessionId**: `string`

The ID of the session for which to disable force mute.

• **excludedStreamIds**: `string`[]= `[]`

An optional array of stream IDs to exclude from the force mute operation.

#### Returns

`Promise`\<[`ProjectDetailsResponse`](Vonage%20Video.Type.ProjectDetailsResponse.md)\>

A promise that resolves when the force mute is successfully disabled for the session.

#### Throws

If an error occurs while disabling force mute or if the session with the given ID does not exist.

#### Example

```ts
const forceMute = await videoClient.disableForceMute(SESSION_ID);
console.log(forceMute.status);
```

#### Source

[video/lib/video.ts:302](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L302)

***

### disconnectClient()

> **disconnectClient**(`sessionId`, `connectionId`): `Promise`\<`void`\>

Disconnects a client from a session.

#### Parameters

• **sessionId**: `string`

The ID of the session from which to disconnect the client.

• **connectionId**: `string`

The ID of the client's connection to disconnect.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the client is successfully disconnected from the session.

#### Throws

If an error occurs while disconnecting the client or if the session or connection with the given IDs do not exist.

#### Example

```ts
await videoClient.disconnectClient(SESSION_ID, CONNECTION_ID);
```

#### Source

[video/lib/video.ts:322](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L322)

***

### disconnectWebsocket()

> **disconnectWebsocket**(`callId`): `Promise`\<`void`\>

Disconnects a WebSocket connection associated with a call or session.

#### Parameters

• **callId**: `string`

The ID of the call or session to which the WebSocket connection is associated.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the WebSocket connection is successfully disconnected.

#### Throws

If an error occurs while disconnecting the WebSocket connection or if the call or session with the given ID does not exist.

#### Example

```ts
await videoClient.disconnectWebsocket(CALL_ID);
```

#### Source

[video/lib/video.ts:343](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L343)

***

### enableCaptions()

> **enableCaptions**(`sessionId`, `clientToken`, `captionOptions`?): `Promise`\<[`EnableCaptionResponse`](Vonage%20Video.Type.EnableCaptionResponse.md)\>

Enables captions for a session using the specified client token and caption options.

#### Parameters

• **sessionId**: `string`

The ID of the session to enable captions for.

• **clientToken**: `string`

The client token associated with the session, used for authentication.

• **captionOptions?**: [`CaptionOptions`](Vonage%20Video.Type.CaptionOptions.md)= `{}`

Optional caption options to configure caption behavior.

#### Returns

`Promise`\<[`EnableCaptionResponse`](Vonage%20Video.Type.EnableCaptionResponse.md)\>

A promise that resolves with an `EnableCaptionResponse` containing information about the enabled captions.

#### Throws

If an error occurs while enabling captions or if the session with the given ID does not exist.

#### Example

```ts
const result = await videoClient.enableCaptions(SESSION_ID, CLIENT_TOKEN);
console.log(result.captionId);
```

#### Source

[video/lib/video.ts:364](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L364)

***

### forceMuteAll()

> **forceMuteAll**(`sessionId`, `excludedStreamIds`?): `Promise`\<[`ProjectDetailsResponse`](Vonage%20Video.Type.ProjectDetailsResponse.md)\>

Forces muting of all streams in a session, except those specified in the `excludedStreamIds` array.

#### Parameters

• **sessionId**: `string`

The ID of the session in which to force mute streams.

• **excludedStreamIds?**: `string`[]= `[]`

An optional array of stream IDs to exclude from muting.

#### Returns

`Promise`\<[`ProjectDetailsResponse`](Vonage%20Video.Type.ProjectDetailsResponse.md)\>

A promise that resolves with a `ProjectDetailsResponse` containing updated session details after muting.

#### Throws

If an error occurs while muting the streams or if the session with the given ID does not exist.

#### Example

```ts
const forceMute = await videoClient.forceMuteAll(SESSION_ID);
console.log(forceMute.status);
```

#### Source

[video/lib/video.ts:395](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L395)

***

### generateClientToken()

> **generateClientToken**(`sessionId`, `tokenOptions`?): `string`

Generates a client token for connecting to a session with the specified options.

#### Parameters

• **sessionId**: `string`

The ID of the session to generate the client token for.

• **tokenOptions?**: [`ClientTokenOptions`](Vonage%20Video.Type.ClientTokenOptions.md)

Optional token options including role, data, and expiration time.

#### Returns

`string`

A client token that can be used for authentication when connecting to a session.

#### Example

```ts
const token = videoClient.generateClientToken(SESSION_ID);
console.log(`The token is ${token}`);
```

#### Source

[video/lib/video.ts:415](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L415)

***

### getArchive()

> **getArchive**(`archiveId`): `Promise`\<[`SingleArchiveResponse`](Vonage%20Video.Type.SingleArchiveResponse.md)\>

Retrieves information about a specific archive by its ID.

#### Parameters

• **archiveId**: `string`

The ID of the archive to retrieve.

#### Returns

`Promise`\<[`SingleArchiveResponse`](Vonage%20Video.Type.SingleArchiveResponse.md)\>

A promise that resolves to the details of the requested archive.

#### Example

```ts
const archive = await videoClient.getArchive(ARCHIVE_ID);
console.log(archive.createdAt);
```

#### Source

[video/lib/video.ts:464](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L464)

***

### getBroadcast()

> **getBroadcast**(`broadcastId`): `Promise`\<[`BroadcastDetailsResponse`](Vonage%20Video.Type.BroadcastDetailsResponse.md)\>

Retrieves information about a specific broadcast by its ID.

#### Parameters

• **broadcastId**: `string`

The ID of the broadcast to retrieve.

#### Returns

`Promise`\<[`BroadcastDetailsResponse`](Vonage%20Video.Type.BroadcastDetailsResponse.md)\>

A promise that resolves to the details of the requested broadcast.

```ts
const broadcast = await videoClient.getBroadcast(BROADCAST_ID);
console.log(broadcast.createdAt);
```

#### Source

[video/lib/video.ts:482](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L482)

***

### getCaptionStatus()

> **getCaptionStatus**(`captionId`): `Promise`\<[`CaptionStatusResponse`](Vonage%20Video.Type.CaptionStatusResponse.md)\>

Retrieves the status of a caption by its ID.

#### Parameters

• **captionId**: `string`

The ID of the caption to retrieve the status for.

#### Returns

`Promise`\<[`CaptionStatusResponse`](Vonage%20Video.Type.CaptionStatusResponse.md)\>

A promise that resolves to the status of the requested caption.

#### Example

```ts
const captionStatus = await videoClient.getCaptionStatus(CAPTION_ID);
console.log(captionStatus.status);
```

#### Source

[video/lib/video.ts:503](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L503)

***

### getExperienceComposerRender()

> **getExperienceComposerRender**(`renderId`): `Promise`\<[`ExperienceComposerResponse`](Vonage%20Video.Type.ExperienceComposerResponse.md)\>

Retrieves the details of an Experience Composer render by its ID.

#### Parameters

• **renderId**: `string`

The ID of the Experience Composer render to retrieve.

#### Returns

`Promise`\<[`ExperienceComposerResponse`](Vonage%20Video.Type.ExperienceComposerResponse.md)\>

A promise that resolves to the details of the requested Experience Composer render.

#### Example

```ts
const render = await videoClient.getExperienceComposerRender(RENDER_ID);
console.log(render.createdAt);
```

#### Source

[video/lib/video.ts:524](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L524)

***

### getStreamInfo()

> **getStreamInfo**(`sessionId`, `streamId`?): `Promise`\<[`SingleStreamLayoutResponse`](Vonage%20Video.Type.SingleStreamLayoutResponse.md) \| [`MultiStreamLayoutResponse`](Vonage%20Video.Type.MultiStreamLayoutResponse.md)\>

Retrieves information about one or more streams in a session.

#### Parameters

• **sessionId**: `string`

The ID of the session to retrieve stream information from.

• **streamId?**: `string`

Optional. The ID of a specific stream to retrieve information for.

#### Returns

`Promise`\<[`SingleStreamLayoutResponse`](Vonage%20Video.Type.SingleStreamLayoutResponse.md) \| [`MultiStreamLayoutResponse`](Vonage%20Video.Type.MultiStreamLayoutResponse.md)\>

A promise that resolves to stream information. If a specific `streamId` is provided, it resolves to a single stream's information (SingleStreamLayoutResponse), otherwise, it resolves to multiple streams' information (MultiStreamLayoutResponse).

#### Example

```ts
const streamInfo = await videoClient.getStreamInfo(SESSION_ID);

if (streamInfo.items) {
  streamInfo.items.forEach((item) => {
    console.log(item.id);
  });
} else {
 console.log(streamInfo.id);
}
```

#### Source

[video/lib/video.ts:553](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L553)

***

### intiateSIPCall()

> **intiateSIPCall**(`sessionId`, `options`): `Promise`\<[`SIPCallResponse`](Vonage%20Video.Type.SIPCallResponse.md)\>

Initiates a SIP call within a session.

#### Parameters

• **sessionId**: `string`

The ID of the session in which to initiate the SIP call.

• **options**: [`SIPCallOptions`](Vonage%20Video.Type.SIPCallOptions.md)

The options for initiating the SIP call.

#### Returns

`Promise`\<[`SIPCallResponse`](Vonage%20Video.Type.SIPCallResponse.md)\>

A promise that resolves to the SIP call response, including the call ID and other details.

#### Examples

Start a SIP call with default options
```ts
const sipCall = await videoClient.intiateSIPCall(SESSION_ID);
console.log(sipCall.id);
```

Start a SIP call with custom options
```ts
const sipCall = await videoClient.intiateSIPCall(
  SESSION_ID,
  {
    uri: 'sip://example.com',
  }
);
console.log(sipCall.id);
```

#### Source

[video/lib/video.ts:611](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L611)

***

### listExperienceComposerRenders()

> **listExperienceComposerRenders**(`filter`): `Promise`\<[`MultiExperienceComposerResponse`](Vonage%20Video.Type.MultiExperienceComposerResponse.md)\>

Lists Experience Composer renders based on the specified filter criteria.

#### Parameters

• **filter**: [`ExperienceComposerListFilter`](Vonage%20Video.Type.ExperienceComposerListFilter.md)

An optional filter to apply when listing Experience Composer renders.

#### Returns

`Promise`\<[`MultiExperienceComposerResponse`](Vonage%20Video.Type.MultiExperienceComposerResponse.md)\>

A promise that resolves to a list of Experience Composer renders matching the filter criteria.

#### Example

```ts
const renders = await videoClient.listExperienceComposerRenders();
for (const render of renders.items) {
  console.log(render.id);
}
```

#### Source

[video/lib/video.ts:644](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L644)

***

### muteAllStreams()

> `protected` **muteAllStreams**(`sessionId`, `active`, `excludedStreamIds`): `Promise`\<[`ProjectDetailsResponse`](Vonage%20Video.Type.ProjectDetailsResponse.md)\>

Mutes or unmutes all streams in a session, optionally excluding specific stream IDs from muting.

#### Parameters

• **sessionId**: `string`

The ID of the session in which to mute or unmute streams.

• **active**: `boolean`

`true` to mute all streams, `false` to unmute all streams.

• **excludedStreamIds**: `string`[]= `[]`

An optional array of stream IDs to exclude from muting/unmuting.

#### Returns

`Promise`\<[`ProjectDetailsResponse`](Vonage%20Video.Type.ProjectDetailsResponse.md)\>

A promise that resolves to the updated session details.

#### Example

```ts
const forceMute = await videoClient.muteAll(SESSION_ID);
console.log(forceMute.status);
```

#### Source

[video/lib/video.ts:668](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L668)

***

### muteStream()

> **muteStream**(`sessionId`, `streamId`): `Promise`\<[`ProjectDetailsResponse`](Vonage%20Video.Type.ProjectDetailsResponse.md)\>

Mutes or unmutes a specific stream in a session.

#### Parameters

• **sessionId**: `string`

The ID of the session containing the stream.

• **streamId**: `string`

The ID of the stream to mute or unmute.

#### Returns

`Promise`\<[`ProjectDetailsResponse`](Vonage%20Video.Type.ProjectDetailsResponse.md)\>

A promise that resolves to the updated session details.

#### Example

```ts
const forceMute = await videoClient.muteStream(SESSION_ID, STREAM_ID);
console.log(forceMute.status);
```

#### Source

[video/lib/video.ts:696](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L696)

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

### playDTMF()

> **playDTMF**(`sessionId`, `digits`, `connectionId`?): `Promise`\<`void`\>

Sends DTMF (Dual-Tone Multi-Frequency) tones to a specific session or connection.

#### Parameters

• **sessionId**: `string`

The ID of the session to send DTMF tones to.

• **digits**: `string`

The DTMF tones to play.

• **connectionId?**: `string`

Optional. The ID of the connection within the session to send DTMF tones to.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the DTMF tones have been played.

#### Example

```ts
await videoClient.playDTMF(SESSION_ID, '1234');
```

#### Source

[video/lib/video.ts:719](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L719)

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

### removeArchiveStream()

> **removeArchiveStream**(`archiveId`, `streamId`): `Promise`\<`void`\>

Removes a stream from an archive.

#### Parameters

• **archiveId**: `string`

The ID of the archive from which to remove the stream.

• **streamId**: `string`

The ID of the stream to remove from the archive.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully removed from the archive.

#### Example

```ts
await videoClient.removeArchiveStream(ARCHIVE_ID, STREAM_ID);
```

#### Source

[video/lib/video.ts:744](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L744)

***

### removeStreamFromBroadcast()

> **removeStreamFromBroadcast**(`broadcastId`, `streamId`): `Promise`\<`void`\>

Removes a stream from a broadcast.

#### Parameters

• **broadcastId**: `string`

The ID of the broadcast from which to remove the stream.

• **streamId**: `string`

The ID of the stream to remove from the broadcast.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully removed from the broadcast.

#### Example

```ts
await videoClient.removeStreamFromBroadcast(BROADCAST_ID, STREAM_ID);
```

#### Source

[video/lib/video.ts:766](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L766)

***

### searchArchives()

> **searchArchives**(`filter`?): `Promise`\<[`MultiArchiveResponse`](Vonage%20Video.Type.MultiArchiveResponse.md)\>

Searches for archives based on the specified filter criteria.

#### Parameters

• **filter?**: [`ArchiveSearchFilter`](Vonage%20Video.Type.ArchiveSearchFilter.md)

Optional filter criteria to narrow down the search.

#### Returns

`Promise`\<[`MultiArchiveResponse`](Vonage%20Video.Type.MultiArchiveResponse.md)\>

A promise that resolves with the search results, including multiple archive items.

#### Examples

```ts
const archives = await videoClient.searchArchives();
for (const archive of archives.items) {
  console.log(archive.id);
}
```

Search for archives for a session
```ts
const archives = await videoClient.searchArchives({
  sessionId: SESSION_ID,
});

for (const archive of archives.items) {
  console.log(archive.id);
}
```

#### Source

[video/lib/video.ts:798](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L798)

***

### searchBroadcasts()

> **searchBroadcasts**(`filter`?): `Promise`\<[`MultiBroadcastResponse`](Vonage%20Video.Type.MultiBroadcastResponse.md)\>

Searches for broadcasts based on the specified filter criteria.

#### Parameters

• **filter?**: [`BroadcastSearchFilter`](Vonage%20Video.Type.BroadcastSearchFilter.md)

Optional filter criteria to narrow down the search.

#### Returns

`Promise`\<[`MultiBroadcastResponse`](Vonage%20Video.Type.MultiBroadcastResponse.md)\>

A promise that resolves with the search results, including multiple broadcast items.

#### Examples

```ts
const broadcasts = await videoClient.searchBroadcasts();
for (const broadcast of broadcasts.items) {
   console.log(broadcast.id);
}
```

Get braodcasts for a session
```ts
const broadcasts = await videoClient.searchBroadcasts({
  sessionId: SESSION_ID,
})
for (const broadcast of broadcasts.items) {
  console.log(broadcast.id);
 }
 ```

#### Source

[video/lib/video.ts:833](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L833)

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

### sendSignal()

> **sendSignal**(`signal`, `sessionId`, `connectionId`?): `Promise`\<`void`\>

Sends a signal to a session or a specific connection within a session.

#### Parameters

• **signal**: [`Signal`](Vonage%20Video.Type.Signal.md)

The signal to send, including a type and data.

• **sessionId**: `string`

The ID of the session to which the signal will be sent.

• **connectionId?**: `string`

Optional. The ID of the connection within the session to which the signal will be sent. If not provided, the signal will be sent to the entire session.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the signal is successfully sent.

#### Example

```ts
await videoClient.sendSignal(
  {
    type: 'text',
    data: 'Hello world!',
  },
  SESSION_ID,
);
```
```

#### Source

[video/lib/video.ts:861](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L861)

***

### setStreamClassLists()

> **setStreamClassLists**(`sessionId`, `settings`): `Promise`\<`void`\>

Sets the stream class lists for one or more streams within a session.

#### Parameters

• **sessionId**: `string`

The ID of the session for which stream class lists will be set.

• **settings**: [`StreamClassList`](Vonage%20Video.Type.StreamClassList.md)[]

An array of objects specifying the stream ID and corresponding class lists to be set.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the stream class lists are successfully set.

#### Example

```ts
await videoClient.setStreamClassLists(
  SESSION_ID,
  [
    {
      id: STREAM_ID,
      layoutClassList: ['full'],
    }
  ]
)
```

#### Source

[video/lib/video.ts:895](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L895)

***

### startArchive()

> **startArchive**(`sessionId`, `options`?): `Promise`\<[`SingleArchiveResponse`](Vonage%20Video.Type.SingleArchiveResponse.md)\>

Starts an archive for a given session with optional configuration.

#### Parameters

• **sessionId**: `string`

The ID of the session to archive.

• **options?**: [`ArchiveOptions`](Vonage%20Video.Type.ArchiveOptions.md)

Optional configuration for the archive, such as audio/video settings, layout, and more.

#### Returns

`Promise`\<[`SingleArchiveResponse`](Vonage%20Video.Type.SingleArchiveResponse.md)\>

A promise that resolves with information about the started archive.

#### Example

```ts
const archive = await videoClient.startArchive(SESSION_ID);
console.log(archive.id);
```

#### Source

[video/lib/video.ts:918](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L918)

***

### startBroadcast()

> **startBroadcast**(`sessionId`, `config`): `Promise`\<[`BroadcastDetailsResponse`](Vonage%20Video.Type.BroadcastDetailsResponse.md)\>

Starts a broadcast for a given session with the specified configuration.

#### Parameters

• **sessionId**: `string`

The ID of the session to start broadcasting.

• **config**: [`BroadcastConfig`](Vonage%20Video.Type.BroadcastConfig.md)

Configuration for the broadcast, including stream settings, layout, and more.

#### Returns

`Promise`\<[`BroadcastDetailsResponse`](Vonage%20Video.Type.BroadcastDetailsResponse.md)\>

A promise that resolves with information about the started broadcast.

#### Example

```ts
const broadcast = await videoClient.startBroadcast(
  SESSION_ID,
  {
    outputs: {
      hls: {
        lowLatency: true,
      }
      rtmp: [{
        serverUrl: 'rtmp://example.com',
      }],
    }
  }
);
```

#### Source

[video/lib/video.ts:955](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L955)

***

### startExperienceComposerRender()

> **startExperienceComposerRender**(`sessionId`, `token`, `config`): `Promise`\<[`ExperienceComposerResponse`](Vonage%20Video.Type.ExperienceComposerResponse.md)\>

Starts rendering an experience composer with the provided configuration.

#### Parameters

• **sessionId**: `string`

The ID of the session associated with the experience composer.

• **token**: `string`

The client token for authentication.

• **config**: [`ExperienceComposerOptions`](Vonage%20Video.Type.ExperienceComposerOptions.md)

Configuration options for the experience composer rendering.

#### Returns

`Promise`\<[`ExperienceComposerResponse`](Vonage%20Video.Type.ExperienceComposerResponse.md)\>

A promise that resolves with information about the started experience composer rendering.

#### Example

```ts

const render = await videoClient.startExperienceComposerRender(
  SESSION_ID,
  token,
)

console.log(render.id);
```

#### Source

[video/lib/video.ts:986](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L986)

***

### stopArchive()

> **stopArchive**(`archiveId`): `Promise`\<[`SingleArchiveResponse`](Vonage%20Video.Type.SingleArchiveResponse.md)\>

Stops an archive with the given archive ID.

#### Parameters

• **archiveId**: `string`

The ID of the archive to stop.

#### Returns

`Promise`\<[`SingleArchiveResponse`](Vonage%20Video.Type.SingleArchiveResponse.md)\>

A promise that resolves with information about the stopped archive.

#### Example

```ts
const archive = await videoClient.stopArchive(ARCHIVE_ID);

console.log(archive.status);
```

#### Source

[video/lib/video.ts:1012](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L1012)

***

### stopBroadcast()

> **stopBroadcast**(`broadcastId`): `Promise`\<[`BroadcastDetailsResponse`](Vonage%20Video.Type.BroadcastDetailsResponse.md)\>

Stops a broadcast with the given broadcast ID.

#### Parameters

• **broadcastId**: `string`

The ID of the broadcast to stop.

#### Returns

`Promise`\<[`BroadcastDetailsResponse`](Vonage%20Video.Type.BroadcastDetailsResponse.md)\>

A promise that resolves with information about the stopped broadcast.

#### Example

```ts
const broadcast = await videoClient.stopBroadcast(BROADCAST_ID);
console.log(broadcast.status);
```

#### Source

[video/lib/video.ts:1031](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L1031)

***

### stopExperienceComposerRender()

> **stopExperienceComposerRender**(`renderId`): `Promise`\<`void`\>

Stops an Experience Composer render with the given render ID.

#### Parameters

• **renderId**: `string`

The ID of the Experience Composer render to stop.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the render is successfully stopped.

#### Example

```ts
await videoClient.stopExperienceComposerRender(RENDER_ID);
```

#### Source

[video/lib/video.ts:1051](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L1051)

***

### stripBlankValues()

> `private` **stripBlankValues**\<`T`\>(`obj`): `T`

#### Type parameters

• **T**

#### Parameters

• **obj**: `T`

#### Returns

`T`

#### Source

[video/lib/video.ts:574](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L574)

***

### updateArchiveLayout()

> **updateArchiveLayout**(`archiveId`, `layout`): `Promise`\<`void`\>

Updates the layout of an archive with the given archive ID.

#### Parameters

• **archiveId**: `string`

The ID of the archive to update the layout for.

• **layout**: [`ArchiveLayout`](Vonage%20Video.Type.ArchiveLayout.md)

The new layout configuration to set for the archive.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the layout is successfully updated.

#### Example

```ts
await videoClient.updateArchiveLayout(
```

#### Source

[video/lib/video.ts:1069](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L1069)

***

### updateBroadcast()

> **updateBroadcast**(`config`): `Promise`\<`void`\>

Updates the configuration of a broadcast with the given broadcast ID.

#### Parameters

• **config**: [`BroadcastUpdateConfig`](Vonage%20Video.Type.BroadcastUpdateConfig.md)

The configuration options to update the broadcast.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the broadcast is successfully updated.

#### Example

```ts

await videoClient.updateBroadcast({
  broadcastId: BROADCAST_ID,
  hasAudio: true,
})
```

#### Source

[video/lib/video.ts:1094](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/video.ts#L1094)
