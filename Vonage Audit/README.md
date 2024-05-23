**Vonage Audit** • **Docs**

***

[Documentation](../README.md) / Vonage Audit

# Vonage Audit SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/audit?label=%40vonage%2Faudit&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Audit SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.nexmo.com](https://developer.nexmo.com/).

* [Installation](#installation)
* [Usage](#usage)
* [Promises](#promises)
* [Testing](#testing)

## Installation

We recommend using this SDK as part of the overall [`@vonage/server-sdk` package](https://github.com/vonage/vonage-node-sdk). Please see the main package for installation.

You can also use this SDK standalone if you only need access to just the Audit API.

### With NPM

```bash
npm install @vonage/audit
```

### With Yarn

```bash
yarn add @vonage/audit
```

## Usage

### As part of the Vonage Server SDK

If you are using this SDK as part of the Vonage Server SDK, you can access it as the `audit` property off of the client that you instantiate.

```js
const { Vonage, Auth } = require('@vonage/server-sdk');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};
const vonage = new Vonage(credentials, options);

(async () =>{
  for await (const event of vonage.audit.getEvents()) {
    console.log(event);
  }
})();

```

### Standalone

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk) if you only need to use the Audit API. All you need to do is `require('@vonage/audit')`, and use the returned object to create your own client.

```js
const { Auth } = require('@vonage/auth');
const { Audit } = require('@vonage/number');

const credentials = new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET
});
const options = {};

const auditClient = new Audit(credentials, options);
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await vonage.audit.getEvent(eventId);

vonage.audit.getEvent(eventId)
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

### AuditEventTypes

Audit Events are generated automatically by Vonage as the user interacts with
either a Vonage API or the Vonage Dashboard. Each Audit Event object has a
type and associated metadata.

#### Remarks

The list of supported event types does change from time to time. For
this reason the OPTIONS method is provided to return event types. You can
see how to return the definitive list of event types from the [https://developer.vonage.com/en/audit/code-snippets/get-event-types](https://developer.vonage.com/en/audit/code-snippets/get-event-types)

#### See

Documentation [https://developer.vonage.com/en/audit/concepts/audit-events](https://developer.vonage.com/en/audit/concepts/audit-events)

#### Enumeration Members

##### ACCOUNT\_SECRET\_CREATE

> **ACCOUNT\_SECRET\_CREATE**: `"ACCOUNT_SECRET_CREATE"`

Secret Rotation operation.

###### Source

[audit/lib/enums.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L63)

##### ACCOUNT\_SECRET\_DELETE

> **ACCOUNT\_SECRET\_DELETE**: `"ACCOUNT_SECRET_DELETE"`

Secret Rotation operation.

###### Source

[audit/lib/enums.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L58)

##### ACCOUNT\_UPDATE\_SETTINGS\_API

> **ACCOUNT\_UPDATE\_SETTINGS\_API**: `"ACCOUNT_UPDATE_SETTINGS_API"`

Account Settings updated via API.

###### Source

[audit/lib/enums.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L73)

##### ACCOUNT\_UPDATE\_SPAMMER

> **ACCOUNT\_UPDATE\_SPAMMER**: `"ACCOUNT_UPDATE_SPAMMER"`

Account Settings updated via API.

###### Source

[audit/lib/enums.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L68)

##### APP\_CREATE

> **APP\_CREATE**: `"APP_CREATE"`

App created.

###### Source

[audit/lib/enums.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L103)

##### APP\_DELETE

> **APP\_DELETE**: `"APP_DELETE"`

App deleted.

###### Source

[audit/lib/enums.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L113)

##### APP\_DISABLE

> **APP\_DISABLE**: `"APP_DISABLE"`

App disabled.

###### Source

[audit/lib/enums.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L118)

##### APP\_ENABLE

> **APP\_ENABLE**: `"APP_ENABLE"`

App enabled.

###### Source

[audit/lib/enums.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L123)

##### APP\_UPDATE

> **APP\_UPDATE**: `"APP_UPDATE"`

App updated.

###### Source

[audit/lib/enums.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L108)

##### AUTORELOAD\_DISABLE

> **AUTORELOAD\_DISABLE**: `"AUTORELOAD_DISABLE"`

Automatic reload disabled.

###### Source

[audit/lib/enums.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L148)

##### AUTORELOAD\_ENABLE

> **AUTORELOAD\_ENABLE**: `"AUTORELOAD_ENABLE"`

Automatic reload enabled.

###### Source

[audit/lib/enums.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L138)

##### AUTORELOAD\_UPDATE

> **AUTORELOAD\_UPDATE**: `"AUTORELOAD_UPDATE"`

Automatic reload settings updated.

###### Source

[audit/lib/enums.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L143)

##### IP\_WHITELIST\_CREATE

> **IP\_WHITELIST\_CREATE**: `"IP_WHITELIST_CREATE"`

Whitelist IP added.

###### Source

[audit/lib/enums.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L128)

##### IP\_WHITELIST\_DELETE

> **IP\_WHITELIST\_DELETE**: `"IP_WHITELIST_DELETE"`

Whitelist IP deleted.

###### Source

[audit/lib/enums.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L133)

##### NUMBER\_ASSIGN

> **NUMBER\_ASSIGN**: `"NUMBER_ASSIGN"`

Number assigned.

###### Source

[audit/lib/enums.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L78)

##### NUMBER\_LINKED

> **NUMBER\_LINKED**: `"NUMBER_LINKED"`

Number linked to Vonage application.

###### Source

[audit/lib/enums.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L93)

##### NUMBER\_RELEASE

> **NUMBER\_RELEASE**: `"NUMBER_RELEASE"`

Number released.

###### Source

[audit/lib/enums.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L88)

##### NUMBER\_UNLINKED

> **NUMBER\_UNLINKED**: `"NUMBER_UNLINKED"`

Number unlinked from Vonage application.

###### Source

[audit/lib/enums.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L98)

##### NUMBER\_UPDATED

> **NUMBER\_UPDATED**: `"NUMBER_UPDATED"`

Number updated.

###### Source

[audit/lib/enums.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L83)

##### USER\_API\_KEYS\_UPDATE

> **USER\_API\_KEYS\_UPDATE**: `"USER_API_KEYS_UPDATE"`

Sub-accounts for user updated.

###### Source

[audit/lib/enums.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L53)

##### USER\_BILLING\_UPDATE

> **USER\_BILLING\_UPDATE**: `"USER_BILLING_UPDATE"`

User billing updated.

###### Source

[audit/lib/enums.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L28)

##### USER\_CREATE

> **USER\_CREATE**: `"USER_CREATE"`

User created.

###### Source

[audit/lib/enums.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L33)

##### USER\_LOGIN

> **USER\_LOGIN**: `"USER_LOGIN"`

User login (Premium Support only).

###### Source

[audit/lib/enums.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L38)

##### USER\_LOGOUT

> **USER\_LOGOUT**: `"USER_LOGOUT"`

User logout (Premium Support only).

###### Source

[audit/lib/enums.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L43)

##### USER\_PRODUCT\_SEARCH

> **USER\_PRODUCT\_SEARCH**: `"USER_PRODUCT_SEARCH"`

Relates to searching for CDRs or logs in Dashboard.

###### Source

[audit/lib/enums.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L48)

##### USER\_STATUS

> **USER\_STATUS**: `"USER_STATUS"`

User status updated.

###### Source

[audit/lib/enums.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L18)

##### USER\_UPDATE

> **USER\_UPDATE**: `"USER_UPDATE"`

User updated.

###### Source

[audit/lib/enums.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/enums.ts#L23)

## Classes

### Audit

Represents an SDK client for interacting with audit-related functionality.

#### Remarks

This client is only available as a standalone client. It cannot be
instantiated from a Vonage client.

#### Example

Create a standalone Audit client

```ts
import { Audit } from '@vonage/audit';

const auditClient = new Audit({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Audit()

> **new Audit**(`credentials`, `options`?): [`Audit`](README.md#audit)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Audit`](README.md#audit)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`constructor`](../Vonage%20Server%20Client/README.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Properties

##### BASE\_PATH

> `protected` **BASE\_PATH**: `string` = `'beta'`

###### Source

[audit/lib/audit.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/audit.ts#L30)

##### auth

> `protected` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`auth`](../Vonage%20Server%20Client/README.md#auth)

###### Source

server-client/dist/client.d.ts:19

##### authType

> **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.BASIC`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[audit/lib/audit.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/audit.ts#L33)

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

##### getEvent()

> **getEvent**(`eventId`): `Promise`\<[`AuditEvent`](README.md#auditevent)\>

Retrieves a specific audit event by its ID.

###### Parameters

• **eventId**: `string`

The ID of the audit event to retrieve.

###### Returns

`Promise`\<[`AuditEvent`](README.md#auditevent)\>

A promise that resolves to the retrieved audit event.

###### Example

Retrieve a specific audit event

```ts
const auditEvent = await auditClient.getEvent('event-id');
console.log(auditEvent.id);
```

###### Source

[audit/lib/audit.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/audit.ts#L105)

##### getEvents()

> **getEvents**(`params`): `AsyncGenerator`\<[`AuditEvent`](README.md#auditevent), `void`, `undefined`\>

Retrieves a list of audit events based on specified parameters.

###### Parameters

• **params**: [`AuditParams`](README.md#auditparams)

The query parameters for filtering audit events.

###### Returns

`AsyncGenerator`\<[`AuditEvent`](README.md#auditevent), `void`, `undefined`\>

An async generator that yields audit events.

###### Example

Retrieve a list of audit events

```ts
const auditEvents = auditClient.getEvents({
  page: 1,
  size: 10,
  dateFrom: '2021-01-01T00:00:00Z',
  dateTo: '2021-01-31T23:59:59Z',
  eventType: 'message',
  search: 'search term'
});

for await (const event of auditEvents) {
  console.log(event.id);
  console.log(event.type);
  console.log(event.created);
  console.log(event.accountId);
  console.log(event.requestId);
  console.log(event.request);
  console.log(event.response);
  console.log(event.ipAddress);
  console.log(event.country);
  console.log(event.msisdn);
}
```

###### Source

[audit/lib/audit.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/audit.ts#L68)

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

## Type Aliases

### AuditEvent

> **AuditEvent**: `object`

Represents an Audit Event.

#### Type declaration

##### accountId

> **accountId**: `string`

The API_KEY of the Vonage API account that the audit event is associated with.

##### context?

> `optional` **context**: `unknown`

Additional context information for the audit event.

##### createdAt

> **createdAt**: `string`

The date when the audit event was created.

##### eventType

> **eventType**: [`AuditEventTypes`](README.md#auditeventtypes) \| `string`

The type of the audit event.

##### id

> **id**: `string`

UUID of the audit event.

##### source

> **source**: `"CD"` \| `"DEVAPI"`

The source of the event.

##### sourceCountry

> **sourceCountry**: `string`

ISO 3166-1 Alpha-2 country code recorded for the event.

##### sourceDescription

> **sourceDescription**: `"Customer Dashboard"` \| `"Developer API"`

Description of the audit event source.

##### userEmail?

> `optional` **userEmail**: `string`

Email of the user whose account the audit event is associated with.

##### userId?

> `optional` **userId**: `string`

The ID of the user that the audit event is associated with.

#### Source

[audit/lib/types/auditEvent.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/types/auditEvent.ts#L5)

***

### AuditEventListResponse

> **AuditEventListResponse**: `object`

Represents the response containing a list of audit events.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### \_embedded?

> `optional` **\_embedded**: `object`

An object containing an array of audit events.

##### \_embedded.events

> **events**: [`AuditEvent`](README.md#auditevent)[]

##### \_links

> **\_links**: [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Links associated with the API response.

##### page

> **page**: [`AuditEventPage`](README.md#auditeventpage)

Information about the pagination and page details.

#### Source

[audit/lib/types/auditEventListResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/types/auditEventListResponse.ts#L12)

***

### AuditEventPage

> **AuditEventPage**: `object`

Represents information about the pagination of audit events.

#### Type declaration

##### number

> **number**: `number`

The current page number.

##### size

> **size**: `number`

The number of items per page.

##### totalElements

> **totalElements**: `number`

The total number of elements across all pages.

##### totalPages

> **totalPages**: `number`

The total number of pages available.

#### Source

[audit/lib/types/auditEventPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/types/auditEventPage.ts#L4)

***

### AuditEventResponse

> **AuditEventResponse**: `object` & `Pick`\<[`AuditEvent`](README.md#auditevent), `"id"` \| `"source"` \| `"context"`\>

Represents an Audit Event.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

#### Type declaration

##### account\_id

> **account\_id**: `string`

The API_KEY of the Vonage API account that the audit event is associated with.

##### created\_at

> **created\_at**: `string`

The date when the audit event was created.

##### event\_type

> **event\_type**: [`AuditEventTypes`](README.md#auditeventtypes) \| `string`

The type of the audit event.

##### source\_country

> **source\_country**: `string`

ISO 3166-1 Alpha-2 country code recorded for the event.

##### source\_description

> **source\_description**: `Pick`\<[`AuditEvent`](README.md#auditevent), `"sourceDescription"`\>

Description of the audit event source.

##### user\_email?

> `optional` **user\_email**: `string`

Email of the user whose account the audit event is associated with.

##### user\_id?

> `optional` **user\_id**: `string`

The ID of the user that the audit event is associated with.

#### Source

[audit/lib/types/auditEventResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/types/auditEventResponse.ts#L11)

***

### AuditParams

> **AuditParams**: `object`

Represents parameters for querying audit events.

#### Type declaration

##### dateFrom?

> `optional` **dateFrom**: `string`

The start date for the audit event query.

##### dateTo?

> `optional` **dateTo**: `string`

The end date for the audit event query.

##### eventType?

> `optional` **eventType**: [`AuditEventTypes`](README.md#auditeventtypes) \| `string`

The type of the audit event to filter by.

##### page?

> `optional` **page**: `number`

The page number for paginated results.

##### searchText?

> `optional` **searchText**: `string`

Text to search within audit event descriptions.

##### size?

> `optional` **size**: `number`

The number of items per page.

#### Source

[audit/lib/types/auditParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/types/auditParams.ts#L6)

***

### ~~AuditResponse\<T\>~~

> **AuditResponse**\<`T`\>: [`VetchResponse`](../Vonage%20Vetch/README.md#vetchresponset)\<`T`\>

#### Deprecated

this is not used

#### Type parameters

• **T**

#### Source

[audit/lib/types/auditResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/audit/lib/types/auditResponse.ts#L6)
