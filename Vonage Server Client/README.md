**Vonage Server Client** • **Docs**

***

[Documentation](../README.md) / Vonage Server Client

# Vonage Auth SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/server-client?label=%40vonage%2Fserver-client&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Server Client SDK for Node.js used to wrap the authentication
headers/signatures for use with [Vonage APIs](https://www.vonage.com/). To use
it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

* [Installation](#installation)
* [Usage](#usage)
  * [Options](#options)
* [File Downloads](#file-downloads)
* [Testing](#testing)

## Installation

### With NPM

```bash
npm install @vonage/server-client
```

### With Yarn

```bash
yarn add @vonage/server-client
```

## Usage

To create a client, you will need to pass in a `@vonage/auth` object.

```js
const { Auth } = require('@vonage/auth');
const { Client } = require('@vonage/server-client');

const vonageClient = new Client (new Auth({
        apiKey: API_KEY,
        apiSecret: API_SECRET,
        applicationId: APP_ID,
        privateKey: PRIVATE_KEY_PATH,
    }),
    options,
);
```

You will now be able to send requests using the client:

```js
const response = await vonageClient.sendGetRequest('https://rest.nexmo.com/account/numbers')
```

### Options

The constructor for the client takes in two parameters `credentials` and
`options`. `credentials` is either an [`Auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/lib/auth.ts#L13)
or an `object` containing the settings from [`AuthInterface`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/lib/types.ts#L35).

`options` allows adjusting api endpoints and the request timeout.

* `restHost: string` (optional) - Allows overwriting the default `https://rest.nexmo.com`.
* `apiHost: string` (optional) - Allows overwriting the default `https://api.nexmo.com`.
* `videoHost: string` (optional) - Allows overwriting the default `https://video.api.vonage.com`.
* `timeout: int` (optional) - Set a custom timeout for requests to Vonage in
  milliseconds. Defaults to the standard for Node http requests, which is
  120,000 ms.
* `appendUserAgent: string` (optional) - Set a custom string to be added to the
  `user-agent` header for the request

## File Downloads

When downloading files, the request needs to be built with proper security
headers set. Inside this package is the `FileClient` which will handle the
request. You can download a file using the File Id or the FQURL.

```js
const { Auth } = require('@vonage/auth');
const { FileClient } = require('@vonage/server-client');

const fileClient = new FileClient(new Auth({
    apiKey: API_KEY,
    apiSecret: API_SECRET,
    applicationId: APP_ID,
    privateKey: PRIVATE_KEY_PATH,
  }),
  options,
);

await fileClient.downloadFile('the-file-id-or-url', '/paht/to/save');
```

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: ../../LICENSE.txt

## Enumerations

### AuthenticationType

Enum representing the different types of authentication methods
supported by the Vonage APIs.

#### Enumeration Members

##### BASIC

> **BASIC**: `"basic"`

###### Description

Basic authentication using a base64-encoded string.

###### Source

[packages/server-client/lib/enums/AuthenticationType.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/AuthenticationType.ts#L9)

##### JWT

> **JWT**: `"jwt"`

###### Description

JSON Web Token (JWT) authentication.

###### Source

[packages/server-client/lib/enums/AuthenticationType.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/AuthenticationType.ts#L14)

##### ~~KEY\_SECRET~~

> **KEY\_SECRET**: `"key_secret"`

###### Description

Authentication using both API key and secret in the request body.

###### Deprecated

This method is deprecated.

###### Source

[packages/server-client/lib/enums/AuthenticationType.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/AuthenticationType.ts#L20)

##### QUERY\_KEY\_SECRET

> **QUERY\_KEY\_SECRET**: `"query_key_secret"`

###### Description

Authentication using API key and secret in the query parameters.

###### Source

[packages/server-client/lib/enums/AuthenticationType.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/AuthenticationType.ts#L25)

##### SIGNATURE

> **SIGNATURE**: `"signature"`

###### Description

HMAC signature-based authentication.

###### Source

[packages/server-client/lib/enums/AuthenticationType.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/AuthenticationType.ts#L30)

***

### GenericErrors

Enum representing the different types of generic error codes
that might be returned by the Vonage APIs.

#### Enumeration Members

##### ACCEPT\_HEADER

> **ACCEPT\_HEADER**: `"accept-header"`

The provided Accept header in the request is invalid. Invalid Accept
header provided. Most Vonage APIs only send back application/json. Check
the API documentation for the specific API you're working with for a
complete list of supported data types.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L113)

##### ACCOUNT\_SUSPENDED

> **ACCOUNT\_SUSPENDED**: `"account-suspended"`

The account has been suspended. This account has been suspended. Contact
support@api.vonage.com for more information.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:45](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L45)

##### APPLICATION\_SUSPENDED

> **APPLICATION\_SUSPENDED**: `"application-suspended"`

The application associated with the request has been suspended. This
application has been suspended. Re-enable the application or create a new
application to use.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:135](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L135)

##### CONTENT\_TYPE\_HEADER

> **CONTENT\_TYPE\_HEADER**: `"content-type-header"`

The provided Content-Type header in the request is invalid. Invalid
Content-Type header provided. Most Vonage APIs only accept application/
json. Check the API documentation for the specific API you're working
with for a complete list of supported data types.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:121](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L121)

##### FORBIDDEN

> **FORBIDDEN**: `"forbidden"`

The authenticated user does not have access to the requested resource. Your
account does not have permission to perform this action. Check that you're
using the correct credentials and that your account has this feature enabled.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L25)

##### INVALID\_API\_KEY

> **INVALID\_API\_KEY**: `"invalid-api-key"`

The provided API key is invalid. The API key provided does not exist in
our system, or you do not have access. Modify your request to provide a
valid API key.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:64](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L64)

##### INVALID\_ID

> **INVALID\_ID**: `"invalid-id"`

The provided ID in the request is invalid. The ID provided does not exist
in our system. Modify your request to provide a valid ID.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:91](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L91)

##### INVALID\_IP

> **INVALID\_IP**: `"invalid-ip"`

The request originates from an unauthorized IP address. The source IP
address of the request is not in our allow list. Make a request from an
allowed IP address, or add your current IP to the list of authorized
addresses.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:79](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L79)

##### INVALID\_JSON

> **INVALID\_JSON**: `"invalid-json"`

The provided JSON in the request body is invalid. The request body did
not contain valid JSON. Send a JSON request body, including a
Content-Type header of application/json.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L98)

##### INVALID\_SIGNATURE

> **INVALID\_SIGNATURE**: `"invalid-signature"`

The provided signature is invalid. The signature provided did not
validate. Check your signature secret and ensure you're following the
correct signing process.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L71)

##### JWT\_EXPIRED

> **JWT\_EXPIRED**: `"jwt-expired"`

The provided JWT has expired. The JWT provided has expired. Generate a
new JWT with an expiration date in the future.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:51](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L51)

##### JWT\_REVOKED

> **JWT\_REVOKED**: `"jwt-revoked"`

The provided JWT has been revoked. The JWT provided has been revoked.
Generate a new JWT using your private key.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L57)

##### LOW\_BALANCE

> **LOW\_BALANCE**: `"low-balance"`

The account has insufficient funds. This request could not be performed
due to your account balance being low. Top up your account in the Vonage
Dashboard.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L11)

##### MULTIPLE\_AUTH\_METHODS

> **MULTIPLE\_AUTH\_METHODS**: `"multiple-auth-methods"`

Multiple authentication methods were provided in the request.
Provide exactly one authentication method.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:85](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L85)

##### NOT\_FOUND

> **NOT\_FOUND**: `"not-found"`

The requested resource could not be found. The requested resource does not
exist, or you do not have access to it. Check both the URI that you're
requesting and your authentication credentials.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L32)

##### UNAUTHORIZED

> **UNAUTHORIZED**: `"unauthorized"`

The provided credentials are incorrect or missing. You did not provide
correct credentials. Check your authentication credentials; they can be
found in the Vonage Dashboard.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L18)

##### UNAVAILABLE\_LEGAL

> **UNAVAILABLE\_LEGAL**: `"unavailable-legal"`

The requested service is unavailable due to legal reasons. Vonage APIs
are unavailable in the following areas due to international sanctions:
Sudan, Syria, Crimea, North Korea, Iran, and Cuba.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L128)

##### UNPROVISIONED

> **UNPROVISIONED**: `"unprovisioned"`

The account is not provisioned for the requested service. The credentials
provided do not have access to the requested product. Check that your API
key is correct and has been whitelisted.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:39](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L39)

##### WRONG\_VERB

> **WRONG\_VERB**: `"wrong-verb"`

The HTTP verb used in the request is not allowed. This endpoint does not
support the HTTP verb that you requested. Read the API documentation to
see which verbs your desired endpoint supports.

###### Source

[packages/server-client/lib/enums/GenericErrorCodes.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/enums/GenericErrorCodes.ts#L105)

## Classes

### Client

#### Extended by

- [`FileClient`](README.md#fileclient)

#### Constructors

##### new Client()

> **new Client**(`credentials`, `options`?): [`Client`](README.md#client)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Client`](README.md#client)

###### Source

[packages/server-client/lib/client.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L46)

#### Properties

##### auth

> `protected` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication instance responsible for generating authentication headers and query parameters.

###### Source

[packages/server-client/lib/client.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L33)

##### authType?

> `protected` `optional` **authType**: [`AuthenticationType`](README.md#authenticationtype) = `AuthenticationType.QUERY_KEY_SECRET`

The type of authentication used for the client's requests.

###### Source

[packages/server-client/lib/client.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L28)

##### config

> `protected` **config**: [`ConfigParams`](README.md#configparams)

Configuration settings for the client, including default hosts for various services and other request settings.

###### Source

[packages/server-client/lib/client.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L38)

##### transformers

> `static` **transformers**: `__module` = `transfomers`

Static property containing utility transformers.

###### Source

[packages/server-client/lib/client.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L23)

#### Methods

##### addAuthenticationToRequest()

> **addAuthenticationToRequest**(`request`): `Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

- The request options with the added authentication.

###### Source

[packages/server-client/lib/client.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L71)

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

###### Source

[packages/server-client/lib/client.ts:359](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L359)

##### prepareBody()

> `protected` **prepareBody**(`request`): `undefined` \| `string`

Prepares the body for the request based on the content type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Source

[packages/server-client/lib/client.ts:329](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L329)

##### prepareRequest()

> `protected` **prepareRequest**(`request`): `Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/README.md#vetchoptions)\>

- The modified request options.

###### Source

[packages/server-client/lib/client.ts:290](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L290)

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

###### Source

[packages/server-client/lib/client.ts:129](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L129)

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

###### Source

[packages/server-client/lib/client.ts:145](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L145)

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

###### Source

[packages/server-client/lib/client.ts:167](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L167)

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

###### Source

[packages/server-client/lib/client.ts:187](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L187)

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

###### Source

[packages/server-client/lib/client.ts:201](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L201)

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

###### Source

[packages/server-client/lib/client.ts:215](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L215)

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

###### Source

[packages/server-client/lib/client.ts:251](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L251)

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

###### Source

[packages/server-client/lib/client.ts:230](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L230)

***

### FileClient

A client for downloading files from Vonage.

#### Extends

- [`Client`](README.md#client)

#### Constructors

##### new FileClient()

> **new FileClient**(`credentials`, `options`?): [`FileClient`](README.md#fileclient)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`FileClient`](README.md#fileclient)

###### Inherited from

[`Client`](README.md#client).[`constructor`](README.md#constructors)

###### Source

[packages/server-client/lib/client.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L46)

#### Properties

##### auth

> `protected` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](README.md#client).[`auth`](README.md#auth)

###### Source

[packages/server-client/lib/client.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L33)

##### authType

> `protected` **authType**: [`AuthenticationType`](README.md#authenticationtype) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](README.md#client).[`authType`](README.md#authtype)

###### Source

[packages/server-client/lib/fileClient.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/fileClient.ts#L17)

##### config

> `protected` **config**: [`ConfigParams`](README.md#configparams)

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](README.md#client).[`config`](README.md#config)

###### Source

[packages/server-client/lib/client.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L38)

##### saveFilePath

> `protected` **saveFilePath**: `string` = `''`

###### Source

[packages/server-client/lib/fileClient.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/fileClient.ts#L19)

##### transformers

> `static` **transformers**: `__module` = `transfomers`

Static property containing utility transformers.

###### Inherited from

[`Client`](README.md#client).[`transformers`](README.md#transformers)

###### Source

[packages/server-client/lib/client.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L23)

#### Methods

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

[`Client`](README.md#client).[`addAuthenticationToRequest`](README.md#addauthenticationtorequest)

###### Source

[packages/server-client/lib/client.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L71)

##### downloadFile()

> **downloadFile**(`file`, `path`): `Promise`\<`void`\>

Downloads a file from Vonage and saves it to a specified path.

###### Parameters

• **file**: `string`

The URL or ID of the file to be downloaded.

• **path**: `string`

The path where the downloaded file should be saved.

###### Returns

`Promise`\<`void`\>

Resolves when the file is successfully downloaded and saved.

###### Throws

Throws an error if the file could not be downloaded or saved.

###### Source

[packages/server-client/lib/fileClient.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/fileClient.ts#L31)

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

[`Client`](README.md#client).[`parseResponse`](README.md#parseresponse)

###### Source

[packages/server-client/lib/client.ts:359](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L359)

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

[`Client`](README.md#client).[`prepareBody`](README.md#preparebody)

###### Source

[packages/server-client/lib/client.ts:329](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L329)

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

[`Client`](README.md#client).[`prepareRequest`](README.md#preparerequest)

###### Source

[packages/server-client/lib/client.ts:290](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L290)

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

[`Client`](README.md#client).[`sendDeleteRequest`](README.md#senddeleterequest)

###### Source

[packages/server-client/lib/client.ts:129](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L129)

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

[`Client`](README.md#client).[`sendFormSubmitRequest`](README.md#sendformsubmitrequest)

###### Source

[packages/server-client/lib/client.ts:145](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L145)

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

[`Client`](README.md#client).[`sendGetRequest`](README.md#sendgetrequest)

###### Source

[packages/server-client/lib/client.ts:167](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L167)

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

[`Client`](README.md#client).[`sendPatchRequest`](README.md#sendpatchrequest)

###### Source

[packages/server-client/lib/client.ts:187](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L187)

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

[`Client`](README.md#client).[`sendPostRequest`](README.md#sendpostrequest)

###### Source

[packages/server-client/lib/client.ts:201](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L201)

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

[`Client`](README.md#client).[`sendPutRequest`](README.md#sendputrequest)

###### Source

[packages/server-client/lib/client.ts:215](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L215)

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

[`Client`](README.md#client).[`sendRequest`](README.md#sendrequest)

###### Source

[packages/server-client/lib/client.ts:251](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L251)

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

[`Client`](README.md#client).[`sendRequestWithData`](README.md#sendrequestwithdata)

###### Source

[packages/server-client/lib/client.ts:230](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/client.ts#L230)

## Type Aliases

### APILink

> **APILink**: `object`

Represents a link object in the HAL format.

#### See

[https://tools.ietf.org/html/rfc5988](https://tools.ietf.org/html/rfc5988) for more details on Web Linking.

#### Type declaration

##### href

> **href**: `string`

The URL of the link.

#### Source

[packages/server-client/lib/types/APILink.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/types/APILink.ts#L7)

***

### APILinks

> **APILinks**: `object`

Represents a set of links in the HAL format.

#### See

[https://tools.ietf.org/html/draft-kelly-json-hal-08](https://tools.ietf.org/html/draft-kelly-json-hal-08) for more details on HAL format.

#### Type declaration

##### \_links?

> `optional` **\_links**: `object`

The set of links.

##### \_links.first?

> `optional` **first**: [`APILink`](README.md#apilink)

The link for the first page of resources.

##### \_links.last?

> `optional` **last**: [`APILink`](README.md#apilink)

The link for the last page of resources.

##### \_links.next?

> `optional` **next**: [`APILink`](README.md#apilink)

The link for the next page of resources.

##### \_links.prev?

> `optional` **prev**: [`APILink`](README.md#apilink)

The link for the previous page of resources.

##### \_links.self

> **self**: [`APILink`](README.md#apilink)

The link for the current resource.

#### Source

[packages/server-client/lib/types/APILinks.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/types/APILinks.ts#L9)

***

### ConfigParams

> **ConfigParams**: `object`

Type defining configuration parameters for API requests.

#### See

[https://github.com/vonage/vetch](https://github.com/vonage/vetch) for more information on ResponseTypes.

#### Type declaration

##### apiHost?

> `optional` **apiHost**: `string`

The host for general API requests.

##### appendUserAgent?

> `optional` **appendUserAgent**: `string`

A string to append to the User-Agent header in API requests.

##### meetingsHost?

> `optional` **meetingsHost**: `string`

The host for meetings-related API requests.

##### proactiveHost?

> `optional` **proactiveHost**: `string`

The host for proactive API requests.

##### ~~responseType?~~

> `optional` **responseType**: [`ResponseTypes`](../Vonage%20Vetch/README.md#responsetypes)

The desired response type for API requests.

###### Deprecated

The client will now use the `content-type` header to decode the
response properly

##### restHost?

> `optional` **restHost**: `string`

The host for REST API requests.

##### timeout?

> `optional` **timeout**: `number`

The maximum time, in milliseconds, to wait for API responses.

##### videoHost?

> `optional` **videoHost**: `string`

The host for video-related API requests.

#### Source

[packages/server-client/lib/types/ConfigParams.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/types/ConfigParams.ts#L8)

***

### TransformFunction()

> **TransformFunction**: (`key`) => `string`

#### Parameters

• **key**: `string`

#### Returns

`string`

#### Source

[packages/server-client/lib/transformers.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/transformers.ts#L7)

## Functions

### camelCaseObjectKeys()

> **camelCaseObjectKeys**(...`ts`): `Record`\<`string` \| `number`, `unknown`\>

Transforms the keys of an object to camelCase.

#### Parameters

• ...**ts**: [`Record`\<`string` \| `number`, `unknown`\>, `boolean`, `boolean`]

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with camelCased keys.

#### Source

[packages/server-client/lib/transformers.ts:74](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/transformers.ts#L74)

***

### kebabCaseObjectKeys()

> **kebabCaseObjectKeys**(...`ts`): `Record`\<`string` \| `number`, `unknown`\>

Transforms the keys of an object to kebab-case.

#### Parameters

• ...**ts**: [`Record`\<`string` \| `number`, `unknown`\>, `boolean`, `boolean`]

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with kebab-cased keys.

#### Source

[packages/server-client/lib/transformers.ts:94](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/transformers.ts#L94)

***

### omit()

> **omit**(`keys`, `obj`): `Record`\<`string` \| `number`, `unknown`\>

Omit keys from an object.

#### Parameters

• **keys**: `string`[]

The keys to omit.

• **obj**: `Record`\<`string` \| `number`, `unknown`\>

The object from which to omit keys.

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with omitted keys.

#### Source

[packages/server-client/lib/transformers.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/transformers.ts#L105)

***

### snakeCaseObjectKeys()

> **snakeCaseObjectKeys**(...`ts`): `Record`\<`string` \| `number`, `unknown`\>

Transforms the keys of an object to snake_case.

#### Parameters

• ...**ts**: [`Record`\<`string` \| `number`, `unknown`\>, `boolean`, `boolean`]

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with snake_cased keys.

#### Source

[packages/server-client/lib/transformers.ts:84](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/transformers.ts#L84)

***

### transformObjectKeys()

> **transformObjectKeys**(`transformFn`, `objectToTransform`, `deep`?, `preserve`?): `Record`\<`string` \| `number`, `unknown`\>

Transforms the keys of an object based on a provided transformation function.

#### Parameters

• **transformFn**: [`TransformFunction`](README.md#transformfunction)

The function to transform the object's keys.

• **objectToTransform**: `Record`\<`string` \| `number`, `unknown`\>

The object whose keys are to be transformed.

• **deep?**: `boolean`= `false`

Whether to deeply transform nested object keys.

• **preserve?**: `boolean`= `false`

Whether to preserve the original object's keys.

#### Returns

`Record`\<`string` \| `number`, `unknown`\>

A new object with transformed keys.

#### Source

[packages/server-client/lib/transformers.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/server-client/lib/transformers.ts#L19)
