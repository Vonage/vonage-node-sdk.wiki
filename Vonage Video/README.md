**Vonage Video** • **Docs**

***

[Documentation](../README.md) / Vonage Video

# Vonage Video SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/video?label=%40vonage%2Fvideo&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Video SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

* [Installation](#installation)
* [Usage](#usage)
* [Promise](#promises)
* [Testing](#testing)
* [Supported APIs](#supported-apis)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Video API.

### With NPM

```bash
npm install @vonage/video
```

### With Yarn

```bash
yarn add @vonage/video
```

## Usage

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `video` property off of the client that you instantiate.

```js
const { Auth } = require('@vonage/auth');
const { Vonage } = require('@vonage/server-sdk');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};
const vonage = new Vonage(credentials, options);

const session = await vonage.video.createSession();
```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if you only need to use the Video API. All you need to do is `require('@vonage/video')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/auth');
const { Video } = require('@vonage/video');

const credentials = new Auth({
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
});
const options = {};
const videoClient = new Video(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

This SDK uses Promises to return data.

```js
const session = await videoClient.createSession();
```

## Testing

Run:

```bash
npm test
```

## Supported APIs

The following is a list of Vonage Video APIs and whether the SDK provides support for them:

| API                       |  Supported? |
|---------------------------|:-----------:|
| Session Creation          |      ✅     |
| Signaling                 |      ✅     |
| Force Muting              |      ✅     |
| Archiving                 |      ✅     |
| SIP Interconnect          |      ✅     |
| Live Streaming Broadcasts |      ✅     |
| Experience Composer       |      ✅     |

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: ../../LICENSE.txt

## Enumerations

### ArchiveMode

Enum representing different archive modes.

#### Enumeration Members

##### ALWAYS

> **ALWAYS**: `"always"`

Archive mode set to 'always', where archives are continuously recorded.

###### Source

[video/lib/types/ArchiveMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/ArchiveMode.ts#L13)

##### MANUAL

> **MANUAL**: `"manual"`

Archive mode set to 'manual', where archives are started and stopped manually.

###### Source

[video/lib/types/ArchiveMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/ArchiveMode.ts#L8)

***

### ArchiveOutputMode

Enum representing different output modes for video archives.

#### Enumeration Members

##### COMPOSED

> **COMPOSED**: `"composed"`

Represents the composed output mode where all streams are mixed into one.

###### Source

[video/lib/enums/ArchiveOutputMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/ArchiveOutputMode.ts#L8)

##### INDIVIDUAL

> **INDIVIDUAL**: `"individual"`

Represents the individual output mode where each stream is recorded separately.

###### Source

[video/lib/enums/ArchiveOutputMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/ArchiveOutputMode.ts#L13)

***

### AudioRate

Enum representing different audio sample rates.

#### Enumeration Members

##### 16KHZ

> **16KHZ**: `16000`

Represents an audio sample rate of 16 kHz.

###### Source

[video/lib/enums/AudioRate.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/AudioRate.ts#L8)

##### 8KHZ

> **8KHZ**: `8000`

Represents an audio sample rate of 8 kHz.

###### Source

[video/lib/enums/AudioRate.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/AudioRate.ts#L13)

***

### CaptionStatus

Enum representing different captioning status.

#### Enumeration Members

##### FAILED

> **FAILED**: `"failed"`

Indicates that captioning has failed.

###### Source

[video/lib/enums/CaptionStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/CaptionStatus.ts#L23)

##### PAUSED

> **PAUSED**: `"paused"`

Indicates that captioning has been paused.

###### Source

[video/lib/enums/CaptionStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/CaptionStatus.ts#L18)

##### STARTED

> **STARTED**: `"started"`

Indicates that captioning has started.

###### Source

[video/lib/enums/CaptionStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/CaptionStatus.ts#L8)

##### STOPPED

> **STOPPED**: `"stopped"`

Indicates that captioning has stopped.

###### Source

[video/lib/enums/CaptionStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/CaptionStatus.ts#L13)

***

### ExperienceComposerResolution

Enum representing different resolutions for an experience composer.

#### Enumeration Members

##### HD\_LANDSCAPE

> **HD\_LANDSCAPE**: `"1280x720"`

High definition landscape resolution.

###### Source

[video/lib/enums/ExperienceComposerResolution.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/ExperienceComposerResolution.ts#L20)

##### HD\_PORTRAIT

> **HD\_PORTRAIT**: `"720x1280"`

High definition portrait resolution.

###### Source

[video/lib/enums/ExperienceComposerResolution.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/ExperienceComposerResolution.ts#L25)

##### SD\_LANDSCAPE

> **SD\_LANDSCAPE**: `"640x480"`

Standard definition landscape resolution.

###### Source

[video/lib/enums/ExperienceComposerResolution.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/ExperienceComposerResolution.ts#L10)

##### SD\_PORTRAIT

> **SD\_PORTRAIT**: `"480x640"`

Standard definition portrait resolution.

###### Source

[video/lib/enums/ExperienceComposerResolution.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/ExperienceComposerResolution.ts#L15)

***

### LayoutType

Enum representing different layout types for live streaming broadcasts.

#### Enumeration Members

##### BEST\_FIT

> **BEST\_FIT**: `"bestFit"`

Automatically determine the best fit layout.

###### Source

[video/lib/enums/LayoutType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/LayoutType.ts#L8)

##### CUSTOM

> **CUSTOM**: `"custom"`

Use a custom layout for the broadcast.

###### Source

[video/lib/enums/LayoutType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/LayoutType.ts#L13)

##### HORIZONTAL\_PRESENTATION

> **HORIZONTAL\_PRESENTATION**: `"horizontalPresentation"`

Horizontal presentation layout.

###### Source

[video/lib/enums/LayoutType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/LayoutType.ts#L18)

##### PIP

> **PIP**: `"pip"`

Picture-in-picture (PIP) layout.

###### Source

[video/lib/enums/LayoutType.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/LayoutType.ts#L23)

##### VERTICAL\_PRESENTATION

> **VERTICAL\_PRESENTATION**: `"verticalPresentation"`

Vertical presentation layout.

###### Source

[video/lib/enums/LayoutType.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/LayoutType.ts#L28)

***

### MediaMode

Enum representing media modes for a session.

#### Enumeration Members

##### RELAYED

> **RELAYED**: `"enabled"`

Relayed mode where media is enabled.

###### Source

[video/lib/enums/MediaMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/MediaMode.ts#L13)

##### ROUTED

> **ROUTED**: `"disabled"`

Routed mode where media is disabled.

###### Source

[video/lib/enums/MediaMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/MediaMode.ts#L8)

***

### Resolution

Enum representing different video resolutions for live streaming broadcasts.

#### Enumeration Members

##### FHD\_LANDSCAPE

> **FHD\_LANDSCAPE**: `"1920x1080"`

Full HD landscape resolution (1920x1080 pixels).

###### Source

[video/lib/enums/Resolution.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/Resolution.ts#L8)

##### FHD\_PORTRAIT

> **FHD\_PORTRAIT**: `"1080x1920"`

Full HD portrait resolution (1080x1920 pixels).

###### Source

[video/lib/enums/Resolution.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/Resolution.ts#L13)

##### HD\_LANDSCAPE

> **HD\_LANDSCAPE**: `"1280x720"`

HD landscape resolution (1280x720 pixels).

###### Source

[video/lib/enums/Resolution.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/Resolution.ts#L18)

##### HD\_PORTRAIT

> **HD\_PORTRAIT**: `"720x1280"`

HD portrait resolution (720x1280 pixels).

###### Source

[video/lib/enums/Resolution.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/Resolution.ts#L23)

##### SD\_LANDSCAPE

> **SD\_LANDSCAPE**: `"640x480"`

Standard definition landscape resolution (640x480 pixels).

###### Source

[video/lib/enums/Resolution.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/Resolution.ts#L28)

##### SD\_PORTRAIT

> **SD\_PORTRAIT**: `"480x640"`

Standard definition portrait resolution (480x640 pixels).

###### Source

[video/lib/enums/Resolution.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/Resolution.ts#L33)

***

### StreamMode

Enum representing different stream modes for live streaming broadcasts.

#### Enumeration Members

##### AUTO

> **AUTO**: `"auto"`

Streams are selected automatically based on session rules.

###### Source

[video/lib/enums/StreamMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/StreamMode.ts#L8)

##### MANUAL

> **MANUAL**: `"manual"`

Streams are manually selected for inclusion in the broadcast.

###### Source

[video/lib/enums/StreamMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/enums/StreamMode.ts#L13)

## Classes

### Video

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

#### Remarks

The Video Client is designed to simplify video management tasks within your application.
It provides a comprehensive set of methods and options to configure and control video interactions seamlessly.

#### Examples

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

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Video()

> **new Video**(`credentials`, `options`?): [`Video`](README.md#video)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthParams`](../Vonage%20Auth/README.md#authparams) \| [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Video`](README.md#video)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`constructor`](../Vonage%20Server%20Client/README.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Properties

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

[video/lib/video.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L85)

##### config

> `protected` **config**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`config`](../Vonage%20Server%20Client/README.md#config)

###### Source

server-client/dist/client.d.ts:23

##### transformers

> `static` **transformers**: `__module`

Static property containing utility transformers.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`transformers`](../Vonage%20Server%20Client/README.md#transformers)

###### Source

server-client/dist/client.d.ts:11

#### Methods

##### addArchiveStream()

> **addArchiveStream**(`archiveId`, `streamId`, `audio`?, `video`?): `Promise`\<`void`\>

Adds a stream to an existing archive, allowing you to include additional streams in the archive recording.

###### Parameters

• **archiveId**: `string`

The ID of the archive to which you want to add a stream.

• **streamId**: `string`

The ID of the stream you want to add to the archive.

• **audio?**: `boolean`= `true`

Whether to include audio from the added stream (default: true).

• **video?**: `boolean`= `true`

Whether to include video from the added stream (default: true).

###### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully added to the archive.

###### Throws

If an error occurs while adding the stream to the archive.

###### Example

```ts
await videoClient.addArchiveStream(ARCHIVE_ID, STREAM_ID);
```

###### Source

[video/lib/video.ts:102](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L102)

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

##### addStreamToBroadcast()

> **addStreamToBroadcast**(`broadcastId`, `streamId`): `Promise`\<`void`\>

Adds a stream to an existing broadcast, allowing you to include additional streams in the live broadcast.

###### Parameters

• **broadcastId**: `string`

The ID of the broadcast to which you want to add a stream.

• **streamId**: `string`

The ID of the stream you want to add to the broadcast.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully added to the broadcast.

###### Throws

If an error occurs while adding the stream to the broadcast.

###### Example

```ts
await videoClient.addStreamToBroadcast(BROADCAST_ID, STREAM_ID);
```

###### Source

[video/lib/video.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L133)

##### connectToWebsocket()

> **connectToWebsocket**(`sessionId`, `clientToken`, `config`): `Promise`\<[`WebSocketConnectResponse`](README.md#websocketconnectresponse)\>

Connects to a WebSocket for a specified session using the provided client token and WebSocket configuration.

###### Parameters

• **sessionId**: `string`

The ID of the session to which you want to connect via WebSocket.

• **clientToken**: `string`

The client token generated for authentication.

• **config**: [`WebSocketConfig`](README.md#websocketconfig)

The WebSocket configuration specifying the URI and optional parameters.

###### Returns

`Promise`\<[`WebSocketConnectResponse`](README.md#websocketconnectresponse)\>

A promise that resolves with WebSocket connection details upon successful connection.

###### Throws

If an error occurs during the WebSocket connection process.

###### Example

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

###### Source

[video/lib/video.ts:162](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L162)

##### createSession()

> **createSession**(`sessionOptions`?): `Promise`\<[`Session`](README.md#session)\>

Creates a new session with the specified options.

###### Parameters

• **sessionOptions?**

Optional session configuration options.

• **sessionOptions.archiveMode?**: [`ArchiveMode`](README.md#archivemode)

The archive mode for the session.

• **sessionOptions.location?**: `string`

The location for the session.

• **sessionOptions.mediaMode?**: [`MediaMode`](README.md#mediamode)

The media mode for the session.

###### Returns

`Promise`\<[`Session`](README.md#session)\>

A promise that resolves with details of the newly created session.

###### Throws

If an error occurs during the session creation process.

###### Examples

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

###### Source

[video/lib/video.ts:228](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L228)

##### deleteArchive()

> **deleteArchive**(`archiveId`): `Promise`\<`void`\>

Deletes an archive with the specified archive ID.

###### Parameters

• **archiveId**: `string`

The ID of the archive to delete.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the archive is successfully deleted.

###### Throws

If an error occurs while deleting the archive or if the archive with the given ID does not exist.

###### Example

```ts
await videoClient.deleteArchive(ARCHIVE_ID);
```

###### Source

[video/lib/video.ts:264](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L264)

##### disableCaptions()

> **disableCaptions**(`captionId`): `Promise`\<`void`\>

Disables captions for a specific caption ID.

###### Parameters

• **captionId**: `string`

The ID of the caption to disable.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the captions are successfully disabled.

###### Throws

If an error occurs while disabling captions or if the caption with the given ID does not exist.

###### Example

```ts
await videoClient.disableCaptions(CAPTION_ID);
```

###### Source

[video/lib/video.ts:282](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L282)

##### disableForceMute()

> **disableForceMute**(`sessionId`, `excludedStreamIds`): `Promise`\<[`ProjectDetailsResponse`](README.md#projectdetailsresponse)\>

Disables force mute for a session, allowing audio for all streams.

###### Parameters

• **sessionId**: `string`

The ID of the session for which to disable force mute.

• **excludedStreamIds**: `string`[]= `[]`

An optional array of stream IDs to exclude from the force mute operation.

###### Returns

`Promise`\<[`ProjectDetailsResponse`](README.md#projectdetailsresponse)\>

A promise that resolves when the force mute is successfully disabled for the session.

###### Throws

If an error occurs while disabling force mute or if the session with the given ID does not exist.

###### Example

```ts
const forceMute = await videoClient.disableForceMute(SESSION_ID);
console.log(forceMute.status);
```

###### Source

[video/lib/video.ts:302](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L302)

##### disconnectClient()

> **disconnectClient**(`sessionId`, `connectionId`): `Promise`\<`void`\>

Disconnects a client from a session.

###### Parameters

• **sessionId**: `string`

The ID of the session from which to disconnect the client.

• **connectionId**: `string`

The ID of the client's connection to disconnect.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the client is successfully disconnected from the session.

###### Throws

If an error occurs while disconnecting the client or if the session or connection with the given IDs do not exist.

###### Example

```ts
await videoClient.disconnectClient(SESSION_ID, CONNECTION_ID);
```

###### Source

[video/lib/video.ts:322](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L322)

##### disconnectWebsocket()

> **disconnectWebsocket**(`callId`): `Promise`\<`void`\>

Disconnects a WebSocket connection associated with a call or session.

###### Parameters

• **callId**: `string`

The ID of the call or session to which the WebSocket connection is associated.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the WebSocket connection is successfully disconnected.

###### Throws

If an error occurs while disconnecting the WebSocket connection or if the call or session with the given ID does not exist.

###### Example

```ts
await videoClient.disconnectWebsocket(CALL_ID);
```

###### Source

[video/lib/video.ts:343](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L343)

##### enableCaptions()

> **enableCaptions**(`sessionId`, `clientToken`, `captionOptions`?): `Promise`\<[`EnableCaptionResponse`](README.md#enablecaptionresponse)\>

Enables captions for a session using the specified client token and caption options.

###### Parameters

• **sessionId**: `string`

The ID of the session to enable captions for.

• **clientToken**: `string`

The client token associated with the session, used for authentication.

• **captionOptions?**: [`CaptionOptions`](README.md#captionoptions)= `{}`

Optional caption options to configure caption behavior.

###### Returns

`Promise`\<[`EnableCaptionResponse`](README.md#enablecaptionresponse)\>

A promise that resolves with an `EnableCaptionResponse` containing information about the enabled captions.

###### Throws

If an error occurs while enabling captions or if the session with the given ID does not exist.

###### Example

```ts
const result = await videoClient.enableCaptions(SESSION_ID, CLIENT_TOKEN);
console.log(result.captionId);
```

###### Source

[video/lib/video.ts:364](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L364)

##### forceMuteAll()

> **forceMuteAll**(`sessionId`, `excludedStreamIds`?): `Promise`\<[`ProjectDetailsResponse`](README.md#projectdetailsresponse)\>

Forces muting of all streams in a session, except those specified in the `excludedStreamIds` array.

###### Parameters

• **sessionId**: `string`

The ID of the session in which to force mute streams.

• **excludedStreamIds?**: `string`[]= `[]`

An optional array of stream IDs to exclude from muting.

###### Returns

`Promise`\<[`ProjectDetailsResponse`](README.md#projectdetailsresponse)\>

A promise that resolves with a `ProjectDetailsResponse` containing updated session details after muting.

###### Throws

If an error occurs while muting the streams or if the session with the given ID does not exist.

###### Example

```ts
const forceMute = await videoClient.forceMuteAll(SESSION_ID);
console.log(forceMute.status);
```

###### Source

[video/lib/video.ts:395](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L395)

##### generateClientToken()

> **generateClientToken**(`sessionId`, `tokenOptions`?): `string`

Generates a client token for connecting to a session with the specified options.

###### Parameters

• **sessionId**: `string`

The ID of the session to generate the client token for.

• **tokenOptions?**: [`ClientTokenOptions`](README.md#clienttokenoptions)

Optional token options including role, data, and expiration time.

###### Returns

`string`

A client token that can be used for authentication when connecting to a session.

###### Example

```ts
const token = videoClient.generateClientToken(SESSION_ID);
console.log(`The token is ${token}`);
```

###### Source

[video/lib/video.ts:415](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L415)

##### getArchive()

> **getArchive**(`archiveId`): `Promise`\<[`SingleArchiveResponse`](README.md#singlearchiveresponse)\>

Retrieves information about a specific archive by its ID.

###### Parameters

• **archiveId**: `string`

The ID of the archive to retrieve.

###### Returns

`Promise`\<[`SingleArchiveResponse`](README.md#singlearchiveresponse)\>

A promise that resolves to the details of the requested archive.

###### Example

```ts
const archive = await videoClient.getArchive(ARCHIVE_ID);
console.log(archive.createdAt);
```

###### Source

[video/lib/video.ts:464](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L464)

##### getBroadcast()

> **getBroadcast**(`broadcastId`): `Promise`\<[`BroadcastDetailsResponse`](README.md#broadcastdetailsresponse)\>

Retrieves information about a specific broadcast by its ID.

###### Parameters

• **broadcastId**: `string`

The ID of the broadcast to retrieve.

###### Returns

`Promise`\<[`BroadcastDetailsResponse`](README.md#broadcastdetailsresponse)\>

A promise that resolves to the details of the requested broadcast.

```ts
const broadcast = await videoClient.getBroadcast(BROADCAST_ID);
console.log(broadcast.createdAt);
```

###### Source

[video/lib/video.ts:482](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L482)

##### getCaptionStatus()

> **getCaptionStatus**(`captionId`): `Promise`\<[`CaptionStatusResponse`](README.md#captionstatusresponse)\>

Retrieves the status of a caption by its ID.

###### Parameters

• **captionId**: `string`

The ID of the caption to retrieve the status for.

###### Returns

`Promise`\<[`CaptionStatusResponse`](README.md#captionstatusresponse)\>

A promise that resolves to the status of the requested caption.

###### Example

```ts
const captionStatus = await videoClient.getCaptionStatus(CAPTION_ID);
console.log(captionStatus.status);
```

###### Source

[video/lib/video.ts:503](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L503)

##### getExperienceComposerRender()

> **getExperienceComposerRender**(`renderId`): `Promise`\<[`ExperienceComposerResponse`](README.md#experiencecomposerresponse)\>

Retrieves the details of an Experience Composer render by its ID.

###### Parameters

• **renderId**: `string`

The ID of the Experience Composer render to retrieve.

###### Returns

`Promise`\<[`ExperienceComposerResponse`](README.md#experiencecomposerresponse)\>

A promise that resolves to the details of the requested Experience Composer render.

###### Example

```ts
const render = await videoClient.getExperienceComposerRender(RENDER_ID);
console.log(render.createdAt);
```

###### Source

[video/lib/video.ts:524](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L524)

##### getStreamInfo()

> **getStreamInfo**(`sessionId`, `streamId`?): `Promise`\<[`SingleStreamLayoutResponse`](README.md#singlestreamlayoutresponse) \| [`MultiStreamLayoutResponse`](README.md#multistreamlayoutresponse)\>

Retrieves information about one or more streams in a session.

###### Parameters

• **sessionId**: `string`

The ID of the session to retrieve stream information from.

• **streamId?**: `string`

Optional. The ID of a specific stream to retrieve information for.

###### Returns

`Promise`\<[`SingleStreamLayoutResponse`](README.md#singlestreamlayoutresponse) \| [`MultiStreamLayoutResponse`](README.md#multistreamlayoutresponse)\>

A promise that resolves to stream information. If a specific `streamId` is provided, it resolves to a single stream's information (SingleStreamLayoutResponse), otherwise, it resolves to multiple streams' information (MultiStreamLayoutResponse).

###### Example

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

###### Source

[video/lib/video.ts:553](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L553)

##### intiateSIPCall()

> **intiateSIPCall**(`sessionId`, `options`): `Promise`\<[`SIPCallResponse`](README.md#sipcallresponse)\>

Initiates a SIP call within a session.

###### Parameters

• **sessionId**: `string`

The ID of the session in which to initiate the SIP call.

• **options**: [`SIPCallOptions`](README.md#sipcalloptions)

The options for initiating the SIP call.

###### Returns

`Promise`\<[`SIPCallResponse`](README.md#sipcallresponse)\>

A promise that resolves to the SIP call response, including the call ID and other details.

###### Examples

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

###### Source

[video/lib/video.ts:611](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L611)

##### listExperienceComposerRenders()

> **listExperienceComposerRenders**(`filter`): `Promise`\<[`MultiExperienceComposerResponse`](README.md#multiexperiencecomposerresponse)\>

Lists Experience Composer renders based on the specified filter criteria.

###### Parameters

• **filter**: [`ExperienceComposerListFilter`](README.md#experiencecomposerlistfilter)

An optional filter to apply when listing Experience Composer renders.

###### Returns

`Promise`\<[`MultiExperienceComposerResponse`](README.md#multiexperiencecomposerresponse)\>

A promise that resolves to a list of Experience Composer renders matching the filter criteria.

###### Example

```ts
const renders = await videoClient.listExperienceComposerRenders();
for (const render of renders.items) {
  console.log(render.id);
}
```

###### Source

[video/lib/video.ts:644](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L644)

##### muteAllStreams()

> `protected` **muteAllStreams**(`sessionId`, `active`, `excludedStreamIds`): `Promise`\<[`ProjectDetailsResponse`](README.md#projectdetailsresponse)\>

Mutes or unmutes all streams in a session, optionally excluding specific stream IDs from muting.

###### Parameters

• **sessionId**: `string`

The ID of the session in which to mute or unmute streams.

• **active**: `boolean`

`true` to mute all streams, `false` to unmute all streams.

• **excludedStreamIds**: `string`[]= `[]`

An optional array of stream IDs to exclude from muting/unmuting.

###### Returns

`Promise`\<[`ProjectDetailsResponse`](README.md#projectdetailsresponse)\>

A promise that resolves to the updated session details.

###### Example

```ts
const forceMute = await videoClient.muteAll(SESSION_ID);
console.log(forceMute.status);
```

###### Source

[video/lib/video.ts:668](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L668)

##### muteStream()

> **muteStream**(`sessionId`, `streamId`): `Promise`\<[`ProjectDetailsResponse`](README.md#projectdetailsresponse)\>

Mutes or unmutes a specific stream in a session.

###### Parameters

• **sessionId**: `string`

The ID of the session containing the stream.

• **streamId**: `string`

The ID of the stream to mute or unmute.

###### Returns

`Promise`\<[`ProjectDetailsResponse`](README.md#projectdetailsresponse)\>

A promise that resolves to the updated session details.

###### Example

```ts
const forceMute = await videoClient.muteStream(SESSION_ID, STREAM_ID);
console.log(forceMute.status);
```

###### Source

[video/lib/video.ts:696](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L696)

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

##### playDTMF()

> **playDTMF**(`sessionId`, `digits`, `connectionId`?): `Promise`\<`void`\>

Sends DTMF (Dual-Tone Multi-Frequency) tones to a specific session or connection.

###### Parameters

• **sessionId**: `string`

The ID of the session to send DTMF tones to.

• **digits**: `string`

The DTMF tones to play.

• **connectionId?**: `string`

Optional. The ID of the connection within the session to send DTMF tones to.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the DTMF tones have been played.

###### Example

```ts
await videoClient.playDTMF(SESSION_ID, '1234');
```

###### Source

[video/lib/video.ts:719](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L719)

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

##### removeArchiveStream()

> **removeArchiveStream**(`archiveId`, `streamId`): `Promise`\<`void`\>

Removes a stream from an archive.

###### Parameters

• **archiveId**: `string`

The ID of the archive from which to remove the stream.

• **streamId**: `string`

The ID of the stream to remove from the archive.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully removed from the archive.

###### Example

```ts
await videoClient.removeArchiveStream(ARCHIVE_ID, STREAM_ID);
```

###### Source

[video/lib/video.ts:744](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L744)

##### removeStreamFromBroadcast()

> **removeStreamFromBroadcast**(`broadcastId`, `streamId`): `Promise`\<`void`\>

Removes a stream from a broadcast.

###### Parameters

• **broadcastId**: `string`

The ID of the broadcast from which to remove the stream.

• **streamId**: `string`

The ID of the stream to remove from the broadcast.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully removed from the broadcast.

###### Example

```ts
await videoClient.removeStreamFromBroadcast(BROADCAST_ID, STREAM_ID);
```

###### Source

[video/lib/video.ts:766](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L766)

##### searchArchives()

> **searchArchives**(`filter`?): `Promise`\<[`MultiArchiveResponse`](README.md#multiarchiveresponse)\>

Searches for archives based on the specified filter criteria.

###### Parameters

• **filter?**: [`ArchiveSearchFilter`](README.md#archivesearchfilter)

Optional filter criteria to narrow down the search.

###### Returns

`Promise`\<[`MultiArchiveResponse`](README.md#multiarchiveresponse)\>

A promise that resolves with the search results, including multiple archive items.

###### Examples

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

###### Source

[video/lib/video.ts:798](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L798)

##### searchBroadcasts()

> **searchBroadcasts**(`filter`?): `Promise`\<[`MultiBroadcastResponse`](README.md#multibroadcastresponse)\>

Searches for broadcasts based on the specified filter criteria.

###### Parameters

• **filter?**: [`BroadcastSearchFilter`](README.md#broadcastsearchfilter)

Optional filter criteria to narrow down the search.

###### Returns

`Promise`\<[`MultiBroadcastResponse`](README.md#multibroadcastresponse)\>

A promise that resolves with the search results, including multiple broadcast items.

###### Examples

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

###### Source

[video/lib/video.ts:833](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L833)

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

##### sendSignal()

> **sendSignal**(`signal`, `sessionId`, `connectionId`?): `Promise`\<`void`\>

Sends a signal to a session or a specific connection within a session.

###### Parameters

• **signal**: [`Signal`](README.md#signal)

The signal to send, including a type and data.

• **sessionId**: `string`

The ID of the session to which the signal will be sent.

• **connectionId?**: `string`

Optional. The ID of the connection within the session to which the signal will be sent. If not provided, the signal will be sent to the entire session.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the signal is successfully sent.

###### Example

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

###### Source

[video/lib/video.ts:861](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L861)

##### setStreamClassLists()

> **setStreamClassLists**(`sessionId`, `settings`): `Promise`\<`void`\>

Sets the stream class lists for one or more streams within a session.

###### Parameters

• **sessionId**: `string`

The ID of the session for which stream class lists will be set.

• **settings**: [`StreamClassList`](README.md#streamclasslist)[]

An array of objects specifying the stream ID and corresponding class lists to be set.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the stream class lists are successfully set.

###### Example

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

###### Source

[video/lib/video.ts:895](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L895)

##### startArchive()

> **startArchive**(`sessionId`, `options`?): `Promise`\<[`SingleArchiveResponse`](README.md#singlearchiveresponse)\>

Starts an archive for a given session with optional configuration.

###### Parameters

• **sessionId**: `string`

The ID of the session to archive.

• **options?**: [`ArchiveOptions`](README.md#archiveoptions)

Optional configuration for the archive, such as audio/video settings, layout, and more.

###### Returns

`Promise`\<[`SingleArchiveResponse`](README.md#singlearchiveresponse)\>

A promise that resolves with information about the started archive.

###### Example

```ts
const archive = await videoClient.startArchive(SESSION_ID);
console.log(archive.id);
```

###### Source

[video/lib/video.ts:918](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L918)

##### startBroadcast()

> **startBroadcast**(`sessionId`, `config`): `Promise`\<[`BroadcastDetailsResponse`](README.md#broadcastdetailsresponse)\>

Starts a broadcast for a given session with the specified configuration.

###### Parameters

• **sessionId**: `string`

The ID of the session to start broadcasting.

• **config**: [`BroadcastConfig`](README.md#broadcastconfig)

Configuration for the broadcast, including stream settings, layout, and more.

###### Returns

`Promise`\<[`BroadcastDetailsResponse`](README.md#broadcastdetailsresponse)\>

A promise that resolves with information about the started broadcast.

###### Example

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

###### Source

[video/lib/video.ts:955](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L955)

##### startExperienceComposerRender()

> **startExperienceComposerRender**(`sessionId`, `token`, `config`): `Promise`\<[`ExperienceComposerResponse`](README.md#experiencecomposerresponse)\>

Starts rendering an experience composer with the provided configuration.

###### Parameters

• **sessionId**: `string`

The ID of the session associated with the experience composer.

• **token**: `string`

The client token for authentication.

• **config**: [`ExperienceComposerOptions`](README.md#experiencecomposeroptions)

Configuration options for the experience composer rendering.

###### Returns

`Promise`\<[`ExperienceComposerResponse`](README.md#experiencecomposerresponse)\>

A promise that resolves with information about the started experience composer rendering.

###### Example

```ts

const render = await videoClient.startExperienceComposerRender(
  SESSION_ID,
  token,
)

console.log(render.id);
```

###### Source

[video/lib/video.ts:986](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L986)

##### stopArchive()

> **stopArchive**(`archiveId`): `Promise`\<[`SingleArchiveResponse`](README.md#singlearchiveresponse)\>

Stops an archive with the given archive ID.

###### Parameters

• **archiveId**: `string`

The ID of the archive to stop.

###### Returns

`Promise`\<[`SingleArchiveResponse`](README.md#singlearchiveresponse)\>

A promise that resolves with information about the stopped archive.

###### Example

```ts
const archive = await videoClient.stopArchive(ARCHIVE_ID);

console.log(archive.status);
```

###### Source

[video/lib/video.ts:1012](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L1012)

##### stopBroadcast()

> **stopBroadcast**(`broadcastId`): `Promise`\<[`BroadcastDetailsResponse`](README.md#broadcastdetailsresponse)\>

Stops a broadcast with the given broadcast ID.

###### Parameters

• **broadcastId**: `string`

The ID of the broadcast to stop.

###### Returns

`Promise`\<[`BroadcastDetailsResponse`](README.md#broadcastdetailsresponse)\>

A promise that resolves with information about the stopped broadcast.

###### Example

```ts
const broadcast = await videoClient.stopBroadcast(BROADCAST_ID);
console.log(broadcast.status);
```

###### Source

[video/lib/video.ts:1031](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L1031)

##### stopExperienceComposerRender()

> **stopExperienceComposerRender**(`renderId`): `Promise`\<`void`\>

Stops an Experience Composer render with the given render ID.

###### Parameters

• **renderId**: `string`

The ID of the Experience Composer render to stop.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the render is successfully stopped.

###### Example

```ts
await videoClient.stopExperienceComposerRender(RENDER_ID);
```

###### Source

[video/lib/video.ts:1051](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L1051)

##### stripBlankValues()

> `private` **stripBlankValues**\<`T`\>(`obj`): `T`

###### Type parameters

• **T**

###### Parameters

• **obj**: `T`

###### Returns

`T`

###### Source

[video/lib/video.ts:574](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L574)

##### updateArchiveLayout()

> **updateArchiveLayout**(`archiveId`, `layout`): `Promise`\<`void`\>

Updates the layout of an archive with the given archive ID.

###### Parameters

• **archiveId**: `string`

The ID of the archive to update the layout for.

• **layout**: [`ArchiveLayout`](README.md#archivelayout)

The new layout configuration to set for the archive.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the layout is successfully updated.

###### Example

```ts
await videoClient.updateArchiveLayout(
```

###### Source

[video/lib/video.ts:1069](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L1069)

##### updateBroadcast()

> **updateBroadcast**(`config`): `Promise`\<`void`\>

Updates the configuration of a broadcast with the given broadcast ID.

###### Parameters

• **config**: [`BroadcastUpdateConfig`](README.md#broadcastupdateconfig)

The configuration options to update the broadcast.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the broadcast is successfully updated.

###### Example

```ts

await videoClient.updateBroadcast({
  broadcastId: BROADCAST_ID,
  hasAudio: true,
})
```

###### Source

[video/lib/video.ts:1094](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/video.ts#L1094)

## Type Aliases

### ArchiveLayout

> **ArchiveLayout**: `object`

Represents the layout configuration for an archive.

#### Type declaration

##### screenshareType?

> `optional` **screenshareType**: `string`

Optional: The screenshare layout type to use when there is a screen-sharing
stream in the archive (only applicable if type is 'bestFit' and
screenshareType is set).

##### stylesheet?

> `optional` **stylesheet**: `string`

Optional: The stylesheet used for custom layout (only applicable if type is 'custom').

##### type

> **type**: [`LayoutType`](README.md#layouttype)

The type of layout to be used for the archive.

#### Source

[video/lib/types/ArchiveLayout.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/ArchiveLayout.ts#L6)

***

### ArchiveOptions

> **ArchiveOptions**: `object`

Interface representing options for creating an archive.

#### Type declaration

##### hasAudio?

> `optional` **hasAudio**: `boolean`

Flag indicating whether audio should be included in the archive.

##### hasVideo?

> `optional` **hasVideo**: `boolean`

Flag indicating whether video should be included in the archive.

##### layout?

> `optional` **layout**: [`ArchiveLayout`](README.md#archivelayout)

Layout configuration for the archive.

##### name?

> `optional` **name**: `string`

Name of the archive.

##### outputMode?

> `optional` **outputMode**: [`ArchiveOutputMode`](README.md#archiveoutputmode)

Output mode for the archive.

##### resolution?

> `optional` **resolution**: [`Resolution`](README.md#resolution)

Resolution for the archive.

##### streamMode?

> `optional` **streamMode**: [`StreamMode`](README.md#streammode)

Stream mode for the archive.

#### Source

[video/lib/types/ArchiveOptions.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/ArchiveOptions.ts#L7)

***

### ArchiveSearchFilter

> **ArchiveSearchFilter**: `object`

Interface representing filters for searching archives.

#### Type declaration

##### count?

> `optional` **count**: `number`

The number of archives to retrieve starting at the offset. Default is 50, with a maximum of 1000.

##### offset?

> `optional` **offset**: `number`

The start offset in the list of existing archives.

##### sessionId?

> `optional` **sessionId**: `string`

Retrieve archives for a specific session ID.

#### Source

[video/lib/types/ArchiveSearchFilter.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/ArchiveSearchFilter.ts#L4)

***

### BroadcastConfig

> **BroadcastConfig**: `object`

Interface representing configuration options for a live streaming broadcast.

#### Type declaration

##### hasAudio?

> `optional` **hasAudio**: `boolean`

Whether the broadcast has audio.

##### hasVideo?

> `optional` **hasVideo**: `boolean`

Whether the broadcast has video.

##### layout?

> `optional` **layout**: [`LayoutType`](README.md#layouttype)

The layout type for the broadcast.

##### maxBitrate?

> `optional` **maxBitrate**: `number`

The maximum bitrate for the stream.

##### maxDuration?

> `optional` **maxDuration**: `number`

The maximum duration for the broadcast, in seconds. The broadcast will
automatically stop when the maximum duration is reached.

##### multiBroadcastTag?

> `optional` **multiBroadcastTag**: `string`

The unique tag for simultaneous broadcasts (if one was set).

##### outputs

> **outputs**: [`BroadcastOutputs`](README.md#broadcastoutputs)

Configuration options for different types of broadcast streams (HLS and RTMP).

##### resolution?

> `optional` **resolution**: [`Resolution`](README.md#resolution)

The resolution of the broadcast.

##### streamMode?

> `optional` **streamMode**: [`StreamMode`](README.md#streammode)

The stream mode for the broadcast.

#### Source

[video/lib/types/BroadcastConfig.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/BroadcastConfig.ts#L37)

***

### BroadcastDetailsResponse

> **BroadcastDetailsResponse**: `object`

Represents the response containing details about a live streaming broadcast.

#### Type declaration

##### applicationId

> **applicationId**: `string`

The Vonage Application UUID.

##### broadcastUrls

> **broadcastUrls**: `object`

An object containing details about the HLS and RTMP broadcasts.

##### broadcastUrls.hls?

> `optional` **hls**: `string`

The URL for the HLS broadcast.

##### broadcastUrls.rtmp

> **rtmp**: [`RTMPStream`](README.md#rtmpstream)[]

An array of RTMP streams.

##### createdAt

> **createdAt**: `number`

The time the broadcast started, expressed in milliseconds since the Unix epoch (January 1, 1970, 00:00:00 UTC).

##### hasAudio

> **hasAudio**: `boolean`

Indicates whether the broadcast has audio.

##### hasVideo

> **hasVideo**: `boolean`

Indicates whether the broadcast has video.

##### id

> **id**: `string`

The unique ID for the broadcast.

##### maxBitrate?

> `optional` **maxBitrate**: `number`

The maximum bitrate for the stream.

##### maxDuration?

> `optional` **maxDuration**: `number`

The maximum duration for the broadcast (if one was set), in seconds.

##### multiBroadcasTag?

> `optional` **multiBroadcasTag**: `string`

The unique tag for simultaneous broadcasts (if one was set).

##### resolution?

> `optional` **resolution**: [`Resolution`](README.md#resolution)

The resolution of the broadcast, if set.

##### sessionId

> **sessionId**: `string`

The Vonage Video session ID associated with the broadcast.

##### settings?

> `optional` **settings**: `object`

An object containing settings for HLS.

##### settings.hls?

> `optional` **hls**: [`HlsSettings`](README.md#hlssettings)

HLS settings.

##### streamMode

> **streamMode**: [`StreamMode`](README.md#streammode)

The stream mode for the broadcast.

##### updatedAt

> **updatedAt**: `number`

The timestamp when the broadcast was last updated, expressed in milliseconds since the Unix epoch.

#### Source

[video/lib/types/Response/BroadcastDetailsResponse.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/BroadcastDetailsResponse.ts#L17)

***

### BroadcastOutputs

> **BroadcastOutputs**: `object`

Interface representing configuration options for different types of broadcast streams (HLS and RTMP).

#### Type declaration

##### hls?

> `optional` **hls**: [`HLSConfig`](README.md#hlsconfig)

Configuration options for HLS streaming.

##### rtmp

> **rtmp**: [`RTMPStream`](README.md#rtmpstream)[]

Configuration options for RTMP streaming.

#### Source

[video/lib/types/BroadcastConfig.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/BroadcastConfig.ts#L22)

***

### BroadcastSearchFilter

> **BroadcastSearchFilter**: `object`

Interface representing a filter for searching broadcasts.

#### Type declaration

##### count?

> `optional` **count**: `number`

The maximum number of items to return.

##### offset?

> `optional` **offset**: `number`

The offset for paginating the results.

##### sessionId?

> `optional` **sessionId**: `string`

The session ID to filter broadcasts by.

#### Source

[video/lib/types/BroadcastSearchFilter.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/BroadcastSearchFilter.ts#L4)

***

### BroadcastUpdateConfig

> **BroadcastUpdateConfig**: `object`

Interface representing the configuration for updating a broadcast.

#### Type declaration

##### addStream?

> `optional` **addStream**: `string`

The ID of a stream to add to the broadcast.

##### broadcastId

> **broadcastId**: `string`

The ID of the broadcast to update.

##### hasAudio?

> `optional` **hasAudio**: `boolean`

Whether to include audio in the broadcast.

##### hasVideo?

> `optional` **hasVideo**: `boolean`

Whether to include video in the broadcast.

##### removeStream?

> `optional` **removeStream**: `string`

The ID of a stream to remove from the broadcast.

#### Source

[video/lib/types/BroadcastUpdateConfig.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/BroadcastUpdateConfig.ts#L4)

***

### CaptionOptions

> **CaptionOptions**: `object`

Interface representing options for captions.

#### Type declaration

##### languageCode?

> `optional` **languageCode**: `"en-us"`

The language code for captions (e.g., "en-us").

##### maxDuration?

> `optional` **maxDuration**: `number`

The maximum duration for captions.

##### partialCaptions?

> `optional` **partialCaptions**: `"true"` \| `"false"`

Whether to generate partial captions.

##### statusCallbackUrl?

> `optional` **statusCallbackUrl**: `string`

The URL for the status callback of captions.

#### Source

[video/lib/types/CaptionOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/CaptionOptions.ts#L4)

***

### CaptionStatusResponse

> **CaptionStatusResponse**: `object`

Represents a response containing the status of captions for a live streaming broadcast.

#### Type declaration

##### applicationId

> **applicationId**: `string`

The Vonage Application UUID.

##### captionId

> **captionId**: `string`

The unique ID for the caption.

##### createdAt

> **createdAt**: `number`

The time when the caption was created, expressed in milliseconds since the
Unix epoch (January 1, 1970, 00:00:00 UTC).

##### duration

> **duration**: `number`

The duration of the caption, in seconds.

##### languageCode

> **languageCode**: `"en-us"`

The language code of the captions (e.g., "en-us" for English, US).

##### provider

> **provider**: `"aws-transcribe"`

The caption provider (e.g., "aws-transcribe").

##### reason?

> `optional` **reason**: `string`

An optional reason for the caption status.

##### sessionId

> **sessionId**: `string`

The Vonage Video session ID associated with the broadcast.

##### status

> **status**: [`CaptionStatus`](README.md#captionstatus)

The status of the captions.

##### updatedAt

> **updatedAt**: `number`

The timestamp when the caption was last updated, expressed in milliseconds since the Unix epoch.

#### Source

[video/lib/types/Response/CaptionStatusResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/CaptionStatusResponse.ts#L6)

***

### ClientTokenClaims

> **ClientTokenClaims**: `object`

Interface representing claims for a client token.

#### Type declaration

##### acl

> **acl**: `object`

Access control list (ACL) for paths.

##### acl.paths

> **paths**: `object`

Paths and associated objects in the ACL.

###### Index signature

 \[`key`: `string`\]: `object`

##### connection\_data?

> `optional` **connection\_data**: `string`

Connection data associated with the token (optional).

##### data?

> `optional` **data**: `string`

Additional data for the token (optional).

##### exp?

> `optional` **exp**: `number`

The expiration time of the token (optional).

##### initial\_layout\_class\_list

> **initial\_layout\_class\_list**: `string`

The initial layout class list.

##### role

> **role**: `string`

The role of the token.

##### scope

> **scope**: `string`

The scope of the token.

##### session\_id

> **session\_id**: `string`

The session ID associated with the token.

##### sub

> **sub**: `string`

The subject of the token.

#### Source

[video/lib/types/ClientTokenClaims.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/ClientTokenClaims.ts#L4)

***

### ClientTokenOptions

> **ClientTokenOptions**: `object`

Interface representing options for generating a client token.

#### Type declaration

##### data?

> `optional` **data**: `string`

Additional data for the client token (optional).

##### expireTime?

> `optional` **expireTime**: `number`

The expiration time of the client token in seconds (optional).

##### initialLayoutClassList?

> `optional` **initialLayoutClassList**: `string`[]

An array of initial layout class list for the client token (optional).

##### role?

> `optional` **role**: `string`

The role associated with the client token (optional).

#### Source

[video/lib/types/ClientTokenOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/ClientTokenOptions.ts#L4)

***

### CreateSessionResponse

> **CreateSessionResponse**: `object`

Represents a response containing the details of a created session.

#### Type declaration

##### create\_dt

> **create\_dt**: `string`

The creation date and time of the session in string format.

##### media\_server\_url

> **media\_server\_url**: `string`

The URL of the media server associated with the session.

##### project\_id

> **project\_id**: `string`

The project ID associated with the session.

##### session\_id

> **session\_id**: `string`

The unique session ID.

#### Source

[video/lib/types/Response/CreateSessionResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/CreateSessionResponse.ts#L4)

***

### EnableCaptionResponse

> **EnableCaptionResponse**: `object`

Represents a response indicating the ID of the enabled caption.

#### Type declaration

##### captionsId

> **captionsId**: `string`

The unique ID of the enabled caption.

#### Source

[video/lib/types/Response/EnableCaptionResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/EnableCaptionResponse.ts#L4)

***

### ExperienceComposerListFilter

> **ExperienceComposerListFilter**: `object`

Interface representing filters for listing Experience Composer items.

#### Type declaration

##### count?

> `optional` **count**: `number`

The maximum number of items to retrieve (optional).

##### offset?

> `optional` **offset**: `number`

The offset for paginating through the list (optional).

#### Source

[video/lib/types/ExperienceComposerListFilter.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/ExperienceComposerListFilter.ts#L4)

***

### ExperienceComposerOptions

> **ExperienceComposerOptions**: `object`

Interface representing options for creating an Experience Composer.

#### Type declaration

##### maxDuration?

> `optional` **maxDuration**: `number`

The maximum duration for the Experience Composer (optional).

##### properties?

> `optional` **properties**: `object`

Optional properties for the Experience Composer.

##### properties.name?

> `optional` **name**: `string`

The name of the Experience Composer.

##### resolution?

> `optional` **resolution**: [`ExperienceComposerResolution`](README.md#experiencecomposerresolution)

The resolution of the Experience Composer (optional).

##### statusCallbackUrl?

> `optional` **statusCallbackUrl**: `string`

The callback URL for status updates (optional).

##### url

> **url**: `string`

The URL of the Experience Composer.

#### Source

[video/lib/types/ExperienceComposerOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/ExperienceComposerOptions.ts#L6)

***

### ExperienceComposerResponse

> **ExperienceComposerResponse**: `object`

Represents a response from the Experience Composer.

#### Type declaration

##### applicationId

> **applicationId**: `string`

The application ID associated with the response.

##### createdAt

> **createdAt**: `number`

The timestamp when the response was created (milliseconds since the Unix epoch).

##### id

> **id**: `string`

The unique ID of the response.

##### reason?

> `optional` **reason**: `string`

An optional reason for the status, if available.

##### resolution

> **resolution**: [`ExperienceComposerResolution`](README.md#experiencecomposerresolution)

The resolution used by the Experience Composer.

##### sessionId

> **sessionId**: `string`

The session ID associated with the response.

##### status

> **status**: `"starting"` \| `"started"` \| `"stopped"` \| `"failed"`

The status of the response, which can be one of: "starting", "started", "stopped", "failed".

##### streamId

> **streamId**: `string`

The stream ID associated with the response.

##### updatedAt

> **updatedAt**: `number`

The timestamp when the response was last updated (milliseconds since the Unix epoch).

##### url

> **url**: `string`

The URL associated with the response.

#### Source

[video/lib/types/Response/ExperienceComposerResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/ExperienceComposerResponse.ts#L6)

***

### HLSConfig

> **HLSConfig**: `object`

Interface representing configuration options for HLS streaming.

#### Type declaration

##### dvr?

> `optional` **dvr**: `boolean`

Whether to enable DVR functionality (rewinding, pausing, and resuming) in players that support it.

##### lowLatency?

> `optional` **lowLatency**: `boolean`

Whether to enable low-latency mode for the HLS stream.

#### Source

[video/lib/types/BroadcastConfig.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/BroadcastConfig.ts#L7)

***

### HlsSettings

> **HlsSettings**: `object`

Represents HLS settings for a live streaming broadcast.

#### Type declaration

##### lowLatency?

> `optional` **lowLatency**: `boolean`

Whether to enable low-latency mode for the HLS stream.

#### Source

[video/lib/types/Response/BroadcastDetailsResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/BroadcastDetailsResponse.ts#L7)

***

### InitiateSIPCallRequest

> **InitiateSIPCallRequest**: [`SIPCallOptions`](README.md#sipcalloptions) & `object`

Represents the request to initiate a SIP call with additional session information.

#### Type declaration

##### sessionId

> **sessionId**: `string`

The session ID of the Vonage Video session to associate with the SIP call.

#### Source

[video/lib/types/Request/InitiateSIPCallRequest.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Request/InitiateSIPCallRequest.ts#L6)

***

### MultiArchiveResponse

> **MultiArchiveResponse**: `object`

Represents a response containing multiple archive items.

#### Type declaration

##### count

> **count**: `number`

The count of archive items in the response.

##### items

> **items**: [`SingleArchiveResponse`](README.md#singlearchiveresponse)[]

An array of SingleArchiveResponse objects representing individual archive items.

#### Source

[video/lib/types/Response/MultiArchiveResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/MultiArchiveResponse.ts#L6)

***

### MultiBroadcastResponse

> **MultiBroadcastResponse**: `object`

Represents a response containing multiple broadcast details items.

#### Type declaration

##### count

> **count**: `number`

The count of broadcast details items in the response.

##### items

> **items**: [`BroadcastDetailsResponse`](README.md#broadcastdetailsresponse)[]

An array of BroadcastDetailsResponse objects representing individual broadcast details items.

#### Source

[video/lib/types/Response/MultiBroadcastResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/MultiBroadcastResponse.ts#L6)

***

### MultiExperienceComposerResponse

> **MultiExperienceComposerResponse**: `object`

Represents a response containing multiple ExperienceComposerResponse items.

#### Type declaration

##### count

> **count**: `number`

The count of ExperienceComposerResponse items in the response.

##### items

> **items**: [`ExperienceComposerResponse`](README.md#experiencecomposerresponse)[]

An array of ExperienceComposerResponse objects representing individual items.

#### Source

[video/lib/types/Response/MultiExperienceComposerResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/MultiExperienceComposerResponse.ts#L6)

***

### MultiStreamLayoutResponse

> **MultiStreamLayoutResponse**: `object`

Represents a response containing multiple SingleStreamLayoutResponse items.

#### Type declaration

##### count

> **count**: `number`

The count of SingleStreamLayoutResponse items in the response.

##### items

> **items**: [`SingleStreamLayoutResponse`](README.md#singlestreamlayoutresponse)[]

An array of SingleStreamLayoutResponse objects representing individual items.

#### Source

[video/lib/types/Response/MultiStreamLayoutResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/MultiStreamLayoutResponse.ts#L6)

***

### ProjectDetailsResponse

> **ProjectDetailsResponse**: `object`

Represents the details of a project.

#### Type declaration

##### createdAt

> **createdAt**: `number`

The timestamp when the project was created, expressed in milliseconds since the Unix epoch.

##### environment

> **environment**: `string`

The environment of the project.

##### id

> **id**: `string`

The unique identifier of the project.

##### name

> **name**: `string`

The name of the project.

##### secret

> **secret**: `string`

The secret associated with the project.

##### status

> **status**: `string`

The status of the project.

#### Source

[video/lib/types/Response/ProjectDetailsResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/ProjectDetailsResponse.ts#L4)

***

### RTMPStream

> **RTMPStream**: `object`

Interface representing an RTMP stream configuration.

#### Type declaration

##### id?

> `optional` **id**: `string`

Optional unique identifier for the RTMP stream.

##### serverUrl

> **serverUrl**: `string`

The RTMP server URL to which the stream will be sent.

##### streamName

> **streamName**: `string`

The name of the stream on the RTMP server.

#### Source

[video/lib/types/RTMPStream.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/RTMPStream.ts#L4)

***

### SIPCallOptions

> **SIPCallOptions**: `object`

Interface representing options for initiating a SIP call.

#### Type declaration

##### sip

> **sip**: [`SIPCallSIPConfig`](README.md#sipcallsipconfig)

Configuration options for the SIP call.

##### token

> **token**: `string`

The authentication token for the SIP call.

#### Source

[video/lib/types/SIPCallOptions.ts:56](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/SIPCallOptions.ts#L56)

***

### SIPCallResponse

> **SIPCallResponse**: `object`

Represents the response for a SIP call initiation.

#### Type declaration

##### connectionId

> **connectionId**: `string`

The connection identifier associated with the SIP call.

##### id

> **id**: `string`

The unique identifier of the SIP call.

##### streamId

> **streamId**: `string`

The stream identifier associated with the SIP call.

#### Source

[video/lib/types/Response/SIPCallResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/SIPCallResponse.ts#L4)

***

### SIPCallSIPConfig

> **SIPCallSIPConfig**: `object`

Configuration options for a SIP call.

#### Type declaration

##### auth?

> `optional` **auth**: `object`

Authentication credentials for the SIP call.

##### auth.password

> **password**: `string`

The password for SIP authentication.

##### auth.username

> **username**: `string`

The username for SIP authentication.

##### from?

> `optional` **from**: `string`

The optional "from" field for the SIP call.

##### headers?

> `optional` **headers**: `object`

Custom headers to be included in the SIP call.

###### Index signature

 \[`key`: `string`\]: `string`

##### observeForceMute?

> `optional` **observeForceMute**: `boolean`

Indicates whether to observe and force mute for the SIP call.

##### secure?

> `optional` **secure**: `boolean`

Indicates whether the SIP call should be secure.

##### uri

> **uri**: `string`

The SIP URI to initiate the call.

##### video?

> `optional` **video**: `boolean`

Indicates whether video is enabled for the SIP call.

#### Source

[video/lib/types/SIPCallOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/SIPCallOptions.ts#L4)

***

### Session

> **Session**: `object`

Interface representing a session configuration.

#### Type declaration

##### archiveMode

> **archiveMode**: `string`

The archive mode for the session (e.g., "MANUAL" or "ALWAYS").

##### location

> **location**: `string`

The location of the session.

##### mediaMode

> **mediaMode**: `string`

The media mode for the session (e.g., "ROUTED" or "RELAYED").

##### sessionId

> **sessionId**: `string`

The unique identifier for the session.

#### Source

[video/lib/types/Session.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Session.ts#L4)

***

### Signal

> **Signal**: `object`

Represents a signal containing type and data properties.

#### Type declaration

##### data

> **data**: `string`

The data associated with the signal, which can be any string data related to the signal.

##### type

> **type**: `string`

The type of the signal, which can be a custom string identifying the signal type.

#### Source

[video/lib/types/Singal.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Singal.ts#L4)

***

### SingleArchiveResponse

> **SingleArchiveResponse**: `object`

Represents the details of a single archive.

#### Type declaration

##### createdAt

> **createdAt**: `number`

The timestamp when the archive was created, expressed in milliseconds since the Unix epoch.

##### duration

> **duration**: `number`

The duration of the archive in seconds.

##### hasAudio

> **hasAudio**: `boolean`

Indicates whether the archive has audio.

##### hasVideo

> **hasVideo**: `boolean`

Indicates whether the archive has video.

##### id

> **id**: `string`

The unique identifier of the archive.

##### name

> **name**: `string`

The name of the archive.

##### outputMode

> **outputMode**: `string`

The output mode of the archive.

##### projectId

> **projectId**: `string`

The unique identifier of the project to which the archive belongs.

##### reason

> **reason**: `string`

The reason for the archive status.

##### resolution

> **resolution**: `string`

The resolution of the archive.

##### sessionId

> **sessionId**: `string`

The unique identifier of the session associated with the archive.

##### size

> **size**: `number`

The size of the archive in bytes.

##### status

> **status**: `string`

The status of the archive.

##### streamMode

> **streamMode**: `string`

The stream mode of the archive.

##### streams?

> `optional` **streams**: `string`[]

An array of stream identifiers associated with the archive.

##### url?

> `optional` **url**: `string`

The URL of the archive.

#### Source

[video/lib/types/Response/SingleArchiveResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/SingleArchiveResponse.ts#L4)

***

### SingleStreamLayoutResponse

> **SingleStreamLayoutResponse**: `object`

Represents the details of a single stream layout.

#### Type declaration

##### id

> **id**: `string`

The unique identifier of the stream layout.

##### layoutClassList

> **layoutClassList**: `string`[]

An array of CSS class names associated with the layout.

##### name

> **name**: `string`

The name of the stream layout.

##### videoType

> **videoType**: `string`

The type of video associated with the stream layout.

#### Source

[video/lib/types/Response/SingleStreamLayoutResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/SingleStreamLayoutResponse.ts#L4)

***

### StreamClassList

> **StreamClassList**: `object`

Represents a stream with associated layout class list.

#### Type declaration

##### id

> **id**: `string`

The ID of the stream.

##### layoutClassList

> **layoutClassList**: `string`[]

An array of layout class names associated with the stream.

#### Source

[video/lib/types/StreamClassList.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/StreamClassList.ts#L4)

***

### VideoClassParameters

> **VideoClassParameters**: [`AuthParams`](../Vonage%20Auth/README.md#authparams) & [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions) & `object`

Parameters required to initialize the Video class.

#### Type declaration

##### applicationId

> **applicationId**: `string`

The unique identifier for the application.

##### auth?

> `optional` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

Optional authentication interface to use for custom authentication.

##### privateKey

> **privateKey**: `string`

The private key used for authentication.

#### Source

[video/lib/parameters/VideoClassParameters.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/parameters/VideoClassParameters.ts#L8)

***

### VideoResponse\<T\>

> **VideoResponse**\<`T`\>: [`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>

Represents a video response that wraps a Vetch response.

#### Type parameters

• **T**

#### Source

[video/lib/types/VideoResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/VideoResponse.ts#L6)

***

### WebSocketConfig

> **WebSocketConfig**: `object`

Configuration options for establishing a WebSocket connection.

#### Type declaration

##### audioRate?

> `optional` **audioRate**: [`AudioRate`](README.md#audiorate)

The audio rate to be used for the WebSocket connection.

##### headers?

> `optional` **headers**: `object`

Optional headers to include in the WebSocket request.

###### Index signature

 \[`key`: `string`\]: `string`

##### streams?

> `optional` **streams**: `string`[]

An array of stream IDs to associate with the WebSocket connection.

##### uri

> **uri**: `string`

The URI to connect to the WebSocket server.

#### Source

[video/lib/types/WebSocketConfig.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/WebSocketConfig.ts#L6)

***

### WebSocketConnectResponse

> **WebSocketConnectResponse**: `object`

Represents the response for a WebSocket connection.

#### Type declaration

##### connectionId

> **connectionId**: `string`

The connection identifier associated with the WebSocket connection.

##### id

> **id**: `string`

The unique identifier of the WebSocket connection.

#### Source

[video/lib/types/Response/WebSocketConnectResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/c26d5c333e8057697a03c5fb06fe31f3c5a566e8/packages/video/lib/types/Response/WebSocketConnectResponse.ts#L4)
