**Vonage Meetings** • **Docs**

***

[Documentation](../README.md) / Vonage Meetings

# Vonage Meetings SDK for Node.js

![GitHub Workflow Status (branch)](https://img.shields.io/github/workflow/status/vonage/vonage-node-sdk/Vonage/3.x?logo=github&style=flat-square&label=Workflow%20Build)
[![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk)
![Latest Release](https://img.shields.io/npm/v/@vonage/meetings)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md)
[![License](https://img.shields.io/npm/l/@vonage/meetings?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Meetings SDK for Node.js for use with
[Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage
account. Sign up [for free at vonage.com][signup].

We recommend using this package as part of the overall [
`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk).

For full API documentation refer to [developer.nexmo.com](https://developer.nexmo.com/).

* [Installation](#installation)
* [Usage](#using-the-vonage-number-sdk)
* [Theme Files](#uploading-theme-images)
* [Promises](#promises)
* [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [
`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk).
Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the
Meetings API.

### With NPM

```bash
npm install @vonage/meetings
```

### With Yarn

```bash
yarn add @vonage/meetings
```

## Using the Vonage Meetings SDK

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it
as the `meetings` property off of the client that you instantiate.

```js
const { Vonage, Auth } = require('@vonage/server-sdk');

const credentials = new Auth({
    apiKey: API_KEY,
    apiSecret: API_SECRET
});
const options = {};
const vonage = new Vonage(credentials, options);

(async () =>{
  for await (const room of vonage.meetings.getRooms()) {
    console.log(room);
  }
})();

```

### Standalone

The SDK can be used standalone from the main
[Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if
you only need to use the Meetings API. All you need to do is
`require('@vonage/meetings')`, and use the returned object to create your own
client.

```js
const { Auth } = require('@vonage/auth');
const { Meetings } = require('@vonage/meetings');

const credentials = new Auth({
    apiKey: API_KEY,
    apiSecret: API_SECRET
});
const options = {};

const meetingsClient = new Meetings(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/tree/3.x/readme/packages/auth#options),
and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/tree/3.x/readme/packages/server-client#options)

## Uploading theme images

The SDK will handle all the steps for uploading images to your theme. All you need to do is pass in the `themeId`, `logoType` and the path the image file:

```js
const { Auth } = require('@vonage/auth');
const { Meetings, LogoType } = require('@vonage/meetings');

const credentials = new Auth({
    apiKey: API_KEY,
    apiSecret: API_SECRET
});
const options = {};

const meetingsClient = new Meetings(credentials, options);

(async () => {
	await meetingsClient.uploadIcon('my-theme', LogoType.WHITE, '/path/to/image.png'),
})()
```

For more information see [Uploading Icons and Logos](https://developer.vonage.com/en/meetings/code-snippets/theme-management#uploading-icons-and-logos)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either
resolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.meetings.getRoom(roomId);

vonage.meetings.getRoom(roomId)
  .then(resp => console.log(resp))
  .catch(err => console.error(err));
```

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: ../../LICENSE.txt

## Enumerations

### EventType

Enum representing different event types.

#### Enumeration Members

##### RECORDING\_ENDED

> **RECORDING\_ENDED**: `"recording:ended"`

Event type for the end of recording.

###### Source

[meetings/lib/enums/eventTypes.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/eventTypes.ts#L28)

##### RECORDING\_READY

> **RECORDING\_READY**: `"recording:ready"`

Event type for a recording that is ready.

###### Source

[meetings/lib/enums/eventTypes.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/eventTypes.ts#L33)

##### RECORDING\_STARTED

> **RECORDING\_STARTED**: `"recording:started"`

Event type for the start of recording.

###### Source

[meetings/lib/enums/eventTypes.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/eventTypes.ts#L23)

##### ROOM\_EXPIRED

> **ROOM\_EXPIRED**: `"room:expired"`

Event type for a room that has expired.

###### Source

[meetings/lib/enums/eventTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/eventTypes.ts#L8)

##### SESSION\_ENDED

> **SESSION\_ENDED**: `"session:ended"`

Event type for the end of a session.

###### Source

[meetings/lib/enums/eventTypes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/eventTypes.ts#L18)

##### SESSION\_PARTICIPANT\_JOINED

> **SESSION\_PARTICIPANT\_JOINED**: `"session:participant:joined"`

Event type for a participant joining a session.

###### Source

[meetings/lib/enums/eventTypes.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/eventTypes.ts#L38)

##### SESSION\_PARTICIPANT\_LEFT

> **SESSION\_PARTICIPANT\_LEFT**: `"session:participant:left"`

Event type for a participant leaving a session.

###### Source

[meetings/lib/enums/eventTypes.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/eventTypes.ts#L43)

##### SESSION\_STARTED

> **SESSION\_STARTED**: `"session:started"`

Event type for the start of a session.

###### Source

[meetings/lib/enums/eventTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/eventTypes.ts#L13)

***

### JoinType

Enum representing different join approval levels for a meeting room.

#### Enumeration Members

##### AFTER\_OWNER\_ONLY

> **AFTER\_OWNER\_ONLY**: `"after_owner_only"`

Participants can join only after the owner has joined.

###### Source

[meetings/lib/enums/joinType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/joinType.ts#L13)

##### EXPLICIT\_APPROVAL

> **EXPLICIT\_APPROVAL**: `"explicit_approval"`

Participants need explicit approval from the host to join.

###### Source

[meetings/lib/enums/joinType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/joinType.ts#L18)

##### NONE

> **NONE**: `"none"`

No approval is required for participants to join.

###### Source

[meetings/lib/enums/joinType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/joinType.ts#L8)

***

### LogoType

Enum representing different types of logos.

#### Enumeration Members

##### COLORED

> **COLORED**: `"colored"`

Colored logo.

###### Source

[meetings/lib/enums/logoType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/logoType.ts#L13)

##### FAVICON

> **FAVICON**: `"favicon"`

Favicon logo.

###### Source

[meetings/lib/enums/logoType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/logoType.ts#L18)

##### WHITE

> **WHITE**: `"white"`

White logo.

###### Source

[meetings/lib/enums/logoType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/logoType.ts#L8)

***

### MeetingType

Enum representing different types of meetings.

#### Enumeration Members

##### INSTANT

> **INSTANT**: `"instant"`

Instant meeting type.
An instant meeting is active for a limited duration.

###### Source

[meetings/lib/enums/meetingType.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/meetingType.ts#L9)

##### LONG\_TERM

> **LONG\_TERM**: `"long_term"`

Long-term meeting type.
A long-term meeting can last for an extended period.

###### Source

[meetings/lib/enums/meetingType.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/meetingType.ts#L15)

***

### MicrophoneSate

Enum representing different states for a microphone.

#### Enumeration Members

##### DEFAULT

> **DEFAULT**: `"default"`

Default microphone state.

###### Source

[meetings/lib/enums/microphoneState.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/microphoneState.ts#L18)

##### OFF

> **OFF**: `"off"`

Microphone is turned off.

###### Source

[meetings/lib/enums/microphoneState.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/microphoneState.ts#L13)

##### ON

> **ON**: `"on"`

Microphone is turned on.

###### Source

[meetings/lib/enums/microphoneState.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/microphoneState.ts#L8)

***

### RecordingStatus

Enum representing different recording statuses.

#### Enumeration Members

##### PAUSED

> **PAUSED**: `"paused"`

Recording is paused.

###### Source

[meetings/lib/enums/recordingStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/recordingStatus.ts#L18)

##### STARTED

> **STARTED**: `"started"`

Recording has started.

###### Source

[meetings/lib/enums/recordingStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/recordingStatus.ts#L8)

##### STOPPED

> **STOPPED**: `"stopped"`

Recording has stopped.

###### Source

[meetings/lib/enums/recordingStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/recordingStatus.ts#L13)

##### UPLOADED

> **UPLOADED**: `"uploaded"`

Recording has been uploaded.

###### Source

[meetings/lib/enums/recordingStatus.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/recordingStatus.ts#L23)

***

### RoomLanguage

Enum representing different room languages.

#### Enumeration Members

##### DEFAULT

> **DEFAULT**: `"default"`

Default language for the room.

###### Source

[meetings/lib/enums/roomLanguage.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/roomLanguage.ts#L8)

##### EN

> **EN**: `"en"`

English language.

###### Source

[meetings/lib/enums/roomLanguage.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/roomLanguage.ts#L13)

##### ES

> **ES**: `"es"`

Spanish language.

###### Source

[meetings/lib/enums/roomLanguage.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/roomLanguage.ts#L23)

##### HE

> **HE**: `"he"`

Hebrew language.

###### Source

[meetings/lib/enums/roomLanguage.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/roomLanguage.ts#L18)

##### IT

> **IT**: `"it"`

Italian language.

###### Source

[meetings/lib/enums/roomLanguage.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/roomLanguage.ts#L33)

##### PT

> **PT**: `"pt"`

Portuguese language.

###### Source

[meetings/lib/enums/roomLanguage.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/roomLanguage.ts#L28)

***

### ThemeDomain

Enum representing different theme domains.

#### Enumeration Members

##### VBC

> **VBC**: `"VBC"`

Theme domain for Vonage Business Communications

###### Source

[meetings/lib/enums/themeDomain.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/themeDomain.ts#L13)

##### VCP

> **VCP**: `"VCP"`

Theme domain for Vonage Cloud Platform

###### Source

[meetings/lib/enums/themeDomain.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/enums/themeDomain.ts#L8)

## Classes

### Meetings

Client class to interact with the Meetings API to create and manage meeting rooms.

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

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Meetings()

> **new Meetings**(`credentials`, `options`?): [`Meetings`](README.md#meetings)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Meetings`](README.md#meetings)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`constructor`](../Vonage%20Server%20Client/README.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Properties

##### FORM\_BOUNDARY

> **FORM\_BOUNDARY**: `string` = `'-------------------------Vonage-Node_SDK'`

Used to keep the form boundary consistent when uploading files

###### Source

[meetings/lib/meetings.ts:87](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L87)

##### ROOM\_WRITE\_KEYS

> **ROOM\_WRITE\_KEYS**: `string`[]

List of properties from the room that can be written

###### Source

[meetings/lib/meetings.ts:92](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L92)

##### THEME\_WRITE\_KEYS

> **THEME\_WRITE\_KEYS**: `string`[]

List of properties from the theme that can be written

###### Source

[meetings/lib/meetings.ts:114](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L114)

##### auth

> `protected` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`auth`](../Vonage%20Server%20Client/README.md#auth)

###### Source

server-client/dist/client.d.ts:19

##### authType

> **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[meetings/lib/meetings.ts:82](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L82)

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

##### \_getIconUploadUrl()

> `protected` **\_getIconUploadUrl**(`logo`): `Promise`\<[`UrlResponse`](README.md#urlresponse)\>

Retrieves the URL for uploading an icon (logo) to the specified LogoType.

###### Parameters

• **logo**: [`LogoType`](README.md#logotype)

The LogoType for which the upload URL is requested.

###### Returns

`Promise`\<[`UrlResponse`](README.md#urlresponse)\>

A promise that resolves to the URLResponse containing the upload URL and fields.

###### Throws

If the upload URL retrieval fails or encounters an error.

###### Source

[meetings/lib/meetings.ts:765](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L765)

##### \_uploadToAws()

> `protected` **\_uploadToAws**(`urlResponse`, `logoFile`): `Promise`\<`true`\>

Uploads a file to an AWS S3 bucket using the provided URL and fields.

###### Parameters

• **urlResponse**: [`UrlResponse`](README.md#urlresponse)

The URL and fields required for the AWS S3 upload.

• **logoFile**: `string`

The file path of the file to upload.

###### Returns

`Promise`\<`true`\>

A promise that resolves to `true` when the file is successfully uploaded to AWS S3.

###### Throws

If the upload fails or encounters an error.

###### Source

[meetings/lib/meetings.ts:722](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L722)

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

##### createRoom()

> **createRoom**(`room`): `Promise`\<[`MeetingRoom`](README.md#meetingroom)\>

Creates a new meeting room.

###### Parameters

• **room**: [`MeetingRoom`](README.md#meetingroom)

The meeting room object to create.

###### Returns

`Promise`\<[`MeetingRoom`](README.md#meetingroom)\>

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

###### Source

[meetings/lib/meetings.ts:245](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L245)

##### createTheme()

> **createTheme**(`theme`): `Promise`\<[`Theme`](README.md#theme)\>

Creates a new theme with the provided theme details.

###### Parameters

• **theme**: [`Theme`](README.md#theme)

The theme details to create.

###### Returns

`Promise`\<[`Theme`](README.md#theme)\>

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

###### Source

[meetings/lib/meetings.ts:496](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L496)

##### deleteRecording()

> **deleteRecording**(`recordingId`): `Promise`\<`void`\>

Deletes a recording by its ID.

###### Parameters

• **recordingId**: `string`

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

###### Source

[meetings/lib/meetings.ts:363](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L363)

##### deleteTheme()

> **deleteTheme**(`themeId`, `force`?): `Promise`\<`void`\>

Deletes a theme by its theme ID.

###### Parameters

• **themeId**: `string`

The ID of the theme to delete.

• **force?**: `boolean`= `false`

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

###### Source

[meetings/lib/meetings.ts:469](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L469)

##### getDialInNumbers()

> **getDialInNumbers**(): `AsyncGenerator`\<[`DialInNumber`](README.md#dialinnumber), `void` & [`DialInNumber`](README.md#dialinnumber), `undefined`\>

Retrieves a list of dial-in numbers.

###### Returns

`AsyncGenerator`\<[`DialInNumber`](README.md#dialinnumber), `void` & [`DialInNumber`](README.md#dialinnumber), `undefined`\>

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

###### Source

[meetings/lib/meetings.ts:386](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L386)

##### getRecording()

> **getRecording**(`recordingId`): `Promise`\<[`Recording`](README.md#recording)\>

Retrieves a recording by its ID.

###### Parameters

• **recordingId**: `string`

The ID of the recording to retrieve.

###### Returns

`Promise`\<[`Recording`](README.md#recording)\>

A promise that resolves to the recording.

###### Example

Get a recording by ID

```ts
const recording = await meetingsClient.getRecording('my-recording-id');
console.log(`Recording ${recording.id} started at ${recording.startedAt}`);
console.log(`Recording ${recording.id} ended at ${recording.endedAt}`);
```

###### Source

[meetings/lib/meetings.ts:306](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L306)

##### getRoom()

> **getRoom**(`roomId`): `Promise`\<[`MeetingRoom`](README.md#meetingroom)\>

Retrieves a meeting room by its ID.

###### Parameters

• **roomId**: `string`

The ID of the meeting room to retrieve.

###### Returns

`Promise`\<[`MeetingRoom`](README.md#meetingroom)\>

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

###### Source

[meetings/lib/meetings.ts:218](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L218)

##### getRoomPage()

> **getRoomPage**(`params`): `Promise`\<[`MeetingRoomPageResponse`](README.md#meetingroompageresponse)\>

Retrieves a page of meeting rooms based on the provided parameters.

###### Parameters

• **params**: [`MeetingRoomParams`](README.md#meetingroomparams)= `{}`

Optional parameters for pagination.

###### Returns

`Promise`\<[`MeetingRoomPageResponse`](README.md#meetingroompageresponse)\>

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

###### Source

[meetings/lib/meetings.ts:190](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L190)

##### getRooms()

> **getRooms**(`params`): `AsyncGenerator`\<[`MeetingRoom`](README.md#meetingroom), `void` & [`MeetingRoom`](README.md#meetingroom), `undefined`\>

Retrieves a list of meeting rooms until there are no more pages

###### Parameters

• **params**: [`MeetingRoomParams`](README.md#meetingroomparams)= `{}`

Optional parameters for pagination.

###### Returns

`AsyncGenerator`\<[`MeetingRoom`](README.md#meetingroom), `void` & [`MeetingRoom`](README.md#meetingroom), `undefined`\>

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

###### Source

[meetings/lib/meetings.ts:140](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L140)

##### getRoomsForTheme()

> **getRoomsForTheme**(`themeId`, `params`): `AsyncGenerator`\<[`MeetingRoom`](README.md#meetingroom), `void` & [`MeetingRoom`](README.md#meetingroom), `undefined`\>

Retrieves a list of meeting rooms associated with a specific theme. This will
keep calling the API until there are no more pages

###### Parameters

• **themeId**: `string`

The ID of the theme for which to retrieve meeting rooms.

• **params**: [`MeetingRoomParams`](README.md#meetingroomparams)= `{}`

Optional parameters to filter and paginate the results.

###### Returns

`AsyncGenerator`\<[`MeetingRoom`](README.md#meetingroom), `void` & [`MeetingRoom`](README.md#meetingroom), `undefined`\>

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

###### Source

[meetings/lib/meetings.ts:564](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L564)

##### getRoomsForThemePage()

> **getRoomsForThemePage**(`themeId`, `params`): `Promise`\<[`MeetingRoomPageResponse`](README.md#meetingroompageresponse)\>

Retrieves a page of meeting rooms associated with a specific theme.

###### Parameters

• **themeId**: `string`

The ID of the theme for which to retrieve meeting rooms.

• **params**: [`MeetingRoomParams`](README.md#meetingroomparams)= `{}`

Optional parameters to filter and paginate the results.

###### Returns

`Promise`\<[`MeetingRoomPageResponse`](README.md#meetingroompageresponse)\>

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

###### Source

[meetings/lib/meetings.ts:613](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L613)

##### getSessionRecordings()

> **getSessionRecordings**(`sessionId`): `AsyncGenerator`\<[`Recording`](README.md#recording), `void` & [`Recording`](README.md#recording), `undefined`\>

Retrieves recordings associated with a session by its ID until there are no
more recordings

###### Parameters

• **sessionId**: `string`

The ID of the session for which to retrieve recordings.

###### Returns

`AsyncGenerator`\<[`Recording`](README.md#recording), `void` & [`Recording`](README.md#recording), `undefined`\>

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

###### Source

[meetings/lib/meetings.ts:335](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L335)

##### getTheme()

> **getTheme**(`themeId`): `Promise`\<[`Theme`](README.md#theme)\>

Retrieves a theme by its theme ID.

###### Parameters

• **themeId**: `string`

The ID of the theme to retrieve.

###### Returns

`Promise`\<[`Theme`](README.md#theme)\>

A Promise that resolves to the retrieved theme.

###### Example

Get a theme by ID

```ts
const theme = await meetingsClient.getTheme('my-theme-id');
console.log(`Theme ${theme.themeName} has ID ${theme.id}`);
```

###### Source

[meetings/lib/meetings.ts:446](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L446)

##### getThemes()

> **getThemes**(): `AsyncGenerator`\<[`Theme`](README.md#theme), `void` & [`Theme`](README.md#theme), `undefined`\>

Retrieves a list of themes.

###### Returns

`AsyncGenerator`\<[`Theme`](README.md#theme), `void` & [`Theme`](README.md#theme), `undefined`\>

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

###### Source

[meetings/lib/meetings.ts:419](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L419)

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

##### setDefaultTheme()

> **setDefaultTheme**(`themeId`): `Promise`\<`true`\>

Sets the default theme for the application.

###### Parameters

• **themeId**: `string`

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

###### Source

[meetings/lib/meetings.ts:639](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L639)

##### updateRoom()

> **updateRoom**(`roomId`, `room`): `Promise`\<[`MeetingRoom`](README.md#meetingroom)\>

Updates an existing meeting room.

###### Parameters

• **roomId**: `string`

The ID of the meeting room to update.

• **room**: [`MeetingRoom`](README.md#meetingroom)

The meeting room object with updated information.

###### Returns

`Promise`\<[`MeetingRoom`](README.md#meetingroom)\>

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

###### Source

[meetings/lib/meetings.ts:277](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L277)

##### updateTheme()

> **updateTheme**(`themeId`, `theme`): `Promise`\<[`Theme`](README.md#theme)\>

Updates an existing theme with the provided theme details.

###### Parameters

• **themeId**: `string`

The ID of the theme to update.

• **theme**: [`Theme`](README.md#theme)

The updated theme details.

###### Returns

`Promise`\<[`Theme`](README.md#theme)\>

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

###### Source

[meetings/lib/meetings.ts:528](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L528)

##### uploadIcon()

> **uploadIcon**(`themeId`, `logo`, `logoFile`): `Promise`\<`true`\>

Uploads an icon (logo) to a theme.

###### Parameters

• **themeId**: `string`

The ID of the theme to which the icon will be attached.

• **logo**: [`LogoType`](README.md#logotype)

The type of logo to upload (e.g., LogoType.WHITE, LogoType.COLORED).

• **logoFile**: `string`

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

###### Source

[meetings/lib/meetings.ts:676](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/meetings.ts#L676)

## Interfaces

### ~~RecordingEndedInterface~~

#### Deprecated

Exported as interface in error. Please use RecordingEnded

#### Extends

- [`RecordingEnded`](README.md#recordingended)

#### Properties

##### ~~duration~~

> **duration**: `number`

The duration of the recording in seconds.

###### Inherited from

`RecordingEnded.duration`

###### Source

[meetings/lib/types/events/recordingEndedEvent.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingEndedEvent.ts#L39)

##### ~~ended\_at~~

> **ended\_at**: `string`

The date and time when the recording ended.

###### Inherited from

`RecordingEnded.ended_at`

###### Source

[meetings/lib/types/events/recordingEndedEvent.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingEndedEvent.ts#L34)

##### ~~event~~

> **event**: [`RECORDING_ENDED`](README.md#recording_ended)

The type of event, which is 'recording:ended'.

###### Inherited from

`RecordingEnded.event`

###### Source

[meetings/lib/types/events/recordingEndedEvent.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingEndedEvent.ts#L14)

##### ~~recording\_id~~

> **recording\_id**: `string`

The unique identifier for the recording.

###### Inherited from

`RecordingEnded.recording_id`

###### Source

[meetings/lib/types/events/recordingEndedEvent.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingEndedEvent.ts#L19)

##### ~~session\_id~~

> **session\_id**: `string`

The unique identifier for the session associated with the recording.

###### Inherited from

`RecordingEnded.session_id`

###### Source

[meetings/lib/types/events/recordingEndedEvent.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingEndedEvent.ts#L24)

##### ~~started\_at~~

> **started\_at**: `string`

The date and time when the recording started.

###### Inherited from

`RecordingEnded.started_at`

###### Source

[meetings/lib/types/events/recordingEndedEvent.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingEndedEvent.ts#L29)

***

### ~~RecordingReadyInterface~~

#### Deprecated

Exported as interface in error. Please use RecordingReady

#### Extends

- [`RecordingReady`](README.md#recordingready)

#### Properties

##### ~~duration~~

> **duration**: `number`

The duration of the recording in seconds.

###### Inherited from

`RecordingReady.duration`

###### Source

[meetings/lib/types/events/recordingReadyEvent.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingReadyEvent.ts#L44)

##### ~~ended\_at~~

> **ended\_at**: `string`

The date and time when the recording ended.

###### Inherited from

`RecordingReady.ended_at`

###### Source

[meetings/lib/types/events/recordingReadyEvent.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingReadyEvent.ts#L39)

##### ~~event~~

> **event**: [`RECORDING_READY`](README.md#recording_ready)

The type of event, which is 'recording:ready'.

###### Inherited from

`RecordingReady.event`

###### Source

[meetings/lib/types/events/recordingReadyEvent.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingReadyEvent.ts#L14)

##### ~~recording\_id~~

> **recording\_id**: `string`

The unique identifier for the recording.

###### Inherited from

`RecordingReady.recording_id`

###### Source

[meetings/lib/types/events/recordingReadyEvent.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingReadyEvent.ts#L19)

##### ~~room\_id~~

> **room\_id**: `string`

The unique identifier for the room associated with the recording.

###### Inherited from

`RecordingReady.room_id`

###### Source

[meetings/lib/types/events/recordingReadyEvent.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingReadyEvent.ts#L29)

##### ~~session\_id~~

> **session\_id**: `string`

The unique identifier for the session associated with the recording.

###### Inherited from

`RecordingReady.session_id`

###### Source

[meetings/lib/types/events/recordingReadyEvent.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingReadyEvent.ts#L24)

##### ~~started\_at~~

> **started\_at**: `string`

The date and time when the recording started.

###### Inherited from

`RecordingReady.started_at`

###### Source

[meetings/lib/types/events/recordingReadyEvent.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingReadyEvent.ts#L34)

##### ~~url~~

> **url**: `string`

The URL where the recording can be accessed.

###### Inherited from

`RecordingReady.url`

###### Source

[meetings/lib/types/events/recordingReadyEvent.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingReadyEvent.ts#L49)

***

### ~~RecordingStartedInterface~~

#### Deprecated

Exported as interface in error. Please use RecordingStarted

#### Extends

- [`RecordingStarted`](README.md#recordingstarted)

#### Properties

##### ~~event~~

> **event**: [`RECORDING_STARTED`](README.md#recording_started)

The type of event, which is 'recording:started'.

###### Inherited from

`RecordingStarted.event`

###### Source

[meetings/lib/types/events/recordingStartedEvent.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingStartedEvent.ts#L14)

##### ~~recording\_id~~

> **recording\_id**: `string`

The unique identifier for the recording.

###### Inherited from

`RecordingStarted.recording_id`

###### Source

[meetings/lib/types/events/recordingStartedEvent.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingStartedEvent.ts#L19)

##### ~~session\_id~~

> **session\_id**: `string`

The unique identifier for the session associated with the recording.

###### Inherited from

`RecordingStarted.session_id`

###### Source

[meetings/lib/types/events/recordingStartedEvent.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingStartedEvent.ts#L24)

***

### ~~RoomExpiredInterface~~

#### Deprecated

Exported as interface in error. Please use RoomExpired

#### Extends

- [`RoomExpired`](README.md#roomexpired)

#### Properties

##### ~~created\_at~~

> **created\_at**: `string`

The date and time when the room was created, expressed in ISO 8601 format.

###### Inherited from

`RoomExpired.created_at`

###### Source

[meetings/lib/types/events/roomExpiredEvent.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/roomExpiredEvent.ts#L35)

##### ~~event~~

> **event**: [`ROOM_EXPIRED`](README.md#room_expired)

The type of event, which is 'room:expired'.

###### Inherited from

`RoomExpired.event`

###### Source

[meetings/lib/types/events/roomExpiredEvent.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/roomExpiredEvent.ts#L14)

##### ~~expires\_at~~

> **expires\_at**: `string`

The date and time when the room will expire, expressed in ISO 8601 format.
The value must be greater than 10 minutes from now.

###### Inherited from

`RoomExpired.expires_at`

###### Source

[meetings/lib/types/events/roomExpiredEvent.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/roomExpiredEvent.ts#L30)

##### ~~room\_id~~

> **room\_id**: `string`

The unique identifier for the room.

###### Inherited from

`RoomExpired.room_id`

###### Source

[meetings/lib/types/events/roomExpiredEvent.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/roomExpiredEvent.ts#L19)

##### ~~room\_type~~

> **room\_type**: [`MeetingType`](README.md#meetingtype)

The type of meeting associated with the room.

###### Inherited from

`RoomExpired.room_type`

###### Source

[meetings/lib/types/events/roomExpiredEvent.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/roomExpiredEvent.ts#L24)

***

### ~~SessionEndedInterface~~

#### Deprecated

Exported as interface in error. Please use SessionEnded

#### Extends

- [`SessionEnded`](README.md#sessionended)

#### Properties

##### ~~ended\_at~~

> **ended\_at**: `string`

The date and time when the session ended.

###### Inherited from

`SessionEnded.ended_at`

###### Source

[meetings/lib/types/events/sessionEndedEvent.ts:34](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionEndedEvent.ts#L34)

##### ~~event~~

> **event**: [`SESSION_ENDED`](README.md#session_ended)

The type of event, which is 'session:ended'.

###### Inherited from

`SessionEnded.event`

###### Source

[meetings/lib/types/events/sessionEndedEvent.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionEndedEvent.ts#L14)

##### ~~room\_id~~

> **room\_id**: `string`

The unique identifier for the room associated with the session.

###### Inherited from

`SessionEnded.room_id`

###### Source

[meetings/lib/types/events/sessionEndedEvent.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionEndedEvent.ts#L24)

##### ~~session\_id~~

> **session\_id**: `string`

The unique identifier for the session.

###### Inherited from

`SessionEnded.session_id`

###### Source

[meetings/lib/types/events/sessionEndedEvent.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionEndedEvent.ts#L19)

##### ~~started\_at~~

> **started\_at**: `string`

The date and time when the session started.

###### Inherited from

`SessionEnded.started_at`

###### Source

[meetings/lib/types/events/sessionEndedEvent.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionEndedEvent.ts#L29)

***

### ~~SessionStartedInterface~~

#### Deprecated

Exported as interface in error. Please use SessionStarted

#### Extends

- [`SessionStarted`](README.md#sessionstarted)

#### Properties

##### ~~event~~

> **event**: [`SESSION_STARTED`](README.md#session_started)

The type of event, which is 'session:started'.

###### Inherited from

`SessionStarted.event`

###### Source

[meetings/lib/types/events/sessionStartedEvent.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionStartedEvent.ts#L14)

##### ~~room\_id~~

> **room\_id**: `string`

The unique identifier for the room associated with the session.

###### Inherited from

`SessionStarted.room_id`

###### Source

[meetings/lib/types/events/sessionStartedEvent.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionStartedEvent.ts#L24)

##### ~~session\_id~~

> **session\_id**: `string`

The unique identifier for the session.

###### Inherited from

`SessionStarted.session_id`

###### Source

[meetings/lib/types/events/sessionStartedEvent.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionStartedEvent.ts#L19)

##### ~~started\_at~~

> **started\_at**: `string`

The date and time when the session started.

###### Inherited from

`SessionStarted.started_at`

###### Source

[meetings/lib/types/events/sessionStartedEvent.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionStartedEvent.ts#L29)

## Type Aliases

### AvailableFeatures

> **AvailableFeatures**: `object`

Represents available features for a meeting room.

#### Type declaration

##### isCaptionsAvailable?

> `optional` **isCaptionsAvailable**: `boolean`

Indicates if captions are available in the UI.

##### isChatAvailable?

> `optional` **isChatAvailable**: `boolean`

Indicates if chat feature is available in the UI.

##### isLocaleSwitcherAvailable?

> `optional` **isLocaleSwitcherAvailable**: `boolean`

Indicates if the locale switcher is available in the UI.

##### isRecordingAvailable?

> `optional` **isRecordingAvailable**: `boolean`

Indicates if recording feature is available in the UI.

##### isWhiteboardAvailable?

> `optional` **isWhiteboardAvailable**: `boolean`

Indicates if whiteboard feature is available in the UI.

#### Source

[meetings/lib/types/availableFeatures.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/availableFeatures.ts#L4)

***

### AvailableFeaturesResponse

> **AvailableFeaturesResponse**: `object`

Represents available features in the user interface of a meeting room.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### is\_captions\_available

> **is\_captions\_available**: `boolean`

Determine if captions are available in the UI.

##### is\_chat\_available

> **is\_chat\_available**: `boolean`

Determine if the chat feature is available in the UI.

##### is\_locale\_switcher\_available

> **is\_locale\_switcher\_available**: `boolean`

Determine if the locale switcher is available in the UI.

##### is\_recording\_available

> **is\_recording\_available**: `boolean`

Determine if the recording feature is available in the UI.

##### is\_whiteboard\_available

> **is\_whiteboard\_available**: `boolean`

Determine if the whiteboard feature is available in the UI.

#### Source

[meetings/lib/types/response/meetingRoomResponse.ts:69](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/meetingRoomResponse.ts#L69)

***

### CallbackUrlsResponse

> **CallbackUrlsResponse**: `object`

Represents callback URLs for events related to a meeting room.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### recordings\_callback\_url

> **recordings\_callback\_url**: `string`

Callback URL for recordings events, overrides application-level recordings callback URL.

##### rooms\_callback\_url

> **rooms\_callback\_url**: `string`

Callback URL for rooms events, overrides application-level rooms callback URL.

##### sessions\_callback\_url

> **sessions\_callback\_url**: `string`

Callback URL for sessions events, overrides application-level sessions callback URL.

#### Source

[meetings/lib/types/response/meetingRoomResponse.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/meetingRoomResponse.ts#L45)

***

### DefaultThemeResponse

> **DefaultThemeResponse**: `object`

Represents the response containing default theme information.

#### Type declaration

##### account\_id

> **account\_id**: `string`

The account ID associated with the default theme.

##### application\_id

> **application\_id**: `string`

The application ID associated with the default theme.

##### default\_theme\_id

> **default\_theme\_id**: `string`

The ID of the default theme.

#### Source

[meetings/lib/types/response/defaultThemeResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/defaultThemeResponse.ts#L4)

***

### DialInNumber

> **DialInNumber**: `object`

Represents a dial-in number with associated information.

#### Type declaration

##### displayName

> **displayName**: `string`

The display name or label for the dial-in number.

##### locale

> **locale**: `string`

The locale or region associated with the dial-in number.

##### number

> **number**: `string`

The phone number for dialing in.

#### Source

[meetings/lib/types/dialInNumber.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/dialInNumber.ts#L4)

***

### InitialJoinOptionsResponse

> **InitialJoinOptionsResponse**: `object`

Represents the default options for participants when joining a meeting room.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### microphone\_state

> **microphone\_state**: [`MicrophoneSate`](README.md#microphonesate)

The default microphone state for users in the pre-join screen of this room.

#### Source

[meetings/lib/types/response/meetingRoomResponse.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/meetingRoomResponse.ts#L31)

***

### MeetingRoom

> **MeetingRoom**: `object`

Represents a meeting room with associated properties.

#### Type declaration

##### availableFeatures

> **availableFeatures**: [`AvailableFeatures`](README.md#availablefeatures)

Available features for the meeting room's user interface.

##### callbackUrls?

> `optional` **callbackUrls**: [`RoomCallbackURLS`](README.md#roomcallbackurls)

Callback URLs for various room-related events.

##### createdAt?

> `optional` **createdAt**: `string`

The date and time when the meeting room was created.

##### displayName

> **displayName**: `string`

The display name or label for the meeting room.

##### expireAfterUse?

> `optional` **expireAfterUse**: `boolean`

Indicates whether the room should expire after use (only relevant for long-term rooms).

##### expiresAt?

> `optional` **expiresAt**: `string`

The date and time when the meeting room will expire.

##### guestUrl?

> `optional` **guestUrl**: `string`

The URL for joining the meeting room as a guest.

##### hostUrl?

> `optional` **hostUrl**: `string`

The URL for joining the meeting room as a host.

##### id?

> `optional` **id**: `string`

The unique identifier for the meeting room.

##### initialJoinOptions?

> `optional` **initialJoinOptions**: `object`

Options for participants when they initially join the room.

##### initialJoinOptions.microphoneState?

> `optional` **microphoneState**: [`MicrophoneSate`](README.md#microphonesate)

The default microphone state for users in the pre-join screen of this room.

##### isAvailable?

> `optional` **isAvailable**: `boolean`

Indicates whether the meeting room is available for use.

##### joinApprovalLevel?

> `optional` **joinApprovalLevel**: [`JoinType`](README.md#jointype)

The level of approval needed to join the meeting in the room.

##### meetingCode?

> `optional` **meetingCode**: `string`

The meeting PIN number or code.

##### metadata?

> `optional` **metadata**: `string`

Additional metadata or information about the meeting room.

##### recordingOptions?

> `optional` **recordingOptions**: [`RecordingOptions`](README.md#recordingoptions-1)

Options related to recording meetings in the room.

##### themeId?

> `optional` **themeId**: `string`

The unique identifier for the theme associated with the meeting room.

##### type

> **type**: [`MeetingType`](README.md#meetingtype)

The type of meeting, which can be instant or long term.

##### uiSettings?

> `optional` **uiSettings**: `object`

User interface settings for the meeting room.

##### uiSettings.language?

> `optional` **language**: [`RoomLanguage`](README.md#roomlanguage)

The desired language of the UI.

#### Source

[meetings/lib/types/meetingRoom.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/meetingRoom.ts#L14)

***

### MeetingRoomPageResponse

> **MeetingRoomPageResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents the response for a page of meeting rooms.

#### Type declaration

##### \_embedded

> **\_embedded**: [`MeetingRoomResponse`](README.md#meetingroomresponse)[]

An array of meeting room responses embedded within the page.

##### page\_size

> **page\_size**: `number`

The number of meeting rooms on the page.

##### total\_items

> **total\_items**: `number`

The total number of meeting rooms across all pages.

#### Source

[meetings/lib/types/response/meetingRoomPageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/meetingRoomPageResponse.ts#L7)

***

### MeetingRoomParams

> **MeetingRoomParams**: `object`

Represents parameters for querying meeting rooms.

#### Type declaration

##### endId?

> `optional` **endId**: `string`

The ending identifier for filtering meeting rooms.

##### pageSize?

> `optional` **pageSize**: `number`

The maximum number of items to retrieve per page.

##### startId?

> `optional` **startId**: `string`

The starting identifier for filtering meeting rooms.

#### Source

[meetings/lib/types/meetingRoomParams.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/meetingRoomParams.ts#L4)

***

### MeetingRoomResponse

> **MeetingRoomResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks) & `Omit`\<[`MeetingRoom`](README.md#meetingroom), `"displayName"` \| `"recordingOptions"` \| `"meetingCode"` \| `"isAvailable"` \| `"themeId"` \| `"createdAt"` \| `"expiresAt"` \| `"expireAfterUse"` \| `"joinApprovalLevel"` \| `"initialJoinOptions"` \| `"callbackUrls"` \| `"availableFeatures"` \| `"uiSettings"`\>

Represents the response structure for a meeting room.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### \_links?

> `optional` **\_links**: `object`

Links for guest and host URLs to join the meeting room.

##### \_links.guest\_url

> **guest\_url**: [`APILink`](../Vonage%20Server%20Client/README.md#apilink)

##### \_links.host\_url

> **host\_url**: [`APILink`](../Vonage%20Server%20Client/README.md#apilink)

##### available\_features

> **available\_features**: [`AvailableFeaturesResponse`](README.md#availablefeaturesresponse)

Available features in the meeting room's user interface.

##### callback\_urls

> **callback\_urls**: [`CallbackUrlsResponse`](README.md#callbackurlsresponse)

Callback URLs for events related to the room.

##### created\_at

> **created\_at**: `string`

The time when the meeting room was created, expressed in ISO 8601 format.

##### display\_name

> **display\_name**: `string`

The display name of the meeting room.

##### expire\_after\_use

> **expire\_after\_use**: `string`

Indicates whether to expire the room after a session ends.

##### expires\_at

> **expires\_at**: `string`

The time for when the room will expire, expressed in ISO 8601 format.

##### initial\_join\_options

> **initial\_join\_options**: [`InitialJoinOptionsResponse`](README.md#initialjoinoptionsresponse)

Default options for participants joining the room.

##### is\_available

> **is\_available**: `boolean`

Indicates whether the meeting room is available.

##### join\_approval\_level

> **join\_approval\_level**: [`JoinType`](README.md#jointype)

The level of approval needed to join the meeting in the room.

##### meeting\_code

> **meeting\_code**: `string`

The meeting PIN.

##### recording\_options

> **recording\_options**: [`RecordingOptionsResponse`](README.md#recordingoptionsresponse)

Recording options for the meeting room.

##### theme\_id

> **theme\_id**: `string`

The theme UUID associated with the meeting room.

##### ui\_settings

> **ui\_settings**: [`UiSettingsResponse`](README.md#uisettingsresponse)

User interface settings for the meeting room.

#### Source

[meetings/lib/types/response/meetingRoomResponse.ts:117](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/meetingRoomResponse.ts#L117)

***

### Recording

> **Recording**: `object`

Represents a recording with associated properties.

#### Type declaration

##### endedAt

> **endedAt**: `string`

The date and time when the recording ended.

##### id

> **id**: `string`

The unique identifier for the recording.

##### sessionId

> **sessionId**: `string`

The unique identifier for the session associated with the recording.

##### startedAt

> **startedAt**: `string`

The date and time when the recording started.

##### status

> **status**: [`RecordingStatus`](README.md#recordingstatus)

The status of the recording.

##### url

> **url**: `string`

The URL where the recording can be accessed.

#### Source

[meetings/lib/types/recording.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/recording.ts#L6)

***

### RecordingEnded

> **RecordingEnded**: `object`

Represents an event for recording ended.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

#### Type declaration

##### duration

> **duration**: `number`

The duration of the recording in seconds.

##### ended\_at

> **ended\_at**: `string`

The date and time when the recording ended.

##### event

> **event**: [`RECORDING_ENDED`](README.md#recording_ended)

The type of event, which is 'recording:ended'.

##### recording\_id

> **recording\_id**: `string`

The unique identifier for the recording.

##### session\_id

> **session\_id**: `string`

The unique identifier for the session associated with the recording.

##### started\_at

> **started\_at**: `string`

The date and time when the recording started.

#### Source

[meetings/lib/types/events/recordingEndedEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingEndedEvent.ts#L10)

***

### RecordingOptions

> **RecordingOptions**: `object`

Represents options for recording a meeting.

#### Type declaration

##### autoRecord

> **autoRecord**: `boolean`

Indicates whether recording should be automatically started for all sessions.

##### recordOnlyOwner

> **recordOnlyOwner**: `boolean`

Indicates whether recording should be limited to the owner's screen or any shared screen.

#### Source

[meetings/lib/types/recordingOptions.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/recordingOptions.ts#L4)

***

### RecordingOptionsResponse

> **RecordingOptionsResponse**: `object`

Represents recording options for a meeting room.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### auto\_record

> **auto\_record**: `boolean`

Indicates whether to automatically record all sessions in this room.

##### record\_owner\_only

> **record\_owner\_only**: `boolean`

Indicates whether to record only the owner's screen or any shared screen during video.

#### Source

[meetings/lib/types/response/meetingRoomResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/meetingRoomResponse.ts#L12)

***

### RecordingReady

> **RecordingReady**: `object`

Represents an event type for recording readiness.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

#### Type declaration

##### duration

> **duration**: `number`

The duration of the recording in seconds.

##### ended\_at

> **ended\_at**: `string`

The date and time when the recording ended.

##### event

> **event**: [`RECORDING_READY`](README.md#recording_ready)

The type of event, which is 'recording:ready'.

##### recording\_id

> **recording\_id**: `string`

The unique identifier for the recording.

##### room\_id

> **room\_id**: `string`

The unique identifier for the room associated with the recording.

##### session\_id

> **session\_id**: `string`

The unique identifier for the session associated with the recording.

##### started\_at

> **started\_at**: `string`

The date and time when the recording started.

##### url

> **url**: `string`

The URL where the recording can be accessed.

#### Source

[meetings/lib/types/events/recordingReadyEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingReadyEvent.ts#L10)

***

### RecordingResponse

> **RecordingResponse**: `object`

Represents a response for a recording.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### \_links

> **\_links**: `object`

Links for accessing the recording URL.

##### \_links.url

> **url**: [`APILink`](../Vonage%20Server%20Client/README.md#apilink)

The URL to access the recording.

##### ended\_at

> **ended\_at**: `string`

The date when the recording ended, expressed in ISO 8601 format.

##### id

> **id**: `string`

The ID of the recording.

##### session\_id

> **session\_id**: `string`

The session ID corresponding to the recording.

##### started\_at

> **started\_at**: `string`

The date when the recording started, expressed in ISO 8601 format.

##### status

> **status**: [`RecordingStatus`](README.md#recordingstatus)

The current status of the recording.

#### Source

[meetings/lib/types/response/recordingResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/recordingResponse.ts#L11)

***

### RecordingResponsePage

> **RecordingResponsePage**: `object`

Represents a response page containing an array of recording responses.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

An object containing an array of recording responses embedded within the page.

##### \_embedded.recordings

> **recordings**: [`RecordingResponse`](README.md#recordingresponse)[]

An array of recording responses.

#### Source

[meetings/lib/types/response/recordingResponsePage.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/recordingResponsePage.ts#L6)

***

### RecordingStarted

> **RecordingStarted**: `object`

Represents an event for recording started.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

#### Type declaration

##### event

> **event**: [`RECORDING_STARTED`](README.md#recording_started)

The type of event, which is 'recording:started'.

##### recording\_id

> **recording\_id**: `string`

The unique identifier for the recording.

##### session\_id

> **session\_id**: `string`

The unique identifier for the session associated with the recording.

#### Source

[meetings/lib/types/events/recordingStartedEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/recordingStartedEvent.ts#L10)

***

### RoomCallbackURLS

> **RoomCallbackURLS**: `object`

Represents callback URLs for various room-related events.

#### Type declaration

##### recordingsCallbackUrl

> **recordingsCallbackUrl**: `string`

The callback URL for recordings events.

##### roomsCallbackUrl

> **roomsCallbackUrl**: `string`

The callback URL for rooms events.

##### sessionsCallbackUrl

> **sessionsCallbackUrl**: `string`

The callback URL for sessions events.

#### Source

[meetings/lib/types/roomCallbackURLS.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/roomCallbackURLS.ts#L4)

***

### RoomExpired

> **RoomExpired**: `object`

Represents an event for a room expiration.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

#### Type declaration

##### created\_at

> **created\_at**: `string`

The date and time when the room was created, expressed in ISO 8601 format.

##### event

> **event**: [`ROOM_EXPIRED`](README.md#room_expired)

The type of event, which is 'room:expired'.

##### expires\_at

> **expires\_at**: `string`

The date and time when the room will expire, expressed in ISO 8601 format.
The value must be greater than 10 minutes from now.

##### room\_id

> **room\_id**: `string`

The unique identifier for the room.

##### room\_type

> **room\_type**: [`MeetingType`](README.md#meetingtype)

The type of meeting associated with the room.

#### Source

[meetings/lib/types/events/roomExpiredEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/roomExpiredEvent.ts#L10)

***

### SessionEnded

> **SessionEnded**: `object`

Represents an event for a session ending.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

#### Type declaration

##### ended\_at

> **ended\_at**: `string`

The date and time when the session ended.

##### event

> **event**: [`SESSION_ENDED`](README.md#session_ended)

The type of event, which is 'session:ended'.

##### room\_id

> **room\_id**: `string`

The unique identifier for the room associated with the session.

##### session\_id

> **session\_id**: `string`

The unique identifier for the session.

##### started\_at

> **started\_at**: `string`

The date and time when the session started.

#### Source

[meetings/lib/types/events/sessionEndedEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionEndedEvent.ts#L10)

***

### SessionStarted

> **SessionStarted**: `object`

Represents an event for a session starting.

#### Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

#### Type declaration

##### event

> **event**: [`SESSION_STARTED`](README.md#session_started)

The type of event, which is 'session:started'.

##### room\_id

> **room\_id**: `string`

The unique identifier for the room associated with the session.

##### session\_id

> **session\_id**: `string`

The unique identifier for the session.

##### started\_at

> **started\_at**: `string`

The date and time when the session started.

#### Source

[meetings/lib/types/events/sessionStartedEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/events/sessionStartedEvent.ts#L10)

***

### Theme

> **Theme**: `object`

Represents a theme configuration for meeting rooms.

#### Type declaration

##### accountId?

> `optional` **accountId**: `string`

The application's account ID (ApiKey).

##### applicationId?

> `optional` **applicationId**: `string`

The application ID.

##### brandImageColored?

> `optional` **brandImageColored**: `string`

Colored logo's key in the storage system.

##### brandImageColoredUrl?

> `optional` **brandImageColoredUrl**: `string`

Colored logo's link.

##### brandImageWhite?

> `optional` **brandImageWhite**: `string`

White logo's key in the storage system.

##### brandImageWhiteUrl?

> `optional` **brandImageWhiteUrl**: `string`

White logo's link.

##### brandText

> **brandText**: `string`

The text that will appear on the meeting homepage, in the case that there is no brand image.

##### brandedFavicon?

> `optional` **brandedFavicon**: `string`

Favicon key in the storage system.

##### brandedFaviconUrl?

> `optional` **brandedFaviconUrl**: `string`

Favicon link.

##### domain?

> `optional` **domain**: [`ThemeDomain`](README.md#themedomain)

The domain of the theme, which must be one of 'VCP' or 'VBC'.

##### mainColor

> **mainColor**: `string`

The main color that will be used for the meeting room.

##### shortCompanyUrl?

> `optional` **shortCompanyUrl**: `string`

The URL that will represent every meeting room with this theme. The value must be unique across Vonage.

##### themeId?

> `optional` **themeId**: `string`

The unique identifier for the theme.

##### themeName?

> `optional` **themeName**: `string`

The name of the theme (must be unique). If null, a UUID will automatically be generated.

#### Source

[meetings/lib/types/theme.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/theme.ts#L6)

***

### ThemeResponse

> **ThemeResponse**: [`Theme`](README.md#theme)

#### Source

[meetings/lib/types/response/themeResponse.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/themeResponse.ts#L3)

***

### UiSettingsResponse

> **UiSettingsResponse**: `object`

Represents user interface settings for a meeting room.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### language

> **language**: [`RoomLanguage`](README.md#roomlanguage)

The desired language of the user interface.

#### Source

[meetings/lib/types/response/meetingRoomResponse.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/meetingRoomResponse.ts#L103)

***

### UrlResponse

> **UrlResponse**: `object`

Represents a response containing URL and associated fields for an image.

#### Remarks

Uploading a theme requires fetching a singed URL form AWS. The SDK handles
this process for you so there should be no need to use the type. It is included
for convenience.

#### Type declaration

##### fields

> **fields**: `object`

Fields related to the image URL.

##### fields.Content-Type

> **Content-Type**: `"image/png"`

The content type of the image, typically 'image/png'.

##### fields.Policy

> **Policy**: `string`

The policy associated with image access.

##### fields.X-Amz-Algorithm

> **X-Amz-Algorithm**: `string`

The AWS S3 algorithm used for access.

##### fields.X-Amz-Credential

> **X-Amz-Credential**: `string`

The AWS S3 credential for access.

##### fields.X-Amz-Date

> **X-Amz-Date**: `string`

The date associated with the image access.

##### fields.X-Amz-Security-Token

> **X-Amz-Security-Token**: `string`

The security token for AWS access.

##### fields.X-Amz-Signature

> **X-Amz-Signature**: `string`

The AWS S3 signature for image access.

##### fields.bucket

> **bucket**: `string`

The bucket where the image is stored.

##### fields.key

> **key**: `string`

The key associated with the image.

##### fields.logoType

> **logoType**: [`LogoType`](README.md#logotype)

The logo type of the image.

##### url

> **url**: `string`

The URL for the image.

#### Source

[meetings/lib/types/response/urlResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/meetings/lib/types/response/urlResponse.ts#L11)
