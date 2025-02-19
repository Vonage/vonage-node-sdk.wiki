[**Vonage Video**](index.md)

***

[Documentation](./HOME) / Vonage Video

# Vonage Video

## Enumerations

### ArchiveMode

Defined in: [video/lib/types/ArchiveMode.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ArchiveMode.ts#L4)

Enum representing different archive modes.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="always"></a> `ALWAYS` | `"always"` | Archive mode set to 'always', where archives are continuously recorded. | [video/lib/types/ArchiveMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ArchiveMode.ts#L13) |
| <a id="manual"></a> `MANUAL` | `"manual"` | Archive mode set to 'manual', where archives are started and stopped manually. | [video/lib/types/ArchiveMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ArchiveMode.ts#L8) |

***

### ArchiveOutputMode

Defined in: [video/lib/enums/ArchiveOutputMode.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/ArchiveOutputMode.ts#L4)

Enum representing different output modes for video archives.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="composed"></a> `COMPOSED` | `"composed"` | Represents the composed output mode where all streams are mixed into one. | [video/lib/enums/ArchiveOutputMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/ArchiveOutputMode.ts#L8) |
| <a id="individual"></a> `INDIVIDUAL` | `"individual"` | Represents the individual output mode where each stream is recorded separately. | [video/lib/enums/ArchiveOutputMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/ArchiveOutputMode.ts#L13) |

***

### AudioRate

Defined in: [video/lib/enums/AudioRate.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/AudioRate.ts#L4)

Enum representing different audio sample rates.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="16khz"></a> `16KHZ` | `16000` | Represents an audio sample rate of 16 kHz. | [video/lib/enums/AudioRate.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/AudioRate.ts#L8) |
| <a id="8khz"></a> `8KHZ` | `8000` | Represents an audio sample rate of 8 kHz. | [video/lib/enums/AudioRate.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/AudioRate.ts#L13) |

***

### CaptionStatus

Defined in: [video/lib/enums/CaptionStatus.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/CaptionStatus.ts#L4)

Enum representing different captioning status.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="failed"></a> `FAILED` | `"failed"` | Indicates that captioning has failed. | [video/lib/enums/CaptionStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/CaptionStatus.ts#L23) |
| <a id="paused"></a> `PAUSED` | `"paused"` | Indicates that captioning has been paused. | [video/lib/enums/CaptionStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/CaptionStatus.ts#L18) |
| <a id="started"></a> `STARTED` | `"started"` | Indicates that captioning has started. | [video/lib/enums/CaptionStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/CaptionStatus.ts#L8) |
| <a id="stopped"></a> `STOPPED` | `"stopped"` | Indicates that captioning has stopped. | [video/lib/enums/CaptionStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/CaptionStatus.ts#L13) |

***

### ExperienceComposerResolution

Defined in: [video/lib/enums/ExperienceComposerResolution.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/ExperienceComposerResolution.ts#L6)

Enum representing different resolutions for an experience composer.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="hd_landscape"></a> `HD_LANDSCAPE` | `"1280x720"` | High definition landscape resolution. | [video/lib/enums/ExperienceComposerResolution.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/ExperienceComposerResolution.ts#L20) |
| <a id="hd_portrait"></a> `HD_PORTRAIT` | `"720x1280"` | High definition portrait resolution. | [video/lib/enums/ExperienceComposerResolution.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/ExperienceComposerResolution.ts#L25) |
| <a id="sd_landscape"></a> `SD_LANDSCAPE` | `"640x480"` | Standard definition landscape resolution. | [video/lib/enums/ExperienceComposerResolution.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/ExperienceComposerResolution.ts#L10) |
| <a id="sd_portrait"></a> `SD_PORTRAIT` | `"480x640"` | Standard definition portrait resolution. | [video/lib/enums/ExperienceComposerResolution.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/ExperienceComposerResolution.ts#L15) |

***

### LayoutType

Defined in: [video/lib/enums/LayoutType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/LayoutType.ts#L4)

Enum representing different layout types for live streaming broadcasts.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="best_fit"></a> `BEST_FIT` | `"bestFit"` | Automatically determine the best fit layout. | [video/lib/enums/LayoutType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/LayoutType.ts#L8) |
| <a id="custom"></a> `CUSTOM` | `"custom"` | Use a custom layout for the broadcast. | [video/lib/enums/LayoutType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/LayoutType.ts#L13) |
| <a id="horizontal_presentation"></a> `HORIZONTAL_PRESENTATION` | `"horizontalPresentation"` | Horizontal presentation layout. | [video/lib/enums/LayoutType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/LayoutType.ts#L18) |
| <a id="pip"></a> `PIP` | `"pip"` | Picture-in-picture (PIP) layout. | [video/lib/enums/LayoutType.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/LayoutType.ts#L23) |
| <a id="vertical_presentation"></a> `VERTICAL_PRESENTATION` | `"verticalPresentation"` | Vertical presentation layout. | [video/lib/enums/LayoutType.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/LayoutType.ts#L28) |

***

### MediaMode

Defined in: [video/lib/enums/MediaMode.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/MediaMode.ts#L4)

Enum representing media modes for a session.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="relayed"></a> `RELAYED` | `"enabled"` | Relayed mode where media is enabled. | [video/lib/enums/MediaMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/MediaMode.ts#L13) |
| <a id="routed"></a> `ROUTED` | `"disabled"` | Routed mode where media is disabled. | [video/lib/enums/MediaMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/MediaMode.ts#L8) |

***

### Resolution

Defined in: [video/lib/enums/Resolution.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/Resolution.ts#L4)

Enum representing different video resolutions for live streaming broadcasts.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="fhd_landscape"></a> `FHD_LANDSCAPE` | `"1920x1080"` | Full HD landscape resolution (1920x1080 pixels). | [video/lib/enums/Resolution.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/Resolution.ts#L8) |
| <a id="fhd_portrait"></a> `FHD_PORTRAIT` | `"1080x1920"` | Full HD portrait resolution (1080x1920 pixels). | [video/lib/enums/Resolution.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/Resolution.ts#L13) |
| <a id="hd_landscape-1"></a> `HD_LANDSCAPE` | `"1280x720"` | HD landscape resolution (1280x720 pixels). | [video/lib/enums/Resolution.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/Resolution.ts#L18) |
| <a id="hd_portrait-1"></a> `HD_PORTRAIT` | `"720x1280"` | HD portrait resolution (720x1280 pixels). | [video/lib/enums/Resolution.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/Resolution.ts#L23) |
| <a id="sd_landscape-1"></a> `SD_LANDSCAPE` | `"640x480"` | Standard definition landscape resolution (640x480 pixels). | [video/lib/enums/Resolution.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/Resolution.ts#L28) |
| <a id="sd_portrait-1"></a> `SD_PORTRAIT` | `"480x640"` | Standard definition portrait resolution (480x640 pixels). | [video/lib/enums/Resolution.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/Resolution.ts#L33) |

***

### StreamMode

Defined in: [video/lib/enums/StreamMode.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/StreamMode.ts#L4)

Enum representing different stream modes for live streaming broadcasts.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="auto"></a> `AUTO` | `"auto"` | Streams are selected automatically based on session rules. | [video/lib/enums/StreamMode.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/StreamMode.ts#L8) |
| <a id="manual-1"></a> `MANUAL` | `"manual"` | Streams are manually selected for inclusion in the broadcast. | [video/lib/enums/StreamMode.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/enums/StreamMode.ts#L13) |

## Classes

### Video

Defined in: [video/lib/video.ts:84](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L84)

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

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Video()

```ts
new Video(credentials, options?): Video
```

Defined in: server-client/dist/lib/client.d.ts:35

Creates a new instance of the Client.

###### Parameters

###### credentials

The authentication credentials or an authentication instance.

[`AuthParams`](./Vonage%20Auth/globals.md#authparams) | [`AuthInterface`](../Vonage%20Auth#authinterface)

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`Video`](./Vonage-Video.md)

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

Defined in: [video/lib/video.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L85)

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

##### addArchiveStream()

```ts
addArchiveStream(
   archiveId, 
   streamId, 
   audio?, 
video?): Promise<void>
```

Defined in: [video/lib/video.ts:102](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L102)

Adds a stream to an existing archive, allowing you to include additional streams in the archive recording.

###### Parameters

###### archiveId

`string`

The ID of the archive to which you want to add a stream.

###### streamId

`string`

The ID of the stream you want to add to the archive.

###### audio?

`boolean` = `true`

Whether to include audio from the added stream (default: true).

###### video?

`boolean` = `true`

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

##### addStreamToBroadcast()

```ts
addStreamToBroadcast(broadcastId, streamId): Promise<void>
```

Defined in: [video/lib/video.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L133)

Adds a stream to an existing broadcast, allowing you to include additional streams in the live broadcast.

###### Parameters

###### broadcastId

`string`

The ID of the broadcast to which you want to add a stream.

###### streamId

`string`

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

##### connectToWebsocket()

```ts
connectToWebsocket(
   sessionId, 
   clientToken, 
config): Promise<WebSocketConnectResponse>
```

Defined in: [video/lib/video.ts:162](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L162)

Connects to a WebSocket for a specified session using the provided client token and WebSocket configuration.

###### Parameters

###### sessionId

`string`

The ID of the session to which you want to connect via WebSocket.

###### clientToken

`string`

The client token generated for authentication.

###### config

[`WebSocketConfig`](./Vonage-Video.md)

The WebSocket configuration specifying the URI and optional parameters.

###### Returns

`Promise`\<[`WebSocketConnectResponse`](./Vonage-Video.md)\>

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

##### createSession()

```ts
createSession(sessionOptions?): Promise<Session>
```

Defined in: [video/lib/video.ts:228](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L228)

Creates a new session with the specified options.

###### Parameters

###### sessionOptions?

Optional session configuration options.

###### archiveMode?

[`ArchiveMode`](./Vonage-Video.md)

The archive mode for the session.

###### location?

`string`

The location for the session.

###### mediaMode?

[`MediaMode`](./Vonage-Video.md)

The media mode for the session.

###### Returns

`Promise`\<[`Session`](./Vonage-Video.md)\>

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

##### deleteArchive()

```ts
deleteArchive(archiveId): Promise<void>
```

Defined in: [video/lib/video.ts:264](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L264)

Deletes an archive with the specified archive ID.

###### Parameters

###### archiveId

`string`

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

##### disableCaptions()

```ts
disableCaptions(captionId): Promise<void>
```

Defined in: [video/lib/video.ts:282](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L282)

Disables captions for a specific caption ID.

###### Parameters

###### captionId

`string`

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

##### disableForceMute()

```ts
disableForceMute(sessionId, excludedStreamIds): Promise<ProjectDetailsResponse>
```

Defined in: [video/lib/video.ts:302](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L302)

Disables force mute for a session, allowing audio for all streams.

###### Parameters

###### sessionId

`string`

The ID of the session for which to disable force mute.

###### excludedStreamIds

`string`[] = `[]`

An optional array of stream IDs to exclude from the force mute operation.

###### Returns

`Promise`\<[`ProjectDetailsResponse`](./Vonage-Video.md)\>

A promise that resolves when the force mute is successfully disabled for the session.

###### Throws

If an error occurs while disabling force mute or if the session with the given ID does not exist.

###### Example

```ts
const forceMute = await videoClient.disableForceMute(SESSION_ID);
console.log(forceMute.status);
```

##### disconnectClient()

```ts
disconnectClient(sessionId, connectionId): Promise<void>
```

Defined in: [video/lib/video.ts:322](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L322)

Disconnects a client from a session.

###### Parameters

###### sessionId

`string`

The ID of the session from which to disconnect the client.

###### connectionId

`string`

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

##### disconnectWebsocket()

```ts
disconnectWebsocket(callId): Promise<void>
```

Defined in: [video/lib/video.ts:343](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L343)

Disconnects a WebSocket connection associated with a call or session.

###### Parameters

###### callId

`string`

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

##### enableCaptions()

```ts
enableCaptions(
   sessionId, 
   clientToken, 
captionOptions?): Promise<EnableCaptionResponse>
```

Defined in: [video/lib/video.ts:364](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L364)

Enables captions for a session using the specified client token and caption options.

###### Parameters

###### sessionId

`string`

The ID of the session to enable captions for.

###### clientToken

`string`

The client token associated with the session, used for authentication.

###### captionOptions?

[`CaptionOptions`](./Vonage-Video.md) = `{}`

Optional caption options to configure caption behavior.

###### Returns

`Promise`\<[`EnableCaptionResponse`](./Vonage-Video.md)\>

A promise that resolves with an `EnableCaptionResponse` containing information about the enabled captions.

###### Throws

If an error occurs while enabling captions or if the session with the given ID does not exist.

###### Example

```ts
const result = await videoClient.enableCaptions(SESSION_ID, CLIENT_TOKEN);
console.log(result.captionId);
```

##### forceMuteAll()

```ts
forceMuteAll(sessionId, excludedStreamIds?): Promise<ProjectDetailsResponse>
```

Defined in: [video/lib/video.ts:395](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L395)

Forces muting of all streams in a session, except those specified in the `excludedStreamIds` array.

###### Parameters

###### sessionId

`string`

The ID of the session in which to force mute streams.

###### excludedStreamIds?

`string`[] = `[]`

An optional array of stream IDs to exclude from muting.

###### Returns

`Promise`\<[`ProjectDetailsResponse`](./Vonage-Video.md)\>

A promise that resolves with a `ProjectDetailsResponse` containing updated session details after muting.

###### Throws

If an error occurs while muting the streams or if the session with the given ID does not exist.

###### Example

```ts
const forceMute = await videoClient.forceMuteAll(SESSION_ID);
console.log(forceMute.status);
```

##### generateClientToken()

```ts
generateClientToken(sessionId, tokenOptions?): string
```

Defined in: [video/lib/video.ts:415](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L415)

Generates a client token for connecting to a session with the specified options.

###### Parameters

###### sessionId

`string`

The ID of the session to generate the client token for.

###### tokenOptions?

[`ClientTokenOptions`](./Vonage-Video.md)

Optional token options including role, data, and expiration time.

###### Returns

`string`

A client token that can be used for authentication when connecting to a session.

###### Example

```ts
const token = videoClient.generateClientToken(SESSION_ID);
console.log(`The token is ${token}`);
```

##### getArchive()

```ts
getArchive(archiveId): Promise<SingleArchiveResponse>
```

Defined in: [video/lib/video.ts:464](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L464)

Retrieves information about a specific archive by its ID.

###### Parameters

###### archiveId

`string`

The ID of the archive to retrieve.

###### Returns

`Promise`\<[`SingleArchiveResponse`](./Vonage-Video.md)\>

A promise that resolves to the details of the requested archive.

###### Example

```ts
const archive = await videoClient.getArchive(ARCHIVE_ID);
console.log(archive.createdAt);
```

##### getBroadcast()

```ts
getBroadcast(broadcastId): Promise<BroadcastDetailsResponse>
```

Defined in: [video/lib/video.ts:482](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L482)

Retrieves information about a specific broadcast by its ID.

###### Parameters

###### broadcastId

`string`

The ID of the broadcast to retrieve.

###### Returns

`Promise`\<[`BroadcastDetailsResponse`](./Vonage-Video.md)\>

A promise that resolves to the details of the requested broadcast.

```ts
const broadcast = await videoClient.getBroadcast(BROADCAST_ID);
console.log(broadcast.createdAt);
```

##### getCaptionStatus()

```ts
getCaptionStatus(captionId): Promise<CaptionStatusResponse>
```

Defined in: [video/lib/video.ts:503](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L503)

Retrieves the status of a caption by its ID.

###### Parameters

###### captionId

`string`

The ID of the caption to retrieve the status for.

###### Returns

`Promise`\<[`CaptionStatusResponse`](./Vonage-Video.md)\>

A promise that resolves to the status of the requested caption.

###### Example

```ts
const captionStatus = await videoClient.getCaptionStatus(CAPTION_ID);
console.log(captionStatus.status);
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

##### getExperienceComposerRender()

```ts
getExperienceComposerRender(renderId): Promise<ExperienceComposerResponse>
```

Defined in: [video/lib/video.ts:524](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L524)

Retrieves the details of an Experience Composer render by its ID.

###### Parameters

###### renderId

`string`

The ID of the Experience Composer render to retrieve.

###### Returns

`Promise`\<[`ExperienceComposerResponse`](./Vonage-Video.md)\>

A promise that resolves to the details of the requested Experience Composer render.

###### Example

```ts
const render = await videoClient.getExperienceComposerRender(RENDER_ID);
console.log(render.createdAt);
```

##### getStreamInfo()

```ts
getStreamInfo(sessionId, streamId?): Promise<
  | SingleStreamLayoutResponse
| MultiStreamLayoutResponse>
```

Defined in: [video/lib/video.ts:553](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L553)

Retrieves information about one or more streams in a session.

###### Parameters

###### sessionId

`string`

The ID of the session to retrieve stream information from.

###### streamId?

`string`

Optional. The ID of a specific stream to retrieve information for.

###### Returns

`Promise`\<
  \| [`SingleStreamLayoutResponse`](./Vonage-Video.md)
  \| [`MultiStreamLayoutResponse`](./Vonage-Video.md)\>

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

##### intiateSIPCall()

```ts
intiateSIPCall(sessionId, options): Promise<SIPCallResponse>
```

Defined in: [video/lib/video.ts:611](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L611)

Initiates a SIP call within a session.

###### Parameters

###### sessionId

`string`

The ID of the session in which to initiate the SIP call.

###### options

[`SIPCallOptions`](./Vonage-Video.md)

The options for initiating the SIP call.

###### Returns

`Promise`\<[`SIPCallResponse`](./Vonage-Video.md)\>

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

##### listExperienceComposerRenders()

```ts
listExperienceComposerRenders(filter): Promise<MultiExperienceComposerResponse>
```

Defined in: [video/lib/video.ts:644](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L644)

Lists Experience Composer renders based on the specified filter criteria.

###### Parameters

###### filter

[`ExperienceComposerListFilter`](./Vonage-Video.md)

An optional filter to apply when listing Experience Composer renders.

###### Returns

`Promise`\<[`MultiExperienceComposerResponse`](./Vonage-Video.md)\>

A promise that resolves to a list of Experience Composer renders matching the filter criteria.

###### Example

```ts
const renders = await videoClient.listExperienceComposerRenders();
for (const render of renders.items) {
  console.log(render.id);
}
```

##### muteAllStreams()

```ts
protected muteAllStreams(
   sessionId, 
   active, 
excludedStreamIds): Promise<ProjectDetailsResponse>
```

Defined in: [video/lib/video.ts:668](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L668)

Mutes or unmutes all streams in a session, optionally excluding specific stream IDs from muting.

###### Parameters

###### sessionId

`string`

The ID of the session in which to mute or unmute streams.

###### active

`boolean`

`true` to mute all streams, `false` to unmute all streams.

###### excludedStreamIds

`string`[] = `[]`

An optional array of stream IDs to exclude from muting/unmuting.

###### Returns

`Promise`\<[`ProjectDetailsResponse`](./Vonage-Video.md)\>

A promise that resolves to the updated session details.

###### Example

```ts
const forceMute = await videoClient.muteAll(SESSION_ID);
console.log(forceMute.status);
```

##### muteStream()

```ts
muteStream(sessionId, streamId): Promise<ProjectDetailsResponse>
```

Defined in: [video/lib/video.ts:696](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L696)

Mutes or unmutes a specific stream in a session.

###### Parameters

###### sessionId

`string`

The ID of the session containing the stream.

###### streamId

`string`

The ID of the stream to mute or unmute.

###### Returns

`Promise`\<[`ProjectDetailsResponse`](./Vonage-Video.md)\>

A promise that resolves to the updated session details.

###### Example

```ts
const forceMute = await videoClient.muteStream(SESSION_ID, STREAM_ID);
console.log(forceMute.status);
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

##### playDTMF()

```ts
playDTMF(
   sessionId, 
   digits, 
connectionId?): Promise<void>
```

Defined in: [video/lib/video.ts:719](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L719)

Sends DTMF (Dual-Tone Multi-Frequency) tones to a specific session or connection.

###### Parameters

###### sessionId

`string`

The ID of the session to send DTMF tones to.

###### digits

`string`

The DTMF tones to play.

###### connectionId?

`string`

Optional. The ID of the connection within the session to send DTMF tones to.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the DTMF tones have been played.

###### Example

```ts
await videoClient.playDTMF(SESSION_ID, '1234');
```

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

##### removeArchiveStream()

```ts
removeArchiveStream(archiveId, streamId): Promise<void>
```

Defined in: [video/lib/video.ts:744](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L744)

Removes a stream from an archive.

###### Parameters

###### archiveId

`string`

The ID of the archive from which to remove the stream.

###### streamId

`string`

The ID of the stream to remove from the archive.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully removed from the archive.

###### Example

```ts
await videoClient.removeArchiveStream(ARCHIVE_ID, STREAM_ID);
```

##### removeStreamFromBroadcast()

```ts
removeStreamFromBroadcast(broadcastId, streamId): Promise<void>
```

Defined in: [video/lib/video.ts:766](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L766)

Removes a stream from a broadcast.

###### Parameters

###### broadcastId

`string`

The ID of the broadcast from which to remove the stream.

###### streamId

`string`

The ID of the stream to remove from the broadcast.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the stream has been successfully removed from the broadcast.

###### Example

```ts
await videoClient.removeStreamFromBroadcast(BROADCAST_ID, STREAM_ID);
```

##### searchArchives()

```ts
searchArchives(filter?): Promise<MultiArchiveResponse>
```

Defined in: [video/lib/video.ts:798](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L798)

Searches for archives based on the specified filter criteria.

###### Parameters

###### filter?

[`ArchiveSearchFilter`](./Vonage-Video.md)

Optional filter criteria to narrow down the search.

###### Returns

`Promise`\<[`MultiArchiveResponse`](./Vonage-Video.md)\>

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

##### searchBroadcasts()

```ts
searchBroadcasts(filter?): Promise<MultiBroadcastResponse>
```

Defined in: [video/lib/video.ts:833](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L833)

Searches for broadcasts based on the specified filter criteria.

###### Parameters

###### filter?

[`BroadcastSearchFilter`](./Vonage-Video.md)

Optional filter criteria to narrow down the search.

###### Returns

`Promise`\<[`MultiBroadcastResponse`](./Vonage-Video.md)\>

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

##### sendSignal()

```ts
sendSignal(
   signal, 
   sessionId, 
connectionId?): Promise<void>
```

Defined in: [video/lib/video.ts:861](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L861)

Sends a signal to a session or a specific connection within a session.

###### Parameters

###### signal

[`Signal`](./Vonage-Video.md)

The signal to send, including a type and data.

###### sessionId

`string`

The ID of the session to which the signal will be sent.

###### connectionId?

`string`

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

##### setStreamClassLists()

```ts
setStreamClassLists(sessionId, settings): Promise<void>
```

Defined in: [video/lib/video.ts:895](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L895)

Sets the stream class lists for one or more streams within a session.

###### Parameters

###### sessionId

`string`

The ID of the session for which stream class lists will be set.

###### settings

[`StreamClassList`](./Vonage-Video.md)[]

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

##### startArchive()

```ts
startArchive(sessionId, options?): Promise<SingleArchiveResponse>
```

Defined in: [video/lib/video.ts:918](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L918)

Starts an archive for a given session with optional configuration.

###### Parameters

###### sessionId

`string`

The ID of the session to archive.

###### options?

[`ArchiveOptions`](./Vonage-Video.md)

Optional configuration for the archive, such as audio/video settings, layout, and more.

###### Returns

`Promise`\<[`SingleArchiveResponse`](./Vonage-Video.md)\>

A promise that resolves with information about the started archive.

###### Example

```ts
const archive = await videoClient.startArchive(SESSION_ID);
console.log(archive.id);
```

##### startBroadcast()

```ts
startBroadcast(sessionId, config): Promise<BroadcastDetailsResponse>
```

Defined in: [video/lib/video.ts:955](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L955)

Starts a broadcast for a given session with the specified configuration.

###### Parameters

###### sessionId

`string`

The ID of the session to start broadcasting.

###### config

[`BroadcastConfig`](./Vonage-Video.md)

Configuration for the broadcast, including stream settings, layout, and more.

###### Returns

`Promise`\<[`BroadcastDetailsResponse`](./Vonage-Video.md)\>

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

##### startExperienceComposerRender()

```ts
startExperienceComposerRender(
   sessionId, 
   token, 
config): Promise<ExperienceComposerResponse>
```

Defined in: [video/lib/video.ts:986](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L986)

Starts rendering an experience composer with the provided configuration.

###### Parameters

###### sessionId

`string`

The ID of the session associated with the experience composer.

###### token

`string`

The client token for authentication.

###### config

[`ExperienceComposerOptions`](./Vonage-Video.md)

Configuration options for the experience composer rendering.

###### Returns

`Promise`\<[`ExperienceComposerResponse`](./Vonage-Video.md)\>

A promise that resolves with information about the started experience composer rendering.

###### Example

```ts

const render = await videoClient.startExperienceComposerRender(
  SESSION_ID,
  token,
)

console.log(render.id);
```

##### stopArchive()

```ts
stopArchive(archiveId): Promise<SingleArchiveResponse>
```

Defined in: [video/lib/video.ts:1012](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L1012)

Stops an archive with the given archive ID.

###### Parameters

###### archiveId

`string`

The ID of the archive to stop.

###### Returns

`Promise`\<[`SingleArchiveResponse`](./Vonage-Video.md)\>

A promise that resolves with information about the stopped archive.

###### Example

```ts
const archive = await videoClient.stopArchive(ARCHIVE_ID);

console.log(archive.status);
```

##### stopBroadcast()

```ts
stopBroadcast(broadcastId): Promise<BroadcastDetailsResponse>
```

Defined in: [video/lib/video.ts:1031](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L1031)

Stops a broadcast with the given broadcast ID.

###### Parameters

###### broadcastId

`string`

The ID of the broadcast to stop.

###### Returns

`Promise`\<[`BroadcastDetailsResponse`](./Vonage-Video.md)\>

A promise that resolves with information about the stopped broadcast.

###### Example

```ts
const broadcast = await videoClient.stopBroadcast(BROADCAST_ID);
console.log(broadcast.status);
```

##### stopExperienceComposerRender()

```ts
stopExperienceComposerRender(renderId): Promise<void>
```

Defined in: [video/lib/video.ts:1051](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L1051)

Stops an Experience Composer render with the given render ID.

###### Parameters

###### renderId

`string`

The ID of the Experience Composer render to stop.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the render is successfully stopped.

###### Example

```ts
await videoClient.stopExperienceComposerRender(RENDER_ID);
```

##### updateArchiveLayout()

```ts
updateArchiveLayout(archiveId, layout): Promise<void>
```

Defined in: [video/lib/video.ts:1069](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L1069)

Updates the layout of an archive with the given archive ID.

###### Parameters

###### archiveId

`string`

The ID of the archive to update the layout for.

###### layout

[`ArchiveLayout`](./Vonage-Video.md)

The new layout configuration to set for the archive.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the layout is successfully updated.

###### Example

```ts
await videoClient.updateArchiveLayout(
```

##### updateBroadcast()

```ts
updateBroadcast(config): Promise<void>
```

Defined in: [video/lib/video.ts:1094](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/video.ts#L1094)

Updates the configuration of a broadcast with the given broadcast ID.

###### Parameters

###### config

[`BroadcastUpdateConfig`](./Vonage-Video.md)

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

## Type Aliases

### ArchiveLayout

```ts
type ArchiveLayout = object;
```

Defined in: [video/lib/types/ArchiveLayout.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ArchiveLayout.ts#L6)

Represents the layout configuration for an archive.

#### Type declaration

##### screenshareType?

```ts
optional screenshareType: string;
```

Optional: The screenshare layout type to use when there is a screen-sharing
stream in the archive (only applicable if type is 'bestFit' and
screenshareType is set).

##### stylesheet?

```ts
optional stylesheet: string;
```

Optional: The stylesheet used for custom layout (only applicable if type is 'custom').

##### type

```ts
type: LayoutType;
```

The type of layout to be used for the archive.

***

### ArchiveOptions

```ts
type ArchiveOptions = object;
```

Defined in: [video/lib/types/ArchiveOptions.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ArchiveOptions.ts#L7)

Interface representing options for creating an archive.

#### Type declaration

##### hasAudio?

```ts
optional hasAudio: boolean;
```

Flag indicating whether audio should be included in the archive.

##### hasVideo?

```ts
optional hasVideo: boolean;
```

Flag indicating whether video should be included in the archive.

##### layout?

```ts
optional layout: ArchiveLayout;
```

Layout configuration for the archive.

##### maxBitrate?

```ts
optional maxBitrate: number;
```

The maximum video bitrate for the archive, in bits per second

##### name?

```ts
optional name: string;
```

Name of the archive.

##### outputMode?

```ts
optional outputMode: ArchiveOutputMode;
```

Output mode for the archive.

##### resolution?

```ts
optional resolution: Resolution;
```

Resolution for the archive.

##### streamMode?

```ts
optional streamMode: StreamMode;
```

Stream mode for the archive.

***

### ArchiveSearchFilter

```ts
type ArchiveSearchFilter = object;
```

Defined in: [video/lib/types/ArchiveSearchFilter.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ArchiveSearchFilter.ts#L4)

Interface representing filters for searching archives.

#### Type declaration

##### count?

```ts
optional count: number;
```

The number of archives to retrieve starting at the offset. Default is 50, with a maximum of 1000.

##### offset?

```ts
optional offset: number;
```

The start offset in the list of existing archives.

##### sessionId?

```ts
optional sessionId: string;
```

Retrieve archives for a specific session ID.

***

### BroadcastConfig

```ts
type BroadcastConfig = object;
```

Defined in: [video/lib/types/BroadcastConfig.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/BroadcastConfig.ts#L37)

Interface representing configuration options for a live streaming broadcast.

#### Type declaration

##### hasAudio?

```ts
optional hasAudio: boolean;
```

Whether the broadcast has audio.

##### hasVideo?

```ts
optional hasVideo: boolean;
```

Whether the broadcast has video.

##### layout?

```ts
optional layout: LayoutType;
```

The layout type for the broadcast.

##### maxBitrate?

```ts
optional maxBitrate: number;
```

The maximum bitrate for the stream.

##### maxDuration?

```ts
optional maxDuration: number;
```

The maximum duration for the broadcast, in seconds. The broadcast will
automatically stop when the maximum duration is reached.

##### multiBroadcastTag?

```ts
optional multiBroadcastTag: string;
```

The unique tag for simultaneous broadcasts (if one was set).

##### outputs

```ts
outputs: BroadcastOutputs;
```

Configuration options for different types of broadcast streams (HLS and RTMP).

##### resolution?

```ts
optional resolution: Resolution;
```

The resolution of the broadcast.

##### streamMode?

```ts
optional streamMode: StreamMode;
```

The stream mode for the broadcast.

***

### BroadcastDetailsResponse

```ts
type BroadcastDetailsResponse = object;
```

Defined in: [video/lib/types/Response/BroadcastDetailsResponse.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/BroadcastDetailsResponse.ts#L17)

Represents the response containing details about a live streaming broadcast.

#### Type declaration

##### applicationId

```ts
applicationId: string;
```

The Vonage Application UUID.

##### broadcastUrls

```ts
broadcastUrls: object;
```

An object containing details about the HLS and RTMP broadcasts.

###### broadcastUrls.hls?

```ts
optional broadcastUrls.hls: string;
```

The URL for the HLS broadcast.

###### broadcastUrls.rtmp

```ts
broadcastUrls.rtmp: RTMPStream[];
```

An array of RTMP streams.

##### createdAt

```ts
createdAt: number;
```

The time the broadcast started, expressed in milliseconds since the Unix epoch (January 1, 1970, 00:00:00 UTC).

##### hasAudio

```ts
hasAudio: boolean;
```

Indicates whether the broadcast has audio.

##### hasVideo

```ts
hasVideo: boolean;
```

Indicates whether the broadcast has video.

##### id

```ts
id: string;
```

The unique ID for the broadcast.

##### maxBitrate?

```ts
optional maxBitrate: number;
```

The maximum bitrate for the stream.

##### maxDuration?

```ts
optional maxDuration: number;
```

The maximum duration for the broadcast (if one was set), in seconds.

##### multiBroadcasTag?

```ts
optional multiBroadcasTag: string;
```

The unique tag for simultaneous broadcasts (if one was set).

##### resolution?

```ts
optional resolution: Resolution;
```

The resolution of the broadcast, if set.

##### sessionId

```ts
sessionId: string;
```

The Vonage Video session ID associated with the broadcast.

##### settings?

```ts
optional settings: object;
```

An object containing settings for HLS.

###### settings.hls?

```ts
optional settings.hls: HlsSettings;
```

HLS settings.

##### streamMode

```ts
streamMode: StreamMode;
```

The stream mode for the broadcast.

##### updatedAt

```ts
updatedAt: number;
```

The timestamp when the broadcast was last updated, expressed in milliseconds since the Unix epoch.

***

### BroadcastOutputs

```ts
type BroadcastOutputs = object;
```

Defined in: [video/lib/types/BroadcastConfig.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/BroadcastConfig.ts#L22)

Interface representing configuration options for different types of broadcast streams (HLS and RTMP).

#### Type declaration

##### hls?

```ts
optional hls: HLSConfig;
```

Configuration options for HLS streaming.

##### rtmp

```ts
rtmp: RTMPStream[];
```

Configuration options for RTMP streaming.

***

### BroadcastSearchFilter

```ts
type BroadcastSearchFilter = object;
```

Defined in: [video/lib/types/BroadcastSearchFilter.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/BroadcastSearchFilter.ts#L4)

Interface representing a filter for searching broadcasts.

#### Type declaration

##### count?

```ts
optional count: number;
```

The maximum number of items to return.

##### offset?

```ts
optional offset: number;
```

The offset for paginating the results.

##### sessionId?

```ts
optional sessionId: string;
```

The session ID to filter broadcasts by.

***

### BroadcastUpdateConfig

```ts
type BroadcastUpdateConfig = object;
```

Defined in: [video/lib/types/BroadcastUpdateConfig.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/BroadcastUpdateConfig.ts#L4)

Interface representing the configuration for updating a broadcast.

#### Type declaration

##### addStream?

```ts
optional addStream: string;
```

The ID of a stream to add to the broadcast.

##### broadcastId

```ts
broadcastId: string;
```

The ID of the broadcast to update.

##### hasAudio?

```ts
optional hasAudio: boolean;
```

Whether to include audio in the broadcast.

##### hasVideo?

```ts
optional hasVideo: boolean;
```

Whether to include video in the broadcast.

##### removeStream?

```ts
optional removeStream: string;
```

The ID of a stream to remove from the broadcast.

***

### CaptionOptions

```ts
type CaptionOptions = object;
```

Defined in: [video/lib/types/CaptionOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/CaptionOptions.ts#L4)

Interface representing options for captions.

#### Type declaration

##### languageCode?

```ts
optional languageCode: "en-us";
```

The language code for captions (e.g., "en-us").

##### maxDuration?

```ts
optional maxDuration: number;
```

The maximum duration for captions.

##### partialCaptions?

```ts
optional partialCaptions: "true" | "false";
```

Whether to generate partial captions.

##### statusCallbackUrl?

```ts
optional statusCallbackUrl: string;
```

The URL for the status callback of captions.

***

### CaptionStatusResponse

```ts
type CaptionStatusResponse = object;
```

Defined in: [video/lib/types/Response/CaptionStatusResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/CaptionStatusResponse.ts#L6)

Represents a response containing the status of captions for a live streaming broadcast.

#### Type declaration

##### applicationId

```ts
applicationId: string;
```

The Vonage Application UUID.

##### captionId

```ts
captionId: string;
```

The unique ID for the caption.

##### createdAt

```ts
createdAt: number;
```

The time when the caption was created, expressed in milliseconds since the
Unix epoch (January 1, 1970, 00:00:00 UTC).

##### duration

```ts
duration: number;
```

The duration of the caption, in seconds.

##### languageCode

```ts
languageCode: "en-us";
```

The language code of the captions (e.g., "en-us" for English, US).

##### provider

```ts
provider: "aws-transcribe";
```

The caption provider (e.g., "aws-transcribe").

##### reason?

```ts
optional reason: string;
```

An optional reason for the caption status.

##### sessionId

```ts
sessionId: string;
```

The Vonage Video session ID associated with the broadcast.

##### status

```ts
status: CaptionStatus;
```

The status of the captions.

##### updatedAt

```ts
updatedAt: number;
```

The timestamp when the caption was last updated, expressed in milliseconds since the Unix epoch.

***

### ClientTokenClaims

```ts
type ClientTokenClaims = object;
```

Defined in: [video/lib/types/ClientTokenClaims.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ClientTokenClaims.ts#L4)

Interface representing claims for a client token.

#### Type declaration

##### acl

```ts
acl: object;
```

Access control list (ACL) for paths.

###### acl.paths

```ts
acl.paths: object;
```

Paths and associated objects in the ACL.

###### Index Signature

```ts
[key: string]: object
```

##### connection\_data?

```ts
optional connection_data: string;
```

Connection data associated with the token (optional).

##### data?

```ts
optional data: string;
```

Additional data for the token (optional).

##### exp?

```ts
optional exp: number;
```

The expiration time of the token (optional).

##### initial\_layout\_class\_list

```ts
initial_layout_class_list: string;
```

The initial layout class list.

##### role

```ts
role: string;
```

The role of the token.

##### scope

```ts
scope: string;
```

The scope of the token.

##### session\_id

```ts
session_id: string;
```

The session ID associated with the token.

##### sub

```ts
sub: string;
```

The subject of the token.

***

### ClientTokenOptions

```ts
type ClientTokenOptions = object;
```

Defined in: [video/lib/types/ClientTokenOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ClientTokenOptions.ts#L4)

Interface representing options for generating a client token.

#### Type declaration

##### data?

```ts
optional data: string;
```

Additional data for the client token (optional).

##### expireTime?

```ts
optional expireTime: number;
```

The expiration time of the client token in seconds (optional).

##### initialLayoutClassList?

```ts
optional initialLayoutClassList: string[];
```

An array of initial layout class list for the client token (optional).

##### role?

```ts
optional role: string;
```

The role associated with the client token (optional).

***

### CreateSessionResponse

```ts
type CreateSessionResponse = object;
```

Defined in: [video/lib/types/Response/CreateSessionResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/CreateSessionResponse.ts#L4)

Represents a response containing the details of a created session.

#### Type declaration

##### create\_dt

```ts
create_dt: string;
```

The creation date and time of the session in string format.

##### media\_server\_url

```ts
media_server_url: string;
```

The URL of the media server associated with the session.

##### project\_id

```ts
project_id: string;
```

The project ID associated with the session.

##### session\_id

```ts
session_id: string;
```

The unique session ID.

***

### EnableCaptionResponse

```ts
type EnableCaptionResponse = object;
```

Defined in: [video/lib/types/Response/EnableCaptionResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/EnableCaptionResponse.ts#L4)

Represents a response indicating the ID of the enabled caption.

#### Type declaration

##### captionsId

```ts
captionsId: string;
```

The unique ID of the enabled caption.

***

### ExperienceComposerListFilter

```ts
type ExperienceComposerListFilter = object;
```

Defined in: [video/lib/types/ExperienceComposerListFilter.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ExperienceComposerListFilter.ts#L4)

Interface representing filters for listing Experience Composer items.

#### Type declaration

##### count?

```ts
optional count: number;
```

The maximum number of items to retrieve (optional).

##### offset?

```ts
optional offset: number;
```

The offset for paginating through the list (optional).

***

### ExperienceComposerOptions

```ts
type ExperienceComposerOptions = object;
```

Defined in: [video/lib/types/ExperienceComposerOptions.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/ExperienceComposerOptions.ts#L6)

Interface representing options for creating an Experience Composer.

#### Type declaration

##### maxDuration?

```ts
optional maxDuration: number;
```

The maximum duration for the Experience Composer (optional).

##### properties?

```ts
optional properties: object;
```

Optional properties for the Experience Composer.

###### properties.name?

```ts
optional properties.name: string;
```

The name of the Experience Composer.

##### resolution?

```ts
optional resolution: ExperienceComposerResolution;
```

The resolution of the Experience Composer (optional).

##### statusCallbackUrl?

```ts
optional statusCallbackUrl: string;
```

The callback URL for status updates (optional).

##### url

```ts
url: string;
```

The URL of the Experience Composer.

***

### ExperienceComposerResponse

```ts
type ExperienceComposerResponse = object;
```

Defined in: [video/lib/types/Response/ExperienceComposerResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/ExperienceComposerResponse.ts#L6)

Represents a response from the Experience Composer.

#### Type declaration

##### applicationId

```ts
applicationId: string;
```

The application ID associated with the response.

##### createdAt

```ts
createdAt: number;
```

The timestamp when the response was created (milliseconds since the Unix epoch).

##### id

```ts
id: string;
```

The unique ID of the response.

##### reason?

```ts
optional reason: string;
```

An optional reason for the status, if available.

##### resolution

```ts
resolution: ExperienceComposerResolution;
```

The resolution used by the Experience Composer.

##### sessionId

```ts
sessionId: string;
```

The session ID associated with the response.

##### status

```ts
status: "starting" | "started" | "stopped" | "failed";
```

The status of the response, which can be one of: "starting", "started", "stopped", "failed".

##### streamId

```ts
streamId: string;
```

The stream ID associated with the response.

##### updatedAt

```ts
updatedAt: number;
```

The timestamp when the response was last updated (milliseconds since the Unix epoch).

##### url

```ts
url: string;
```

The URL associated with the response.

***

### HLSConfig

```ts
type HLSConfig = object;
```

Defined in: [video/lib/types/BroadcastConfig.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/BroadcastConfig.ts#L7)

Interface representing configuration options for HLS streaming.

#### Type declaration

##### dvr?

```ts
optional dvr: boolean;
```

Whether to enable DVR functionality (rewinding, pausing, and resuming) in players that support it.

##### lowLatency?

```ts
optional lowLatency: boolean;
```

Whether to enable low-latency mode for the HLS stream.

***

### HlsSettings

```ts
type HlsSettings = object;
```

Defined in: [video/lib/types/Response/BroadcastDetailsResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/BroadcastDetailsResponse.ts#L7)

Represents HLS settings for a live streaming broadcast.

#### Type declaration

##### lowLatency?

```ts
optional lowLatency: boolean;
```

Whether to enable low-latency mode for the HLS stream.

***

### InitiateSIPCallRequest

```ts
type InitiateSIPCallRequest = SIPCallOptions & object;
```

Defined in: [video/lib/types/Request/InitiateSIPCallRequest.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Request/InitiateSIPCallRequest.ts#L6)

Represents the request to initiate a SIP call with additional session information.

#### Type declaration

##### sessionId

```ts
sessionId: string;
```

The session ID of the Vonage Video session to associate with the SIP call.

***

### MultiArchiveResponse

```ts
type MultiArchiveResponse = object;
```

Defined in: [video/lib/types/Response/MultiArchiveResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/MultiArchiveResponse.ts#L6)

Represents a response containing multiple archive items.

#### Type declaration

##### count

```ts
count: number;
```

The count of archive items in the response.

##### items

```ts
items: SingleArchiveResponse[];
```

An array of SingleArchiveResponse objects representing individual archive items.

***

### MultiBroadcastResponse

```ts
type MultiBroadcastResponse = object;
```

Defined in: [video/lib/types/Response/MultiBroadcastResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/MultiBroadcastResponse.ts#L6)

Represents a response containing multiple broadcast details items.

#### Type declaration

##### count

```ts
count: number;
```

The count of broadcast details items in the response.

##### items

```ts
items: BroadcastDetailsResponse[];
```

An array of BroadcastDetailsResponse objects representing individual broadcast details items.

***

### MultiExperienceComposerResponse

```ts
type MultiExperienceComposerResponse = object;
```

Defined in: [video/lib/types/Response/MultiExperienceComposerResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/MultiExperienceComposerResponse.ts#L6)

Represents a response containing multiple ExperienceComposerResponse items.

#### Type declaration

##### count

```ts
count: number;
```

The count of ExperienceComposerResponse items in the response.

##### items

```ts
items: ExperienceComposerResponse[];
```

An array of ExperienceComposerResponse objects representing individual items.

***

### MultiStreamLayoutResponse

```ts
type MultiStreamLayoutResponse = object;
```

Defined in: [video/lib/types/Response/MultiStreamLayoutResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/MultiStreamLayoutResponse.ts#L6)

Represents a response containing multiple SingleStreamLayoutResponse items.

#### Type declaration

##### count

```ts
count: number;
```

The count of SingleStreamLayoutResponse items in the response.

##### items

```ts
items: SingleStreamLayoutResponse[];
```

An array of SingleStreamLayoutResponse objects representing individual items.

***

### ProjectDetailsResponse

```ts
type ProjectDetailsResponse = object;
```

Defined in: [video/lib/types/Response/ProjectDetailsResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/ProjectDetailsResponse.ts#L4)

Represents the details of a project.

#### Type declaration

##### createdAt

```ts
createdAt: number;
```

The timestamp when the project was created, expressed in milliseconds since the Unix epoch.

##### environment

```ts
environment: string;
```

The environment of the project.

##### id

```ts
id: string;
```

The unique identifier of the project.

##### name

```ts
name: string;
```

The name of the project.

##### secret

```ts
secret: string;
```

The secret associated with the project.

##### status

```ts
status: string;
```

The status of the project.

***

### RTMPStream

```ts
type RTMPStream = object;
```

Defined in: [video/lib/types/RTMPStream.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/RTMPStream.ts#L4)

Interface representing an RTMP stream configuration.

#### Type declaration

##### id?

```ts
optional id: string;
```

Optional unique identifier for the RTMP stream.

##### serverUrl

```ts
serverUrl: string;
```

The RTMP server URL to which the stream will be sent.

##### streamName

```ts
streamName: string;
```

The name of the stream on the RTMP server.

***

### Session

```ts
type Session = object;
```

Defined in: [video/lib/types/Session.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Session.ts#L4)

Interface representing a session configuration.

#### Type declaration

##### archiveMode

```ts
archiveMode: string;
```

The archive mode for the session (e.g., "MANUAL" or "ALWAYS").

##### location

```ts
location: string;
```

The location of the session.

##### mediaMode

```ts
mediaMode: string;
```

The media mode for the session (e.g., "ROUTED" or "RELAYED").

##### sessionId

```ts
sessionId: string;
```

The unique identifier for the session.

***

### Signal

```ts
type Signal = object;
```

Defined in: [video/lib/types/Singal.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Singal.ts#L4)

Represents a signal containing type and data properties.

#### Type declaration

##### data

```ts
data: string;
```

The data associated with the signal, which can be any string data related to the signal.

##### type

```ts
type: string;
```

The type of the signal, which can be a custom string identifying the signal type.

***

### SingleArchiveResponse

```ts
type SingleArchiveResponse = object;
```

Defined in: [video/lib/types/Response/SingleArchiveResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/SingleArchiveResponse.ts#L4)

Represents the details of a single archive.

#### Type declaration

##### createdAt

```ts
createdAt: number;
```

The timestamp when the archive was created, expressed in milliseconds since the Unix epoch.

##### duration

```ts
duration: number;
```

The duration of the archive in seconds.

##### hasAudio

```ts
hasAudio: boolean;
```

Indicates whether the archive has audio.

##### hasVideo

```ts
hasVideo: boolean;
```

Indicates whether the archive has video.

##### id

```ts
id: string;
```

The unique identifier of the archive.

##### name

```ts
name: string;
```

The name of the archive.

##### outputMode

```ts
outputMode: string;
```

The output mode of the archive.

##### projectId

```ts
projectId: string;
```

The unique identifier of the project to which the archive belongs.

##### reason

```ts
reason: string;
```

The reason for the archive status.

##### resolution

```ts
resolution: string;
```

The resolution of the archive.

##### sessionId

```ts
sessionId: string;
```

The unique identifier of the session associated with the archive.

##### size

```ts
size: number;
```

The size of the archive in bytes.

##### status

```ts
status: string;
```

The status of the archive.

##### streamMode

```ts
streamMode: string;
```

The stream mode of the archive.

##### streams?

```ts
optional streams: string[];
```

An array of stream identifiers associated with the archive.

##### url?

```ts
optional url: string;
```

The URL of the archive.

***

### SingleStreamLayoutResponse

```ts
type SingleStreamLayoutResponse = object;
```

Defined in: [video/lib/types/Response/SingleStreamLayoutResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/SingleStreamLayoutResponse.ts#L4)

Represents the details of a single stream layout.

#### Type declaration

##### id

```ts
id: string;
```

The unique identifier of the stream layout.

##### layoutClassList

```ts
layoutClassList: string[];
```

An array of CSS class names associated with the layout.

##### name

```ts
name: string;
```

The name of the stream layout.

##### videoType

```ts
videoType: string;
```

The type of video associated with the stream layout.

***

### SIPCallOptions

```ts
type SIPCallOptions = object;
```

Defined in: [video/lib/types/SIPCallOptions.ts:56](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/SIPCallOptions.ts#L56)

Interface representing options for initiating a SIP call.

#### Type declaration

##### sip

```ts
sip: SIPCallSIPConfig;
```

Configuration options for the SIP call.

##### token

```ts
token: string;
```

The authentication token for the SIP call.

***

### SIPCallResponse

```ts
type SIPCallResponse = object;
```

Defined in: [video/lib/types/Response/SIPCallResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/SIPCallResponse.ts#L4)

Represents the response for a SIP call initiation.

#### Type declaration

##### connectionId

```ts
connectionId: string;
```

The connection identifier associated with the SIP call.

##### id

```ts
id: string;
```

The unique identifier of the SIP call.

##### streamId

```ts
streamId: string;
```

The stream identifier associated with the SIP call.

***

### SIPCallSIPConfig

```ts
type SIPCallSIPConfig = object;
```

Defined in: [video/lib/types/SIPCallOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/SIPCallOptions.ts#L4)

Configuration options for a SIP call.

#### Type declaration

##### auth?

```ts
optional auth: object;
```

Authentication credentials for the SIP call.

###### auth.password

```ts
auth.password: string;
```

The password for SIP authentication.

###### auth.username

```ts
auth.username: string;
```

The username for SIP authentication.

##### from?

```ts
optional from: string;
```

The optional "from" field for the SIP call.

##### headers?

```ts
optional headers: object;
```

Custom headers to be included in the SIP call.

###### Index Signature

```ts
[key: string]: string
```

##### observeForceMute?

```ts
optional observeForceMute: boolean;
```

Indicates whether to observe and force mute for the SIP call.

##### secure?

```ts
optional secure: boolean;
```

Indicates whether the SIP call should be secure.

##### uri

```ts
uri: string;
```

The SIP URI to initiate the call.

##### video?

```ts
optional video: boolean;
```

Indicates whether video is enabled for the SIP call.

***

### StreamClassList

```ts
type StreamClassList = object;
```

Defined in: [video/lib/types/StreamClassList.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/StreamClassList.ts#L4)

Represents a stream with associated layout class list.

#### Type declaration

##### id

```ts
id: string;
```

The ID of the stream.

##### layoutClassList

```ts
layoutClassList: string[];
```

An array of layout class names associated with the stream.

***

### VideoClassParameters

```ts
type VideoClassParameters = AuthParams & VetchOptions & object;
```

Defined in: [video/lib/parameters/VideoClassParameters.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/parameters/VideoClassParameters.ts#L8)

Parameters required to initialize the Video class.

#### Type declaration

##### applicationId

```ts
applicationId: string;
```

The unique identifier for the application.

##### auth?

```ts
optional auth: AuthInterface;
```

Optional authentication interface to use for custom authentication.

##### privateKey

```ts
privateKey: string;
```

The private key used for authentication.

***

### VideoResponse\<T\>

```ts
type VideoResponse<T> = VetchResponse<T>;
```

Defined in: [video/lib/types/VideoResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/VideoResponse.ts#L6)

Represents a video response that wraps a Vetch response.

#### Type Parameters

• **T**

***

### WebSocketConfig

```ts
type WebSocketConfig = object;
```

Defined in: [video/lib/types/WebSocketConfig.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/WebSocketConfig.ts#L6)

Configuration options for establishing a WebSocket connection.

#### Type declaration

##### audioRate?

```ts
optional audioRate: AudioRate;
```

The audio rate to be used for the WebSocket connection.

##### headers?

```ts
optional headers: object;
```

Optional headers to include in the WebSocket request.

###### Index Signature

```ts
[key: string]: string
```

##### streams?

```ts
optional streams: string[];
```

An array of stream IDs to associate with the WebSocket connection.

##### uri

```ts
uri: string;
```

The URI to connect to the WebSocket server.

***

### WebSocketConnectResponse

```ts
type WebSocketConnectResponse = object;
```

Defined in: [video/lib/types/Response/WebSocketConnectResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/video/lib/types/Response/WebSocketConnectResponse.ts#L4)

Represents the response for a WebSocket connection.

#### Type declaration

##### connectionId

```ts
connectionId: string;
```

The connection identifier associated with the WebSocket connection.

##### id

```ts
id: string;
```

The unique identifier of the WebSocket connection.
