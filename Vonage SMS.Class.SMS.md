[**Vonage SMS**](Vonage%20SMS/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage SMS](Vonage%20SMS/README.md) / SMS

# Class: SMS

Client for sending legacy SMS messages using the Vonage API.

## Examples

Create a standalone SMS client

```ts
import { AlgorithmTypes } from '@vonage/auth';
import { SMS } from '@vonage/sms';

const smsClient = new SMS({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
 secret: {
   secret: VONAGE_SIGNATURE_SECRET
   algorithm: AlgorithmTypes.sha512hmac
 },
});
```

Create an SMS client from the Vonage client

```ts
import { AlgorithmTypes } from '@vonage/auth';
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
  secret: {
    secret: VONAGE_SIGNATURE_SECRET
    algorithm: AlgorithmTypes.sha512hmac
  },
});

const smsClient = vonage.sms;
```

## Extends

- [`Client`](Vonage%20Server%20Client.Class.Client.md)

## Constructors

### new SMS()

> **new SMS**(`credentials`, `options`?): [`SMS`](Vonage%20SMS.Class.SMS.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md) \| [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`SMS`](Vonage%20SMS.Class.SMS.md)

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`constructor`](Vonage%20Server%20Client.Class.Client.md#constructors)

#### Source

packages/server-client/dist/client.d.ts:30

## Properties

### auth

> `protected` **auth**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md)

The authentication instance responsible for generating authentication headers and query parameters.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`auth`](Vonage%20Server%20Client.Class.Client.md#auth)

#### Source

packages/server-client/dist/client.d.ts:19

***

### authType?

> `protected` `optional` **authType**: [`AuthenticationType`](Vonage%20Server%20Client.Enumeration.AuthenticationType.md) = `AuthenticationType.KEY_SECRET`

The type of authentication used for the client's requests.

#### Overrides

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`authType`](Vonage%20Server%20Client.Class.Client.md#authtype)

#### Source

[packages/sms/lib/sms.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/sms.ts#L48)

***

### config

> `protected` **config**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Configuration settings for the client, including default hosts for various services and other request settings.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`config`](Vonage%20Server%20Client.Class.Client.md#config)

#### Source

packages/server-client/dist/client.d.ts:23

***

### transformers

> `static` **transformers**: `__module`

Static property containing utility transformers.

#### Inherited from

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`transformers`](Vonage%20Server%20Client.Class.Client.md#transformers)

#### Source

packages/server-client/dist/client.d.ts:11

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

packages/server-client/dist/client.d.ts:37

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

packages/server-client/dist/client.d.ts:134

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

packages/server-client/dist/client.d.ts:124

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

packages/server-client/dist/client.d.ts:117

***

### send()

> **send**(`params`?): `Promise`\<[`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)\>

Sends an SMS message using the legacy Vonage SMS API.

#### Parameters

• **params?**: [`SMSParams`](Vonage%20SMS.Type.SMSParams.md)

The parameters for the SMS message.

#### Returns

`Promise`\<[`SMSMessages`](Vonage%20SMS.Type.SMSMessages.md)\>

A Promise that resolves to the response containing details about the sent SMS messages.

#### Throws

If all SMS messages fail to send.

#### Throws

If some SMS messages fail to send.

#### Example

```ts
const response = await smsClient.send({
  to: TO_NUMBER,
  from: FROM_NUMBER,
  text: 'Hello from Vonage SMS API',
});
console.log(`Number of messages sent: ${response.messageCount}`);); 
```

#### Source

[packages/sms/lib/sms.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/sms.ts#L68)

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

packages/server-client/dist/client.d.ts:44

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

packages/server-client/dist/client.d.ts:52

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

packages/server-client/dist/client.d.ts:60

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

packages/server-client/dist/client.d.ts:70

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

packages/server-client/dist/client.d.ts:80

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

packages/server-client/dist/client.d.ts:90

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

packages/server-client/dist/client.d.ts:110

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

packages/server-client/dist/client.d.ts:101

***

### verifySignature()

> **verifySignature**(`signature`, `params`, `signatureSecret`, `algorithm`): `boolean`

Verifies the signature of a request using the specified algorithm and signature secret.

#### Parameters

• **signature**: `string`

The signature to be verified.

• **params**: `Record`\<`string`, `string`\>

The request parameters used to generate the signature.

• **signatureSecret**: `string`

The secret key used for generating the signature.

• **algorithm**: [`AlgorithmTypes`](Vonage%20Auth.Enumeration.AlgorithmTypes.md)

The algorithm used for generating the signature.

#### Returns

`boolean`

`true` if the signature is valid, `false` otherwise.

#### Remarks

This will not parse the request parameters from the request object, so you will need to do that yourself.

#### Throws

If the provided signature algorithm is not supported.

#### Example

```ts
const params = Object.assign(request.query, request.body);
const { sig } = params;

sms.verifySignature(
  sig,
  {}, // request parameters
  VONAGE_API_SIGNATURE_SECRET, 
  AlgorithmTypes.md5hash,
) === params.sig) {
  console.log("Valid signature");
} else {
  console.log("Invalid signature");
}
```

#### Source

[packages/sms/lib/sms.ts:129](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/sms/lib/sms.ts#L129)
