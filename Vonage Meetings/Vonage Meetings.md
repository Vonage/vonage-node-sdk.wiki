[**Vonage Meetings**](index.md)

***

[Documentation](./HOME) / Vonage Meetings

# Vonage Meetings

## Enumerations

### EventType

Defined in: [meetings/lib/enums/eventTypes.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/eventTypes.ts#L4)

Enum representing different event types.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="recording_ended"></a> `RECORDING_ENDED` | `"recording:ended"` | Event type for the end of recording. | [meetings/lib/enums/eventTypes.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/eventTypes.ts#L28) |
| <a id="recording_ready"></a> `RECORDING_READY` | `"recording:ready"` | Event type for a recording that is ready. | [meetings/lib/enums/eventTypes.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/eventTypes.ts#L33) |
| <a id="recording_started"></a> `RECORDING_STARTED` | `"recording:started"` | Event type for the start of recording. | [meetings/lib/enums/eventTypes.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/eventTypes.ts#L23) |
| <a id="room_expired"></a> `ROOM_EXPIRED` | `"room:expired"` | Event type for a room that has expired. | [meetings/lib/enums/eventTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/eventTypes.ts#L8) |
| <a id="session_ended"></a> `SESSION_ENDED` | `"session:ended"` | Event type for the end of a session. | [meetings/lib/enums/eventTypes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/eventTypes.ts#L18) |
| <a id="session_participant_joined"></a> `SESSION_PARTICIPANT_JOINED` | `"session:participant:joined"` | Event type for a participant joining a session. | [meetings/lib/enums/eventTypes.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/eventTypes.ts#L38) |
| <a id="session_participant_left"></a> `SESSION_PARTICIPANT_LEFT` | `"session:participant:left"` | Event type for a participant leaving a session. | [meetings/lib/enums/eventTypes.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/eventTypes.ts#L43) |
| <a id="session_started"></a> `SESSION_STARTED` | `"session:started"` | Event type for the start of a session. | [meetings/lib/enums/eventTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/eventTypes.ts#L13) |

***

### JoinType

Defined in: [meetings/lib/enums/joinType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/joinType.ts#L4)

Enum representing different join approval levels for a meeting room.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="after_owner_only"></a> `AFTER_OWNER_ONLY` | `"after_owner_only"` | Participants can join only after the owner has joined. | [meetings/lib/enums/joinType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/joinType.ts#L13) |
| <a id="explicit_approval"></a> `EXPLICIT_APPROVAL` | `"explicit_approval"` | Participants need explicit approval from the host to join. | [meetings/lib/enums/joinType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/joinType.ts#L18) |
| <a id="none"></a> `NONE` | `"none"` | No approval is required for participants to join. | [meetings/lib/enums/joinType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/joinType.ts#L8) |

***

### LogoType

Defined in: [meetings/lib/enums/logoType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/logoType.ts#L4)

Enum representing different types of logos.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="colored"></a> `COLORED` | `"colored"` | Colored logo. | [meetings/lib/enums/logoType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/logoType.ts#L13) |
| <a id="favicon"></a> `FAVICON` | `"favicon"` | Favicon logo. | [meetings/lib/enums/logoType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/logoType.ts#L18) |
| <a id="white"></a> `WHITE` | `"white"` | White logo. | [meetings/lib/enums/logoType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/logoType.ts#L8) |

***

### MeetingType

Defined in: [meetings/lib/enums/meetingType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/meetingType.ts#L4)

Enum representing different types of meetings.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="instant"></a> `INSTANT` | `"instant"` | Instant meeting type. An instant meeting is active for a limited duration. | [meetings/lib/enums/meetingType.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/meetingType.ts#L9) |
| <a id="long_term"></a> `LONG_TERM` | `"long_term"` | Long-term meeting type. A long-term meeting can last for an extended period. | [meetings/lib/enums/meetingType.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/meetingType.ts#L15) |

***

### MicrophoneSate

Defined in: [meetings/lib/enums/microphoneState.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/microphoneState.ts#L4)

Enum representing different states for a microphone.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="default"></a> `DEFAULT` | `"default"` | Default microphone state. | [meetings/lib/enums/microphoneState.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/microphoneState.ts#L18) |
| <a id="off"></a> `OFF` | `"off"` | Microphone is turned off. | [meetings/lib/enums/microphoneState.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/microphoneState.ts#L13) |
| <a id="on"></a> `ON` | `"on"` | Microphone is turned on. | [meetings/lib/enums/microphoneState.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/microphoneState.ts#L8) |

***

### RecordingStatus

Defined in: [meetings/lib/enums/recordingStatus.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/recordingStatus.ts#L4)

Enum representing different recording statuses.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="paused"></a> `PAUSED` | `"paused"` | Recording is paused. | [meetings/lib/enums/recordingStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/recordingStatus.ts#L18) |
| <a id="started"></a> `STARTED` | `"started"` | Recording has started. | [meetings/lib/enums/recordingStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/recordingStatus.ts#L8) |
| <a id="stopped"></a> `STOPPED` | `"stopped"` | Recording has stopped. | [meetings/lib/enums/recordingStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/recordingStatus.ts#L13) |
| <a id="uploaded"></a> `UPLOADED` | `"uploaded"` | Recording has been uploaded. | [meetings/lib/enums/recordingStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/recordingStatus.ts#L23) |

***

### RoomLanguage

Defined in: [meetings/lib/enums/roomLanguage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/roomLanguage.ts#L4)

Enum representing different room languages.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="default-1"></a> `DEFAULT` | `"default"` | Default language for the room. | [meetings/lib/enums/roomLanguage.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/roomLanguage.ts#L8) |
| <a id="en"></a> `EN` | `"en"` | English language. | [meetings/lib/enums/roomLanguage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/roomLanguage.ts#L13) |
| <a id="es"></a> `ES` | `"es"` | Spanish language. | [meetings/lib/enums/roomLanguage.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/roomLanguage.ts#L23) |
| <a id="he"></a> `HE` | `"he"` | Hebrew language. | [meetings/lib/enums/roomLanguage.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/roomLanguage.ts#L18) |
| <a id="it"></a> `IT` | `"it"` | Italian language. | [meetings/lib/enums/roomLanguage.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/roomLanguage.ts#L33) |
| <a id="pt"></a> `PT` | `"pt"` | Portuguese language. | [meetings/lib/enums/roomLanguage.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/roomLanguage.ts#L28) |

***

### ThemeDomain

Defined in: [meetings/lib/enums/themeDomain.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/themeDomain.ts#L4)

Enum representing different theme domains.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="vbc"></a> `VBC` | `"VBC"` | Theme domain for Vonage Business Communications | [meetings/lib/enums/themeDomain.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/themeDomain.ts#L13) |
| <a id="vcp"></a> `VCP` | `"VCP"` | Theme domain for Vonage Cloud Platform | [meetings/lib/enums/themeDomain.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/enums/themeDomain.ts#L8) |

## Classes

### ~~Meetings~~

Defined in: [meetings/lib/meetings.ts:86](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L86)

Client class to interact with the Meetings API to create and manage meeting rooms.

#### Deprecated

the meetings API is officially sunsetted by Vonage.

#### Remarks

This client is only available as a standalone client. It cannot be
instantiated from the server-sdk package.

#### Example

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

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Meetings()

```ts
new Meetings(credentials, options?): Meetings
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

[`Meetings`](./Vonage-Meetings.md)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

#### Properties

##### ~~auth~~

```ts
protected auth: AuthInterface;
```

Defined in: server-client/dist/lib/client.d.ts:24

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

##### ~~authType~~

```ts
authType: AuthenticationType = AuthenticationType.JWT;
```

Defined in: [meetings/lib/meetings.ts:87](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L87)

The type of authentication used for the client's requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

##### ~~config~~

```ts
protected config: ConfigParams;
```

Defined in: server-client/dist/lib/client.d.ts:28

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

##### ~~FORM\_BOUNDARY~~

```ts
FORM_BOUNDARY: string = '-------------------------Vonage-Node_SDK';
```

Defined in: [meetings/lib/meetings.ts:92](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L92)

Used to keep the form boundary consistent when uploading files

##### ~~ROOM\_WRITE\_KEYS~~

```ts
ROOM_WRITE_KEYS: string[];
```

Defined in: [meetings/lib/meetings.ts:97](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L97)

List of properties from the room that can be written

##### ~~THEME\_WRITE\_KEYS~~

```ts
THEME_WRITE_KEYS: string[];
```

Defined in: [meetings/lib/meetings.ts:119](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L119)

List of properties from the theme that can be written

##### ~~transformers~~

```ts
static transformers: object;
```

Defined in: server-client/dist/lib/client.d.ts:11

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

###### keys

`string`[]

###### obj

[`ObjectToTransform`](./Vonage%20Server%20Client#objecttotransform)

###### Returns

[`TransformedObject`](./Vonage%20Server%20Client#transformedobject)

###### ~~snakeCaseObjectKeys~~

```ts
snakeCaseObjectKeys: PartialTransformFunction;
```

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client#transformers)

#### Methods

##### ~~\_getIconUploadUrl()~~

```ts
protected _getIconUploadUrl(logo): Promise<UrlResponse>
```

Defined in: [meetings/lib/meetings.ts:788](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L788)

Retrieves the URL for uploading an icon (logo) to the specified LogoType.

###### Parameters

###### logo

[`LogoType`](./Vonage-Meetings.md)

The LogoType for which the upload URL is requested.

###### Returns

`Promise`\<[`UrlResponse`](./Vonage-Meetings.md)\>

A promise that resolves to the URLResponse containing the upload URL and fields.

###### Throws

If the upload URL retrieval fails or encounters an error.

##### ~~\_uploadToAws()~~

```ts
protected _uploadToAws(urlResponse, logoFile): Promise<true>
```

Defined in: [meetings/lib/meetings.ts:744](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L744)

Uploads a file to an AWS S3 bucket using the provided URL and fields.

###### Parameters

###### urlResponse

[`UrlResponse`](./Vonage-Meetings.md)

The URL and fields required for the AWS S3 upload.

###### logoFile

`string`

The file path of the file to upload.

###### Returns

`Promise`\<`true`\>

A promise that resolves to `true` when the file is successfully uploaded to AWS S3.

###### Throws

If the upload fails or encounters an error.

##### ~~addAuthenticationToRequest()~~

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

##### ~~addBasicAuthToRequest()~~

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

##### ~~addJWTToRequest()~~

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

##### ~~addQueryKeySecretToRequest()~~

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

##### ~~addQueryKeySecretToRequestBody()~~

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

##### ~~createRoom()~~

```ts
createRoom(room): Promise<MeetingRoom>
```

Defined in: [meetings/lib/meetings.ts:252](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L252)

Creates a new meeting room.

###### Parameters

###### room

[`MeetingRoom`](./Vonage-Meetings.md)

The meeting room object to create.

###### Returns

`Promise`\<[`MeetingRoom`](./Vonage-Meetings.md)\>

A promise that resolves to the created meeting room.

###### Example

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

##### ~~createTheme()~~

```ts
createTheme(theme): Promise<Theme>
```

Defined in: [meetings/lib/meetings.ts:512](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L512)

Creates a new theme with the provided theme details.

###### Parameters

###### theme

[`Theme`](./Vonage-Meetings.md)

The theme details to create.

###### Returns

`Promise`\<[`Theme`](./Vonage-Meetings.md)\>

A Promise that resolves with the created theme.

###### Example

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

##### ~~deleteRecording()~~

```ts
deleteRecording(recordingId): Promise<void>
```

Defined in: [meetings/lib/meetings.ts:374](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L374)

Deletes a recording by its ID.

###### Parameters

###### recordingId

`string`

The ID of the recording to delete.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the recording is successfully deleted.

###### Example

Delete a recording by ID

```ts
await meetingsClient.deleteRecording('my-recording-id');
console.log(`Recording with ID ${recordingId} has been deleted`);
```

##### ~~deleteTheme()~~

```ts
deleteTheme(themeId, force?): Promise<void>
```

Defined in: [meetings/lib/meetings.ts:484](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L484)

Deletes a theme by its theme ID.

###### Parameters

###### themeId

`string`

The ID of the theme to delete.

###### force?

`boolean` = `false`

Whether to force the deletion even if it's associated with rooms.

###### Returns

`Promise`\<`void`\>

A Promise that resolves when the theme is successfully deleted.

###### Example

Delete a theme by ID

```ts
await meetingsClient.deleteTheme('my-theme-id');
console.log(`Theme with ID ${themeId} has been deleted`);
```

##### ~~getConfig()~~

```ts
getConfig(): ConfigParams
```

Defined in: server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

##### ~~getDialInNumbers()~~

```ts
getDialInNumbers(): AsyncGenerator<DialInNumber, void & DialInNumber, undefined>
```

Defined in: [meetings/lib/meetings.ts:398](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L398)

Retrieves a list of dial-in numbers.

###### Returns

`AsyncGenerator`\<[`DialInNumber`](./Vonage-Meetings.md), `undefined`\>

An asynchronous generator that yields dial-in numbers.

###### Remarks

All numbers will be returned in one request

###### Example

Get a list of dial-in numbers

```ts
for await (const number of meetingsClient.getDialInNumbers()) {
  console.log(`Dial-in number ${number.number} is in ${number.country}`);
}
```

##### ~~getRecording()~~

```ts
getRecording(recordingId): Promise<Recording>
```

Defined in: [meetings/lib/meetings.ts:315](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L315)

Retrieves a recording by its ID.

###### Parameters

###### recordingId

`string`

The ID of the recording to retrieve.

###### Returns

`Promise`\<[`Recording`](./Vonage-Meetings.md)\>

A promise that resolves to the recording.

###### Example

Get a recording by ID

```ts
const recording = await meetingsClient.getRecording('my-recording-id');
console.log(`Recording ${recording.id} started at ${recording.startedAt}`);
console.log(`Recording ${recording.id} ended at ${recording.endedAt}`);
```

##### ~~getRoom()~~

```ts
getRoom(roomId): Promise<MeetingRoom>
```

Defined in: [meetings/lib/meetings.ts:224](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L224)

Retrieves a meeting room by its ID.

###### Parameters

###### roomId

`string`

The ID of the meeting room to retrieve.

###### Returns

`Promise`\<[`MeetingRoom`](./Vonage-Meetings.md)\>

A promise that resolves to the meeting room.

###### Example

Get a meeting room by ID

```ts
const room = await meetingsClient.getRoom('my-room-id');
console.log(`Room ${room.id} has ${room.participants} participants`);
console.log(`Room ${room.id} has ${room.members} members`);
console.log(`Room ${room.id} has ${room.sessions} sessions`);
console.log(`Room ${room.id} has ${room.recordings} recordings`);
```

##### ~~getRoomPage()~~

```ts
getRoomPage(params): Promise<MeetingRoomPageResponse>
```

Defined in: [meetings/lib/meetings.ts:195](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L195)

Retrieves a page of meeting rooms based on the provided parameters.

###### Parameters

###### params

[`MeetingRoomParams`](./Vonage-Meetings.md) = `{}`

Optional parameters for pagination.

###### Returns

`Promise`\<[`MeetingRoomPageResponse`](./Vonage-Meetings.md)\>

A promise that resolves to a page of meeting rooms.

###### Examples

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

##### ~~getRooms()~~

```ts
getRooms(params): AsyncGenerator<MeetingRoom, void & MeetingRoom, undefined>
```

Defined in: [meetings/lib/meetings.ts:145](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L145)

Retrieves a list of meeting rooms until there are no more pages

###### Parameters

###### params

[`MeetingRoomParams`](./Vonage-Meetings.md) = `{}`

Optional parameters for pagination.

###### Returns

`AsyncGenerator`\<[`MeetingRoom`](./Vonage-Meetings.md), `undefined`\>

An async generator of meeting rooms.

###### Example

Generate a list of meeting rooms

```ts

for await (const room of meetingsClient.getRooms()) {
 console.log(`Room ${room.id} has ${room.participants} participants`);
 console.log(`Room ${room.id} has ${room.sessions} sessions`);
 console.log(`Room ${room.id} has ${room.recordings} recordings`);
 console.log(`Room ${room.id} has ${room.members} members`);
 }
 ```

##### ~~getRoomsForTheme()~~

```ts
getRoomsForTheme(themeId, params): AsyncGenerator<MeetingRoom, void & MeetingRoom, undefined>
```

Defined in: [meetings/lib/meetings.ts:582](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L582)

Retrieves a list of meeting rooms associated with a specific theme. This will
keep calling the API until there are no more pages

###### Parameters

###### themeId

`string`

The ID of the theme for which to retrieve meeting rooms.

###### params

[`MeetingRoomParams`](./Vonage-Meetings.md) = `{}`

Optional parameters to filter and paginate the results.

###### Returns

`AsyncGenerator`\<[`MeetingRoom`](./Vonage-Meetings.md), `undefined`\>

An async generator that yields meeting rooms associated with the theme.

###### Example

Get meeting rooms for a theme

```ts
for await (const room of meetingsClient.getRoomsForTheme('my-theme-id')) {
  console.log(`Room ${room.id} has ${room.participants} participants`);
  console.log(`Room ${room.id} has ${room.sessions} sessions`);
  console.log(`Room ${room.id} has ${room.recordings} recordings`);
  console.log(`Room ${room.id} has ${room.members} members`);
}
```

##### ~~getRoomsForThemePage()~~

```ts
getRoomsForThemePage(themeId, params): Promise<MeetingRoomPageResponse>
```

Defined in: [meetings/lib/meetings.ts:632](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L632)

Retrieves a page of meeting rooms associated with a specific theme.

###### Parameters

###### themeId

`string`

The ID of the theme for which to retrieve meeting rooms.

###### params

[`MeetingRoomParams`](./Vonage-Meetings.md) = `{}`

Optional parameters to filter and paginate the results.

###### Returns

`Promise`\<[`MeetingRoomPageResponse`](./Vonage-Meetings.md)\>

A promise that resolves to a page of meeting rooms associated with the theme.

###### Examples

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

##### ~~getSessionRecordings()~~

```ts
getSessionRecordings(sessionId): AsyncGenerator<Recording, void & Recording, undefined>
```

Defined in: [meetings/lib/meetings.ts:345](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L345)

Retrieves recordings associated with a session by its ID until there are no
more recordings

###### Parameters

###### sessionId

`string`

The ID of the session for which to retrieve recordings.

###### Returns

`AsyncGenerator`\<[`Recording`](./Vonage-Meetings.md), `undefined`\>

An async generator that yields recordings associated with the session.

###### Remarks

All the recordings will be returned in one request. There could be a large
number of recordings.

###### Example

Get recordings for a session

```ts
for await (const recording of meetingsClient.getSessionRecordings('my-session-id')) {
 console.log(`Recording ${recording.id} started at ${recording.startedAt}`);
 console.log(`Recording ${recording.id} ended at ${recording.endedAt}`);
}
```

##### ~~getTheme()~~

```ts
getTheme(themeId): Promise<Theme>
```

Defined in: [meetings/lib/meetings.ts:460](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L460)

Retrieves a theme by its theme ID.

###### Parameters

###### themeId

`string`

The ID of the theme to retrieve.

###### Returns

`Promise`\<[`Theme`](./Vonage-Meetings.md)\>

A Promise that resolves to the retrieved theme.

###### Example

Get a theme by ID

```ts
const theme = await meetingsClient.getTheme('my-theme-id');
console.log(`Theme ${theme.themeName} has ID ${theme.id}`);
```

##### ~~getThemes()~~

```ts
getThemes(): AsyncGenerator<Theme, void & Theme, undefined>
```

Defined in: [meetings/lib/meetings.ts:432](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L432)

Retrieves a list of themes.

###### Returns

`AsyncGenerator`\<[`Theme`](./Vonage-Meetings.md), `undefined`\>

An asynchronous generator that yields themes.

###### Remarks

All themes are returned in one request

###### Example

Get a list of getThemes
```ts
for await (const theme of meetingsClient.getThemes()) {
  console.log(`Theme ${theme.themeName} has ID ${theme.id}`);
}
```

##### ~~parseResponse()~~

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

##### ~~prepareBody()~~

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

##### ~~prepareRequest()~~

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

##### ~~sendDeleteRequest()~~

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

##### ~~sendFormSubmitRequest()~~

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

##### ~~sendGetRequest()~~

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

##### ~~sendPatchRequest()~~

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

##### ~~sendPostRequest()~~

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

##### ~~sendPutRequest()~~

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

##### ~~sendRequest()~~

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

##### ~~sendRequestWithData()~~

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

##### ~~setDefaultTheme()~~

```ts
setDefaultTheme(themeId): Promise<true>
```

Defined in: [meetings/lib/meetings.ts:659](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L659)

Sets the default theme for the application.

###### Parameters

###### themeId

`string`

The ID of the theme to set as the default theme.

###### Returns

`Promise`\<`true`\>

A promise that resolves to `true` when the default theme is set successfully.

###### Example

Set the default theme

```ts
await meetingsClient.setDefaultTheme('my-theme-id');
console.log(`Default theme has been set`);
```

##### ~~updateRoom()~~

```ts
updateRoom(roomId, room): Promise<MeetingRoom>
```

Defined in: [meetings/lib/meetings.ts:285](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L285)

Updates an existing meeting room.

###### Parameters

###### roomId

`string`

The ID of the meeting room to update.

###### room

[`MeetingRoom`](./Vonage-Meetings.md)

The meeting room object with updated information.

###### Returns

`Promise`\<[`MeetingRoom`](./Vonage-Meetings.md)\>

A promise that resolves to the updated meeting room.

###### Example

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

##### ~~updateTheme()~~

```ts
updateTheme(themeId, theme): Promise<Theme>
```

Defined in: [meetings/lib/meetings.ts:545](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L545)

Updates an existing theme with the provided theme details.

###### Parameters

###### themeId

`string`

The ID of the theme to update.

###### theme

[`Theme`](./Vonage-Meetings.md)

The updated theme details.

###### Returns

`Promise`\<[`Theme`](./Vonage-Meetings.md)\>

A Promise that resolves with the updated theme.

###### Example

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

##### ~~uploadIcon()~~

```ts
uploadIcon(
   themeId, 
   logo, 
logoFile): Promise<true>
```

Defined in: [meetings/lib/meetings.ts:697](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/meetings.ts#L697)

Uploads an icon (logo) to a theme.

###### Parameters

###### themeId

`string`

The ID of the theme to which the icon will be attached.

###### logo

[`LogoType`](./Vonage-Meetings.md)

The type of logo to upload (e.g., LogoType.WHITE, LogoType.COLORED).

###### logoFile

`string`

The file path of the logo to upload.

###### Returns

`Promise`\<`true`\>

A promise that resolves to `true` when the icon is uploaded and attached to the theme successfully.

###### Remarks

To add icons and logos to a theme, they first need to be uploaded to the
Meetings API AWS bucket, and then paired with the respective theme. You
should also ensure that your Logos and Favicons adhere to the Image.

###### See

Uploading Icons and Logos [https://developer.vonage.com/en/meetings/guides/upload-icons-logo](https://developer.vonage.com/en/meetings/guides/upload-icons-logo)

###### Throws

If the file specified by `logoFile` does not exist or if the upload fails.

###### Example

Upload an icon to a theme

```ts
await meetingsClient.uploadIcon('my-theme-id', LogoType.WHITE, '/path/to/white-logo.png');
console.log(`Icon has been uploaded`);
```

## Interfaces

### ~~RecordingEndedInterface~~

Defined in: [meetings/lib/types/events/recordingEndedEvent.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingEndedEvent.ts#L46)

#### Deprecated

Exported as interface in error. Please use RecordingEnded

#### Extends

- [`RecordingEnded`](./Vonage-Meetings.md)

#### Properties

##### ~~duration~~

```ts
duration: number;
```

Defined in: [meetings/lib/types/events/recordingEndedEvent.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingEndedEvent.ts#L40)

The duration of the recording in seconds.

###### Inherited from

```ts
RecordingEnded.duration
```

##### ~~ended\_at~~

```ts
ended_at: string;
```

Defined in: [meetings/lib/types/events/recordingEndedEvent.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingEndedEvent.ts#L35)

The date and time when the recording ended.

###### Inherited from

```ts
RecordingEnded.ended_at
```

##### ~~event~~

```ts
event: RECORDING_ENDED;
```

Defined in: [meetings/lib/types/events/recordingEndedEvent.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingEndedEvent.ts#L15)

The type of event, which is 'recording:ended'.

###### Inherited from

```ts
RecordingEnded.event
```

##### ~~recording\_id~~

```ts
recording_id: string;
```

Defined in: [meetings/lib/types/events/recordingEndedEvent.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingEndedEvent.ts#L20)

The unique identifier for the recording.

###### Inherited from

```ts
RecordingEnded.recording_id
```

##### ~~session\_id~~

```ts
session_id: string;
```

Defined in: [meetings/lib/types/events/recordingEndedEvent.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingEndedEvent.ts#L25)

The unique identifier for the session associated with the recording.

###### Inherited from

```ts
RecordingEnded.session_id
```

##### ~~started\_at~~

```ts
started_at: string;
```

Defined in: [meetings/lib/types/events/recordingEndedEvent.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingEndedEvent.ts#L30)

The date and time when the recording started.

###### Inherited from

```ts
RecordingEnded.started_at
```

***

### ~~RecordingReadyInterface~~

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:56](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L56)

#### Deprecated

Exported as interface in error. Please use RecordingReady

#### Extends

- [`RecordingReady`](./Vonage-Meetings.md)

#### Properties

##### ~~duration~~

```ts
duration: number;
```

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L45)

The duration of the recording in seconds.

###### Inherited from

```ts
RecordingReady.duration
```

##### ~~ended\_at~~

```ts
ended_at: string;
```

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:40](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L40)

The date and time when the recording ended.

###### Inherited from

```ts
RecordingReady.ended_at
```

##### ~~event~~

```ts
event: RECORDING_READY;
```

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L15)

The type of event, which is 'recording:ready'.

###### Inherited from

```ts
RecordingReady.event
```

##### ~~recording\_id~~

```ts
recording_id: string;
```

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L20)

The unique identifier for the recording.

###### Inherited from

```ts
RecordingReady.recording_id
```

##### ~~room\_id~~

```ts
room_id: string;
```

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L30)

The unique identifier for the room associated with the recording.

###### Inherited from

```ts
RecordingReady.room_id
```

##### ~~session\_id~~

```ts
session_id: string;
```

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L25)

The unique identifier for the session associated with the recording.

###### Inherited from

```ts
RecordingReady.session_id
```

##### ~~started\_at~~

```ts
started_at: string;
```

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L35)

The date and time when the recording started.

###### Inherited from

```ts
RecordingReady.started_at
```

##### ~~url~~

```ts
url: string;
```

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L50)

The URL where the recording can be accessed.

###### Inherited from

```ts
RecordingReady.url
```

***

### ~~RecordingStartedInterface~~

Defined in: [meetings/lib/types/events/recordingStartedEvent.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingStartedEvent.ts#L31)

#### Deprecated

Exported as interface in error. Please use RecordingStarted

#### Extends

- [`RecordingStarted`](./Vonage-Meetings.md)

#### Properties

##### ~~event~~

```ts
event: RECORDING_STARTED;
```

Defined in: [meetings/lib/types/events/recordingStartedEvent.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingStartedEvent.ts#L15)

The type of event, which is 'recording:started'.

###### Inherited from

```ts
RecordingStarted.event
```

##### ~~recording\_id~~

```ts
recording_id: string;
```

Defined in: [meetings/lib/types/events/recordingStartedEvent.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingStartedEvent.ts#L20)

The unique identifier for the recording.

###### Inherited from

```ts
RecordingStarted.recording_id
```

##### ~~session\_id~~

```ts
session_id: string;
```

Defined in: [meetings/lib/types/events/recordingStartedEvent.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingStartedEvent.ts#L25)

The unique identifier for the session associated with the recording.

###### Inherited from

```ts
RecordingStarted.session_id
```

***

### ~~RoomExpiredInterface~~

Defined in: [meetings/lib/types/events/roomExpiredEvent.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/roomExpiredEvent.ts#L42)

#### Deprecated

Exported as interface in error. Please use RoomExpired

#### Extends

- [`RoomExpired`](./Vonage-Meetings.md)

#### Properties

##### ~~created\_at~~

```ts
created_at: string;
```

Defined in: [meetings/lib/types/events/roomExpiredEvent.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/roomExpiredEvent.ts#L36)

The date and time when the room was created, expressed in ISO 8601 format.

###### Inherited from

```ts
RoomExpired.created_at
```

##### ~~event~~

```ts
event: ROOM_EXPIRED;
```

Defined in: [meetings/lib/types/events/roomExpiredEvent.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/roomExpiredEvent.ts#L15)

The type of event, which is 'room:expired'.

###### Inherited from

```ts
RoomExpired.event
```

##### ~~expires\_at~~

```ts
expires_at: string;
```

Defined in: [meetings/lib/types/events/roomExpiredEvent.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/roomExpiredEvent.ts#L31)

The date and time when the room will expire, expressed in ISO 8601 format.
The value must be greater than 10 minutes from now.

###### Inherited from

```ts
RoomExpired.expires_at
```

##### ~~room\_id~~

```ts
room_id: string;
```

Defined in: [meetings/lib/types/events/roomExpiredEvent.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/roomExpiredEvent.ts#L20)

The unique identifier for the room.

###### Inherited from

```ts
RoomExpired.room_id
```

##### ~~room\_type~~

```ts
room_type: MeetingType;
```

Defined in: [meetings/lib/types/events/roomExpiredEvent.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/roomExpiredEvent.ts#L25)

The type of meeting associated with the room.

###### Inherited from

```ts
RoomExpired.room_type
```

***

### ~~SessionEndedInterface~~

Defined in: [meetings/lib/types/events/sessionEndedEvent.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionEndedEvent.ts#L41)

#### Deprecated

Exported as interface in error. Please use SessionEnded

#### Extends

- [`SessionEnded`](./Vonage-Meetings.md)

#### Properties

##### ~~ended\_at~~

```ts
ended_at: string;
```

Defined in: [meetings/lib/types/events/sessionEndedEvent.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionEndedEvent.ts#L35)

The date and time when the session ended.

###### Inherited from

```ts
SessionEnded.ended_at
```

##### ~~event~~

```ts
event: SESSION_ENDED;
```

Defined in: [meetings/lib/types/events/sessionEndedEvent.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionEndedEvent.ts#L15)

The type of event, which is 'session:ended'.

###### Inherited from

```ts
SessionEnded.event
```

##### ~~room\_id~~

```ts
room_id: string;
```

Defined in: [meetings/lib/types/events/sessionEndedEvent.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionEndedEvent.ts#L25)

The unique identifier for the room associated with the session.

###### Inherited from

```ts
SessionEnded.room_id
```

##### ~~session\_id~~

```ts
session_id: string;
```

Defined in: [meetings/lib/types/events/sessionEndedEvent.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionEndedEvent.ts#L20)

The unique identifier for the session.

###### Inherited from

```ts
SessionEnded.session_id
```

##### ~~started\_at~~

```ts
started_at: string;
```

Defined in: [meetings/lib/types/events/sessionEndedEvent.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionEndedEvent.ts#L30)

The date and time when the session started.

###### Inherited from

```ts
SessionEnded.started_at
```

***

### ~~SessionStartedInterface~~

Defined in: [meetings/lib/types/events/sessionStartedEvent.ts:36](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionStartedEvent.ts#L36)

#### Deprecated

Exported as interface in error. Please use SessionStarted

#### Extends

- [`SessionStarted`](./Vonage-Meetings.md)

#### Properties

##### ~~event~~

```ts
event: SESSION_STARTED;
```

Defined in: [meetings/lib/types/events/sessionStartedEvent.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionStartedEvent.ts#L15)

The type of event, which is 'session:started'.

###### Inherited from

```ts
SessionStarted.event
```

##### ~~room\_id~~

```ts
room_id: string;
```

Defined in: [meetings/lib/types/events/sessionStartedEvent.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionStartedEvent.ts#L25)

The unique identifier for the room associated with the session.

###### Inherited from

```ts
SessionStarted.room_id
```

##### ~~session\_id~~

```ts
session_id: string;
```

Defined in: [meetings/lib/types/events/sessionStartedEvent.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionStartedEvent.ts#L20)

The unique identifier for the session.

###### Inherited from

```ts
SessionStarted.session_id
```

##### ~~started\_at~~

```ts
started_at: string;
```

Defined in: [meetings/lib/types/events/sessionStartedEvent.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionStartedEvent.ts#L30)

The date and time when the session started.

###### Inherited from

```ts
SessionStarted.started_at
```

## Type Aliases

### AvailableFeatures

```ts
type AvailableFeatures = object;
```

Defined in: [meetings/lib/types/availableFeatures.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/availableFeatures.ts#L4)

Represents available features for a meeting room.

#### Type declaration

##### isCaptionsAvailable?

```ts
optional isCaptionsAvailable: boolean;
```

Indicates if captions are available in the UI.

##### isChatAvailable?

```ts
optional isChatAvailable: boolean;
```

Indicates if chat feature is available in the UI.

##### isLocaleSwitcherAvailable?

```ts
optional isLocaleSwitcherAvailable: boolean;
```

Indicates if the locale switcher is available in the UI.

##### isRecordingAvailable?

```ts
optional isRecordingAvailable: boolean;
```

Indicates if recording feature is available in the UI.

##### isWhiteboardAvailable?

```ts
optional isWhiteboardAvailable: boolean;
```

Indicates if whiteboard feature is available in the UI.

***

### AvailableFeaturesResponse

```ts
type AvailableFeaturesResponse = object;
```

Defined in: [meetings/lib/types/response/meetingRoomResponse.ts:69](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/meetingRoomResponse.ts#L69)

Represents available features in the user interface of a meeting room.

#### Type declaration

##### is\_captions\_available

```ts
is_captions_available: boolean;
```

Determine if captions are available in the UI.

##### is\_chat\_available

```ts
is_chat_available: boolean;
```

Determine if the chat feature is available in the UI.

##### is\_locale\_switcher\_available

```ts
is_locale_switcher_available: boolean;
```

Determine if the locale switcher is available in the UI.

##### is\_recording\_available

```ts
is_recording_available: boolean;
```

Determine if the recording feature is available in the UI.

##### is\_whiteboard\_available

```ts
is_whiteboard_available: boolean;
```

Determine if the whiteboard feature is available in the UI.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### CallbackUrlsResponse

```ts
type CallbackUrlsResponse = object;
```

Defined in: [meetings/lib/types/response/meetingRoomResponse.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/meetingRoomResponse.ts#L45)

Represents callback URLs for events related to a meeting room.

#### Type declaration

##### recordings\_callback\_url

```ts
recordings_callback_url: string;
```

Callback URL for recordings events, overrides application-level recordings callback URL.

##### rooms\_callback\_url

```ts
rooms_callback_url: string;
```

Callback URL for rooms events, overrides application-level rooms callback URL.

##### sessions\_callback\_url

```ts
sessions_callback_url: string;
```

Callback URL for sessions events, overrides application-level sessions callback URL.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### DefaultThemeResponse

```ts
type DefaultThemeResponse = object;
```

Defined in: [meetings/lib/types/response/defaultThemeResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/defaultThemeResponse.ts#L4)

Represents the response containing default theme information.

#### Type declaration

##### account\_id

```ts
account_id: string;
```

The account ID associated with the default theme.

##### application\_id

```ts
application_id: string;
```

The application ID associated with the default theme.

##### default\_theme\_id

```ts
default_theme_id: string;
```

The ID of the default theme.

***

### DialInNumber

```ts
type DialInNumber = object;
```

Defined in: [meetings/lib/types/dialInNumber.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/dialInNumber.ts#L4)

Represents a dial-in number with associated information.

#### Type declaration

##### displayName

```ts
displayName: string;
```

The display name or label for the dial-in number.

##### locale

```ts
locale: string;
```

The locale or region associated with the dial-in number.

##### number

```ts
number: string;
```

The phone number for dialing in.

***

### InitialJoinOptionsResponse

```ts
type InitialJoinOptionsResponse = object;
```

Defined in: [meetings/lib/types/response/meetingRoomResponse.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/meetingRoomResponse.ts#L31)

Represents the default options for participants when joining a meeting room.

#### Type declaration

##### microphone\_state

```ts
microphone_state: MicrophoneSate;
```

The default microphone state for users in the pre-join screen of this room.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### MeetingRoom

```ts
type MeetingRoom = object;
```

Defined in: [meetings/lib/types/meetingRoom.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/meetingRoom.ts#L14)

Represents a meeting room with associated properties.

#### Type declaration

##### availableFeatures

```ts
availableFeatures: AvailableFeatures;
```

Available features for the meeting room's user interface.

##### callbackUrls?

```ts
optional callbackUrls: RoomCallbackURLS;
```

Callback URLs for various room-related events.

##### createdAt?

```ts
optional createdAt: string;
```

The date and time when the meeting room was created.

##### displayName

```ts
displayName: string;
```

The display name or label for the meeting room.

##### expireAfterUse?

```ts
optional expireAfterUse: boolean;
```

Indicates whether the room should expire after use (only relevant for long-term rooms).

##### expiresAt?

```ts
optional expiresAt: string;
```

The date and time when the meeting room will expire.

##### guestUrl?

```ts
optional guestUrl: string;
```

The URL for joining the meeting room as a guest.

##### hostUrl?

```ts
optional hostUrl: string;
```

The URL for joining the meeting room as a host.

##### id?

```ts
optional id: string;
```

The unique identifier for the meeting room.

##### initialJoinOptions?

```ts
optional initialJoinOptions: object;
```

Options for participants when they initially join the room.

###### initialJoinOptions.microphoneState?

```ts
optional initialJoinOptions.microphoneState: MicrophoneSate;
```

The default microphone state for users in the pre-join screen of this room.

##### isAvailable?

```ts
optional isAvailable: boolean;
```

Indicates whether the meeting room is available for use.

##### joinApprovalLevel?

```ts
optional joinApprovalLevel: JoinType;
```

The level of approval needed to join the meeting in the room.

##### meetingCode?

```ts
optional meetingCode: string;
```

The meeting PIN number or code.

##### metadata?

```ts
optional metadata: string;
```

Additional metadata or information about the meeting room.

##### recordingOptions?

```ts
optional recordingOptions: RecordingOptions;
```

Options related to recording meetings in the room.

##### themeId?

```ts
optional themeId: string;
```

The unique identifier for the theme associated with the meeting room.

##### type

```ts
type: MeetingType;
```

The type of meeting, which can be instant or long term.

##### uiSettings?

```ts
optional uiSettings: object;
```

User interface settings for the meeting room.

###### uiSettings.language?

```ts
optional uiSettings.language: RoomLanguage;
```

The desired language of the UI.

***

### MeetingRoomPageResponse

```ts
type MeetingRoomPageResponse = object & APILinks;
```

Defined in: [meetings/lib/types/response/meetingRoomPageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/meetingRoomPageResponse.ts#L7)

Represents the response for a page of meeting rooms.

#### Type declaration

##### \_embedded

```ts
_embedded: MeetingRoomResponse[];
```

An array of meeting room responses embedded within the page.

##### page\_size

```ts
page_size: number;
```

The number of meeting rooms on the page.

##### total\_items

```ts
total_items: number;
```

The total number of meeting rooms across all pages.

***

### MeetingRoomParams

```ts
type MeetingRoomParams = object;
```

Defined in: [meetings/lib/types/meetingRoomParams.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/meetingRoomParams.ts#L4)

Represents parameters for querying meeting rooms.

#### Type declaration

##### endId?

```ts
optional endId: string;
```

The ending identifier for filtering meeting rooms.

##### pageSize?

```ts
optional pageSize: number;
```

The maximum number of items to retrieve per page.

##### startId?

```ts
optional startId: string;
```

The starting identifier for filtering meeting rooms.

***

### MeetingRoomResponse

```ts
type MeetingRoomResponse = object & APILinks & Omit<MeetingRoom, 
  | "displayName"
  | "recordingOptions"
  | "meetingCode"
  | "isAvailable"
  | "themeId"
  | "createdAt"
  | "expiresAt"
  | "expireAfterUse"
  | "joinApprovalLevel"
  | "initialJoinOptions"
  | "callbackUrls"
  | "availableFeatures"
| "uiSettings">;
```

Defined in: [meetings/lib/types/response/meetingRoomResponse.ts:117](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/meetingRoomResponse.ts#L117)

Represents the response structure for a meeting room.

#### Type declaration

##### \_links?

```ts
optional _links: object;
```

Links for guest and host URLs to join the meeting room.

###### \_links.guest\_url

```ts
_links.guest_url: APILink;
```

###### \_links.host\_url

```ts
_links.host_url: APILink;
```

##### available\_features

```ts
available_features: AvailableFeaturesResponse;
```

Available features in the meeting room's user interface.

##### callback\_urls

```ts
callback_urls: CallbackUrlsResponse;
```

Callback URLs for events related to the room.

##### created\_at

```ts
created_at: string;
```

The time when the meeting room was created, expressed in ISO 8601 format.

##### display\_name

```ts
display_name: string;
```

The display name of the meeting room.

##### expire\_after\_use

```ts
expire_after_use: string;
```

Indicates whether to expire the room after a session ends.

##### expires\_at

```ts
expires_at: string;
```

The time for when the room will expire, expressed in ISO 8601 format.

##### initial\_join\_options

```ts
initial_join_options: InitialJoinOptionsResponse;
```

Default options for participants joining the room.

##### is\_available

```ts
is_available: boolean;
```

Indicates whether the meeting room is available.

##### join\_approval\_level

```ts
join_approval_level: JoinType;
```

The level of approval needed to join the meeting in the room.

##### meeting\_code

```ts
meeting_code: string;
```

The meeting PIN.

##### recording\_options

```ts
recording_options: RecordingOptionsResponse;
```

Recording options for the meeting room.

##### theme\_id

```ts
theme_id: string;
```

The theme UUID associated with the meeting room.

##### ui\_settings

```ts
ui_settings: UiSettingsResponse;
```

User interface settings for the meeting room.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### Recording

```ts
type Recording = object;
```

Defined in: [meetings/lib/types/recording.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/recording.ts#L6)

Represents a recording with associated properties.

#### Type declaration

##### endedAt

```ts
endedAt: string;
```

The date and time when the recording ended.

##### id

```ts
id: string;
```

The unique identifier for the recording.

##### sessionId

```ts
sessionId: string;
```

The unique identifier for the session associated with the recording.

##### startedAt

```ts
startedAt: string;
```

The date and time when the recording started.

##### status

```ts
status: RecordingStatus;
```

The status of the recording.

##### url

```ts
url: string;
```

The URL where the recording can be accessed.

***

### RecordingEnded

```ts
type RecordingEnded = object;
```

Defined in: [meetings/lib/types/events/recordingEndedEvent.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingEndedEvent.ts#L11)

Represents an event for recording ended.

#### Type declaration

##### duration

```ts
duration: number;
```

The duration of the recording in seconds.

##### ended\_at

```ts
ended_at: string;
```

The date and time when the recording ended.

##### event

```ts
event: RECORDING_ENDED;
```

The type of event, which is 'recording:ended'.

##### recording\_id

```ts
recording_id: string;
```

The unique identifier for the recording.

##### session\_id

```ts
session_id: string;
```

The unique identifier for the session associated with the recording.

##### started\_at

```ts
started_at: string;
```

The date and time when the recording started.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

***

### RecordingOptions

```ts
type RecordingOptions = object;
```

Defined in: [meetings/lib/types/recordingOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/recordingOptions.ts#L4)

Represents options for recording a meeting.

#### Type declaration

##### autoRecord

```ts
autoRecord: boolean;
```

Indicates whether recording should be automatically started for all sessions.

##### recordOnlyOwner

```ts
recordOnlyOwner: boolean;
```

Indicates whether recording should be limited to the owner's screen or any shared screen.

***

### RecordingOptionsResponse

```ts
type RecordingOptionsResponse = object;
```

Defined in: [meetings/lib/types/response/meetingRoomResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/meetingRoomResponse.ts#L12)

Represents recording options for a meeting room.

#### Type declaration

##### auto\_record

```ts
auto_record: boolean;
```

Indicates whether to automatically record all sessions in this room.

##### record\_owner\_only

```ts
record_owner_only: boolean;
```

Indicates whether to record only the owner's screen or any shared screen during video.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### RecordingReady

```ts
type RecordingReady = object;
```

Defined in: [meetings/lib/types/events/recordingReadyEvent.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingReadyEvent.ts#L11)

Represents an event type for recording readiness.

#### Type declaration

##### duration

```ts
duration: number;
```

The duration of the recording in seconds.

##### ended\_at

```ts
ended_at: string;
```

The date and time when the recording ended.

##### event

```ts
event: RECORDING_READY;
```

The type of event, which is 'recording:ready'.

##### recording\_id

```ts
recording_id: string;
```

The unique identifier for the recording.

##### room\_id

```ts
room_id: string;
```

The unique identifier for the room associated with the recording.

##### session\_id

```ts
session_id: string;
```

The unique identifier for the session associated with the recording.

##### started\_at

```ts
started_at: string;
```

The date and time when the recording started.

##### url

```ts
url: string;
```

The URL where the recording can be accessed.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

***

### RecordingResponse

```ts
type RecordingResponse = object;
```

Defined in: [meetings/lib/types/response/recordingResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/recordingResponse.ts#L11)

Represents a response for a recording.

#### Type declaration

##### \_links

```ts
_links: object;
```

Links for accessing the recording URL.

###### \_links.url

```ts
_links.url: APILink;
```

The URL to access the recording.

##### ended\_at

```ts
ended_at: string;
```

The date when the recording ended, expressed in ISO 8601 format.

##### id

```ts
id: string;
```

The ID of the recording.

##### session\_id

```ts
session_id: string;
```

The session ID corresponding to the recording.

##### started\_at

```ts
started_at: string;
```

The date when the recording started, expressed in ISO 8601 format.

##### status

```ts
status: RecordingStatus;
```

The current status of the recording.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### RecordingResponsePage

```ts
type RecordingResponsePage = object;
```

Defined in: [meetings/lib/types/response/recordingResponsePage.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/recordingResponsePage.ts#L6)

Represents a response page containing an array of recording responses.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

An object containing an array of recording responses embedded within the page.

###### \_embedded.recordings

```ts
_embedded.recordings: RecordingResponse[];
```

An array of recording responses.

***

### RecordingStarted

```ts
type RecordingStarted = object;
```

Defined in: [meetings/lib/types/events/recordingStartedEvent.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/recordingStartedEvent.ts#L11)

Represents an event for recording started.

#### Type declaration

##### event

```ts
event: RECORDING_STARTED;
```

The type of event, which is 'recording:started'.

##### recording\_id

```ts
recording_id: string;
```

The unique identifier for the recording.

##### session\_id

```ts
session_id: string;
```

The unique identifier for the session associated with the recording.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

***

### RoomCallbackURLS

```ts
type RoomCallbackURLS = object;
```

Defined in: [meetings/lib/types/roomCallbackURLS.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/roomCallbackURLS.ts#L4)

Represents callback URLs for various room-related events.

#### Type declaration

##### recordingsCallbackUrl

```ts
recordingsCallbackUrl: string;
```

The callback URL for recordings events.

##### roomsCallbackUrl

```ts
roomsCallbackUrl: string;
```

The callback URL for rooms events.

##### sessionsCallbackUrl

```ts
sessionsCallbackUrl: string;
```

The callback URL for sessions events.

***

### RoomExpired

```ts
type RoomExpired = object;
```

Defined in: [meetings/lib/types/events/roomExpiredEvent.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/roomExpiredEvent.ts#L11)

Represents an event for a room expiration.

#### Type declaration

##### created\_at

```ts
created_at: string;
```

The date and time when the room was created, expressed in ISO 8601 format.

##### event

```ts
event: ROOM_EXPIRED;
```

The type of event, which is 'room:expired'.

##### expires\_at

```ts
expires_at: string;
```

The date and time when the room will expire, expressed in ISO 8601 format.
The value must be greater than 10 minutes from now.

##### room\_id

```ts
room_id: string;
```

The unique identifier for the room.

##### room\_type

```ts
room_type: MeetingType;
```

The type of meeting associated with the room.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

***

### SessionEnded

```ts
type SessionEnded = object;
```

Defined in: [meetings/lib/types/events/sessionEndedEvent.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionEndedEvent.ts#L11)

Represents an event for a session ending.

#### Type declaration

##### ended\_at

```ts
ended_at: string;
```

The date and time when the session ended.

##### event

```ts
event: SESSION_ENDED;
```

The type of event, which is 'session:ended'.

##### room\_id

```ts
room_id: string;
```

The unique identifier for the room associated with the session.

##### session\_id

```ts
session_id: string;
```

The unique identifier for the session.

##### started\_at

```ts
started_at: string;
```

The date and time when the session started.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

***

### SessionStarted

```ts
type SessionStarted = object;
```

Defined in: [meetings/lib/types/events/sessionStartedEvent.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/events/sessionStartedEvent.ts#L11)

Represents an event for a session starting.

#### Type declaration

##### event

```ts
event: SESSION_STARTED;
```

The type of event, which is 'session:started'.

##### room\_id

```ts
room_id: string;
```

The unique identifier for the room associated with the session.

##### session\_id

```ts
session_id: string;
```

The unique identifier for the session.

##### started\_at

```ts
started_at: string;
```

The date and time when the session started.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

***

### Theme

```ts
type Theme = object;
```

Defined in: [meetings/lib/types/theme.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/theme.ts#L6)

Represents a theme configuration for meeting rooms.

#### Type declaration

##### accountId?

```ts
optional accountId: string;
```

The application's account ID (ApiKey).

##### applicationId?

```ts
optional applicationId: string;
```

The application ID.

##### brandedFavicon?

```ts
optional brandedFavicon: string;
```

Favicon key in the storage system.

##### brandedFaviconUrl?

```ts
optional brandedFaviconUrl: string;
```

Favicon link.

##### brandImageColored?

```ts
optional brandImageColored: string;
```

Colored logo's key in the storage system.

##### brandImageColoredUrl?

```ts
optional brandImageColoredUrl: string;
```

Colored logo's link.

##### brandImageWhite?

```ts
optional brandImageWhite: string;
```

White logo's key in the storage system.

##### brandImageWhiteUrl?

```ts
optional brandImageWhiteUrl: string;
```

White logo's link.

##### brandText

```ts
brandText: string;
```

The text that will appear on the meeting homepage, in the case that there is no brand image.

##### domain?

```ts
optional domain: ThemeDomain;
```

The domain of the theme, which must be one of 'VCP' or 'VBC'.

##### mainColor

```ts
mainColor: string;
```

The main color that will be used for the meeting room.

##### shortCompanyUrl?

```ts
optional shortCompanyUrl: string;
```

The URL that will represent every meeting room with this theme. The value must be unique across Vonage.

##### themeId?

```ts
optional themeId: string;
```

The unique identifier for the theme.

##### themeName?

```ts
optional themeName: string;
```

The name of the theme (must be unique). If null, a UUID will automatically be generated.

***

### ThemeResponse

```ts
type ThemeResponse = Theme;
```

Defined in: [meetings/lib/types/response/themeResponse.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/themeResponse.ts#L3)

***

### UiSettingsResponse

```ts
type UiSettingsResponse = object;
```

Defined in: [meetings/lib/types/response/meetingRoomResponse.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/meetingRoomResponse.ts#L103)

Represents user interface settings for a meeting room.

#### Type declaration

##### language

```ts
language: RoomLanguage;
```

The desired language of the user interface.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### UrlResponse

```ts
type UrlResponse = object;
```

Defined in: [meetings/lib/types/response/urlResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/40cfa577c1669eeaf53fec439337cc1aa7611572/packages/meetings/lib/types/response/urlResponse.ts#L11)

Represents a response containing URL and associated fields for an image.

#### Type declaration

##### fields

```ts
fields: object;
```

Fields related to the image URL.

###### fields.bucket

```ts
fields.bucket: string;
```

The bucket where the image is stored.

###### fields.Content-Type

```ts
fields.Content-Type: "image/png";
```

The content type of the image, typically 'image/png'.

###### fields.key

```ts
fields.key: string;
```

The key associated with the image.

###### fields.logoType

```ts
fields.logoType: LogoType;
```

The logo type of the image.

###### fields.Policy

```ts
fields.Policy: string;
```

The policy associated with image access.

###### fields.X-Amz-Algorithm

```ts
fields.X-Amz-Algorithm: string;
```

The AWS S3 algorithm used for access.

###### fields.X-Amz-Credential

```ts
fields.X-Amz-Credential: string;
```

The AWS S3 credential for access.

###### fields.X-Amz-Date

```ts
fields.X-Amz-Date: string;
```

The date associated with the image access.

###### fields.X-Amz-Security-Token

```ts
fields.X-Amz-Security-Token: string;
```

The security token for AWS access.

###### fields.X-Amz-Signature

```ts
fields.X-Amz-Signature: string;
```

The AWS S3 signature for image access.

##### url

```ts
url: string;
```

The URL for the image.

#### Remarks

Uploading a theme requires fetching a singed URL form AWS. The SDK handles
this process for you so there should be no need to use the type. It is included
for convenience.
