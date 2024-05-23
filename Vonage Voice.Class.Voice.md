[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / Voice

# Class: Voice

A Clint to make calls to the Vonage Voice API.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Examples

Create a standalone Voice client

```ts
import { Voice } from '@vonage/voice';

const voiceClient = new Voice({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Voice client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const voiceClient = vonage.voice;
```

## Extends

- [`Client`](Vonage%20Server%20Client.Class.Client.md)

## Constructors

### new Voice()

> **new Voice**(`credentials`, `options`?): [`Voice`](Vonage%20Voice.Class.Voice.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md) \| [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`Voice`](Vonage%20Voice.Class.Voice.md)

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

[voice/lib/voice.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L73)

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

### callAction()

> `protected` **callAction**(`uuid`, `action`, `destination`?): `Promise`\<`void`\>

Send a call action to a specific call identified by its UUID.

#### Parameters

• **uuid**: `string`

The UUID of the call to which the action should be applied.

• **action**: `string`

The action to perform on the call (e.g., 'hangup', 'mute', 'unmute').

• **destination?**: `NCCODestination`

The destination details for transfer actions.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the call action has been successfully executed.

#### Example

```ts
await voiceClient.callAction(CALL_UUID, 'mute');
```

#### Source

[voice/lib/voice.ts:581](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L581)

***

### createOutboundCall()

> **createOutboundCall**(`call`): `Promise`\<[`CallResult`](Vonage%20Voice.Type.CallResult.md)\>

Initiates an outbound call with the specified configuration.

#### Parameters

• **call**: [`OutboundCall`](Vonage%20Voice.Type.OutboundCall.md)

The configuration for the outbound call.

#### Returns

`Promise`\<[`CallResult`](Vonage%20Voice.Type.CallResult.md)\>

A promise that resolves to the result of the outbound call initiation.

#### Examples

Create a call with answer NCCO
```ts
const call = await voiceClient.createOutboundCall({
  to: [{
    type: 'phone',
    number: TO_NUMBER
  }],
  asnwer_url: ['https://example.com/answer'],
});

console.log(call.uuid);

```

Create a call with answer URL
```ts
const call = await voiceClient.createOutboundCall({
  to: [{
    type: 'phone',
    number: TO_NUMBER
  }],
  ncco: [{
    action: 'talk',
    text: 'This is a text to speech call from Vonage'
  }]
});

console.log(call.uuid);
```

#### Source

[voice/lib/voice.ts:239](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L239)

***

### downloadRecording()

> **downloadRecording**(`file`, `path`): `Promise`\<`void`\>

Download the recording of a call to the specified file path.

#### Parameters

• **file**: `string`

The name of the recording file to download.

• **path**: `string`

The local file path where the recording will be saved.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the recording has been successfully downloaded.

#### Example

```ts
await voiceClient.downloadRecording(RECORDING_UUID, './recording.mp3');
```

#### Source

[voice/lib/voice.ts:540](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L540)

***

### downloadTranscription()

> **downloadTranscription**(`file`, `path`): `Promise`\<`void`\>

Download the transcription of a call to the specified file path.

#### Parameters

• **file**: `string`

The name of the transcription file to download.

• **path**: `string`

The local file path where the transcription will be saved.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the transcription has been successfully downloaded.

#### Example

```ts
await voiceClient.downloadTranscription(TRANSCRIPTION_UUID, './transcription.txt');
```

#### Source

[voice/lib/voice.ts:560](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L560)

***

### earmuffCall()

> **earmuffCall**(`uuid`): `Promise`\<`void`\>

Places a call on earmuff, muting the audio for all participants except the user.

#### Parameters

• **uuid**: `string`

The UUID of the call to earmuff.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully earmuffed.

#### Example

```ts
await voiceClient.earmuffCall(CALL_UUID);
```

#### Source

[voice/lib/voice.ts:509](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L509)

***

### getAllCalls()

> **getAllCalls**(`params`): `AsyncGenerator`\<[`CallDetail`](Vonage%20Voice.Type.CallDetail.md), `void` & [`CommonCallFields`](Vonage%20Voice.Type.CommonCallFields.md) & [`BasicCallDetail`](Vonage%20Voice.Type.BasicCallDetail.md) & `object`, `undefined`\>

Retrieves details of all calls using pagination.

#### Parameters

• **params**: [`GetCallDetailsParameters`](Vonage%20Voice.Type.GetCallDetailsParameters.md)= `{}`

Optional parameters for filtering and pagination.

#### Returns

`AsyncGenerator`\<[`CallDetail`](Vonage%20Voice.Type.CallDetail.md), `void` & [`CommonCallFields`](Vonage%20Voice.Type.CommonCallFields.md) & [`BasicCallDetail`](Vonage%20Voice.Type.BasicCallDetail.md) & `object`, `undefined`\>

An async generator that yields call details or void when there are no more results.

#### Example

```ts
for await (const call of voiceClient.getAllCalls()) {
  console.log(call.startTime);
}
```

#### Source

[voice/lib/voice.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L88)

***

### getCall()

> **getCall**(`uuid`): `Promise`\<[`CallDetail`](Vonage%20Voice.Type.CallDetail.md)\>

Retrieves detailed information about a specific call using its UUID.

#### Parameters

• **uuid**: `string`

The UUID of the call to retrieve details for.

#### Returns

`Promise`\<[`CallDetail`](Vonage%20Voice.Type.CallDetail.md)\>

A promise that resolves to detailed information about the call.

#### Example

```ts
const call = await voiceClient.getCall('CALL_UUID');
console.log(call.startTime);
```

#### Source

[voice/lib/voice.ts:195](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L195)

***

### getCallsPage()

> **getCallsPage**(`params`): `Promise`\<[`CallPageResponse`](Vonage%20Voice.Type.CallPageResponse.md)\>

Retrieves a page of call details based on the specified parameters.

#### Parameters

• **params**: [`GetCallDetailsParameters`](Vonage%20Voice.Type.GetCallDetailsParameters.md)

Optional parameters for filtering and pagination.

#### Returns

`Promise`\<[`CallPageResponse`](Vonage%20Voice.Type.CallPageResponse.md)\>

A promise that resolves to a page of call details.

#### Examples

```ts
const page = await voiceClient.getCallsPage();
for (const call of page._embedded.calls) {
  console.log(call.startTime);
}
```

Get the next page of call details
```ts
const page = await voiceClient.getCallsPage({
  pageSize: 4,
  recordIndex: 10,
});
for (const call of page._embedded.calls) {
  console.log(call.startTime);
}
```

Get all started calls
```ts
import { CallStatus } from '@vonage/voice';

const page = await voiceClient.getCallsPage({
  pageSize: 4,
  recordIndex: 10,
  status: CallStatus.STARTED,
});
for (const call of page._embedded.calls) {
  console.log(call.startTime);
}
```

#### Source

[voice/lib/voice.ts:147](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L147)

***

### hangupCall()

> **hangupCall**(`uuid`): `Promise`\<`void`\>

Hang up an active call.

#### Parameters

• **uuid**: `string`

The UUID of the call to hang up.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully hung up.

#### Example

```ts
await voiceClient.hangupCall(CALL_UUID);
```

#### Source

[voice/lib/voice.ts:464](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L464)

***

### muteCall()

> **muteCall**(`uuid`): `Promise`\<`void`\>

Mute an active call.

#### Parameters

• **uuid**: `string`

The UUID of the call to mute.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully muted.

#### Example

```ts
await voiceClient.muteCall(CALL_UUID);
```

#### Source

[voice/lib/voice.ts:479](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L479)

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

> **playDTMF**(`uuid`, `digits`): `Promise`\<[`CallUpdateResult`](Vonage%20Voice.Type.CallUpdateResult.md)\>

Plays DTMF (Dual-Tone Multi-Frequency) tones on an active call.

#### Parameters

• **uuid**: `string`

The UUID of the call on which to play DTMF tones.

• **digits**: `string`

The DTMF tones to play.

#### Returns

`Promise`\<[`CallUpdateResult`](Vonage%20Voice.Type.CallUpdateResult.md)\>

A promise that resolves to the result of playing DTMF tones on the call.

#### Example

```ts
const result = await voiceClient.playDTMF('CALL_UUID', '1234');
console.log(result.status);
```

#### Source

[voice/lib/voice.ts:272](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L272)

***

### playTTS()

> **playTTS**(`uuid`, `action`): `Promise`\<[`CallUpdateResult`](Vonage%20Voice.Type.CallUpdateResult.md)\>

Plays text-to-speech (TTS) audio on an active call.

#### Parameters

• **uuid**: `string`

The UUID of the call on which to play TTS audio.

• **action**: `TalkAction`

The TTS action configuration.

#### Returns

`Promise`\<[`CallUpdateResult`](Vonage%20Voice.Type.CallUpdateResult.md)\>

A promise that resolves to the result of playing TTS audio on the call.

#### Example

```ts
const result = await voiceClient.playTTS(
  CALL_UUID,
  {
    text: 'This is a text to speech call from Vonage',
  },
);

console.log(result.status);
```

#### Source

[voice/lib/voice.ts:303](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L303)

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

### search()

> **search**(`filter`?): `Promise`\<[`CallPageResponse`](Vonage%20Voice.Type.CallPageResponse.md)\>

Searches for call details based on the provided filter.

#### Parameters

• **filter?**: [`GetCallDetailsParameters`](Vonage%20Voice.Type.GetCallDetailsParameters.md)

Optional filter criteria to narrow down the search.

#### Returns

`Promise`\<[`CallPageResponse`](Vonage%20Voice.Type.CallPageResponse.md)\>

A promise that resolves to a page of call details matching the filter.

#### Example

```ts
const page = await voiceClient.search({
  pageSize: 4,
});

for (const call of page._embedded.calls) {
  console.log(call.startTime);
  console.log(call.status);
  console.log(call.direction);
  console.log(call.duration);
};
```

#### Source

[voice/lib/voice.ts:179](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L179)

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

### stopStreamAudio()

> **stopStreamAudio**(`uuid`): `Promise`\<[`CallUpdateResult`](Vonage%20Voice.Type.CallUpdateResult.md)\>

Stop streaming audio to an active call.

#### Parameters

• **uuid**: `string`

The UUID of the call from which to stop streaming audio.

#### Returns

`Promise`\<[`CallUpdateResult`](Vonage%20Voice.Type.CallUpdateResult.md)\>

A promise that resolves to the result of stopping audio streaming to the call.

#### Example

```ts
const result = await voiceClient.stopStreamAudio(CALL_UUID);
console.log(result.message);
```

#### Source

[voice/lib/voice.ts:396](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L396)

***

### stopTTS()

> **stopTTS**(`uuid`): `Promise`\<[`CallUpdateResult`](Vonage%20Voice.Type.CallUpdateResult.md)\>

Stops any ongoing text-to-speech (TTS) audio playback on an active call.

#### Parameters

• **uuid**: `string`

The UUID of the call on which to stop TTS audio playback.

#### Returns

`Promise`\<[`CallUpdateResult`](Vonage%20Voice.Type.CallUpdateResult.md)\>

A promise that resolves to the result of stopping TTS audio playback on the call.

#### Example

```ts
const result = await voiceClient.stopTTS(CALL_UUID);
console.log(result.status);
```

#### Source

[voice/lib/voice.ts:336](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L336)

***

### streamAudio()

> **streamAudio**(`uuid`, `url`, `loop`?, `volumeLevel`?): `Promise`\<[`UpdateCallResponse`](Vonage%20Voice.Type.UpdateCallResponse.md)\>

Stream audio to an active call, allowing you to play audio files or live audio streams.

#### Parameters

• **uuid**: `string`

The UUID of the call to which to stream audio.

• **url**: `string`

The URL of the audio stream to play.

• **loop?**: `number`= `1`

The number of times to loop the audio stream (default is 1).

• **volumeLevel?**: `number`= `0.0`

The volume level of the audio stream (0.0 to 1.0, default is 0.0).

#### Returns

`Promise`\<[`UpdateCallResponse`](Vonage%20Voice.Type.UpdateCallResponse.md)\>

A promise that resolves to the result of streaming audio to the call.

#### Example

```ts
const result = await voiceClient.streamAudio(CALL_UUID, 'https://example.com/audio.mp3');
console.log(result.message);
```

#### Source

[voice/lib/voice.ts:363](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L363)

***

### transferCallWithNCCO()

> **transferCallWithNCCO**(`uuid`, `ncco`): `Promise`\<`void`\>

Transfer an active call to a new destination using a Nexmo Call Control Object (NCCO).

#### Parameters

• **uuid**: `string`

The UUID of the call to transfer.

• **ncco**: [`NCCOAction`](Vonage%20Voice.Type.NCCOAction.md)[]

The NCCO actions defining the transfer destination.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully transferred.

#### Example

```ts
await voiceClient.transferCallWithNCCO(
  CALL_UUID,
  [{
    action: 'talk',
    text: 'You will now be transferred to a new destination''
  }],
)
```

#### Source

[voice/lib/voice.ts:425](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L425)

***

### transferCallWithURL()

> **transferCallWithURL**(`uuid`, `url`): `Promise`\<`void`\>

Transfer an active call to a new destination using a URL.

#### Parameters

• **uuid**: `string`

The UUID of the call to transfer.

• **url**: `string`

The URL of the transfer destination.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully transferred.

#### Example

```ts
await voiceClient.transferCallWithURL(
  CALL_UUID,
  'https://example.com/transfer',
);
```

#### Source

[voice/lib/voice.ts:447](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L447)

***

### unearmuffCall()

> **unearmuffCall**(`uuid`): `Promise`\<`void`\>

Remove an earmuff from a call, allowing all participants to hear each other again.

#### Parameters

• **uuid**: `string`

The UUID of the call to unearmuff.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully unearmuffed.

#### Example

```ts
await voiceClient.unearmuffCall(CALL_UUID);
```

#### Source

[voice/lib/voice.ts:524](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L524)

***

### unmuteCall()

> **unmuteCall**(`uuid`): `Promise`\<`void`\>

Unmute a muted call, allowing audio to be transmitted again.

#### Parameters

• **uuid**: `string`

The UUID of the call to unmute.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the call has been successfully unmuted.

#### Example

```ts
await voiceClient.unmuteCall(CALL_UUID);
```

#### Source

[voice/lib/voice.ts:494](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/voice.ts#L494)
