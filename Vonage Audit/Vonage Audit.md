[**Vonage Audit**](index.md)

***

[Documentation](./HOME) / Vonage Audit

# Vonage Audit

## Enumerations

### AuditEventTypes

Defined in: [audit/lib/enums.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L14)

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

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="account_secret_create"></a> `ACCOUNT_SECRET_CREATE` | `"ACCOUNT_SECRET_CREATE"` | Secret Rotation operation. | [audit/lib/enums.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L63) |
| <a id="account_secret_delete"></a> `ACCOUNT_SECRET_DELETE` | `"ACCOUNT_SECRET_DELETE"` | Secret Rotation operation. | [audit/lib/enums.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L58) |
| <a id="account_update_settings_api"></a> `ACCOUNT_UPDATE_SETTINGS_API` | `"ACCOUNT_UPDATE_SETTINGS_API"` | Account Settings updated via API. | [audit/lib/enums.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L73) |
| <a id="account_update_spammer"></a> `ACCOUNT_UPDATE_SPAMMER` | `"ACCOUNT_UPDATE_SPAMMER"` | Account Settings updated via API. | [audit/lib/enums.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L68) |
| <a id="app_create"></a> `APP_CREATE` | `"APP_CREATE"` | App created. | [audit/lib/enums.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L103) |
| <a id="app_delete"></a> `APP_DELETE` | `"APP_DELETE"` | App deleted. | [audit/lib/enums.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L113) |
| <a id="app_disable"></a> `APP_DISABLE` | `"APP_DISABLE"` | App disabled. | [audit/lib/enums.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L118) |
| <a id="app_enable"></a> `APP_ENABLE` | `"APP_ENABLE"` | App enabled. | [audit/lib/enums.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L123) |
| <a id="app_update"></a> `APP_UPDATE` | `"APP_UPDATE"` | App updated. | [audit/lib/enums.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L108) |
| <a id="autoreload_disable"></a> `AUTORELOAD_DISABLE` | `"AUTORELOAD_DISABLE"` | Automatic reload disabled. | [audit/lib/enums.ts:148](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L148) |
| <a id="autoreload_enable"></a> `AUTORELOAD_ENABLE` | `"AUTORELOAD_ENABLE"` | Automatic reload enabled. | [audit/lib/enums.ts:138](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L138) |
| <a id="autoreload_update"></a> `AUTORELOAD_UPDATE` | `"AUTORELOAD_UPDATE"` | Automatic reload settings updated. | [audit/lib/enums.ts:143](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L143) |
| <a id="ip_whitelist_create"></a> `IP_WHITELIST_CREATE` | `"IP_WHITELIST_CREATE"` | Whitelist IP added. | [audit/lib/enums.ts:128](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L128) |
| <a id="ip_whitelist_delete"></a> `IP_WHITELIST_DELETE` | `"IP_WHITELIST_DELETE"` | Whitelist IP deleted. | [audit/lib/enums.ts:133](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L133) |
| <a id="number_assign"></a> `NUMBER_ASSIGN` | `"NUMBER_ASSIGN"` | Number assigned. | [audit/lib/enums.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L78) |
| <a id="number_linked"></a> `NUMBER_LINKED` | `"NUMBER_LINKED"` | Number linked to Vonage application. | [audit/lib/enums.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L93) |
| <a id="number_release"></a> `NUMBER_RELEASE` | `"NUMBER_RELEASE"` | Number released. | [audit/lib/enums.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L88) |
| <a id="number_unlinked"></a> `NUMBER_UNLINKED` | `"NUMBER_UNLINKED"` | Number unlinked from Vonage application. | [audit/lib/enums.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L98) |
| <a id="number_updated"></a> `NUMBER_UPDATED` | `"NUMBER_UPDATED"` | Number updated. | [audit/lib/enums.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L83) |
| <a id="user_api_keys_update"></a> `USER_API_KEYS_UPDATE` | `"USER_API_KEYS_UPDATE"` | Sub-accounts for user updated. | [audit/lib/enums.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L53) |
| <a id="user_billing_update"></a> `USER_BILLING_UPDATE` | `"USER_BILLING_UPDATE"` | User billing updated. | [audit/lib/enums.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L28) |
| <a id="user_create"></a> `USER_CREATE` | `"USER_CREATE"` | User created. | [audit/lib/enums.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L33) |
| <a id="user_login"></a> `USER_LOGIN` | `"USER_LOGIN"` | User login (Premium Support only). | [audit/lib/enums.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L38) |
| <a id="user_logout"></a> `USER_LOGOUT` | `"USER_LOGOUT"` | User logout (Premium Support only). | [audit/lib/enums.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L43) |
| <a id="user_product_search"></a> `USER_PRODUCT_SEARCH` | `"USER_PRODUCT_SEARCH"` | Relates to searching for CDRs or logs in Dashboard. | [audit/lib/enums.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L48) |
| <a id="user_status"></a> `USER_STATUS` | `"USER_STATUS"` | User status updated. | [audit/lib/enums.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L18) |
| <a id="user_update"></a> `USER_UPDATE` | `"USER_UPDATE"` | User updated. | [audit/lib/enums.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/enums.ts#L23) |

## Classes

### Audit

Defined in: [audit/lib/audit.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/audit.ts#L28)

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

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Audit()

```ts
new Audit(credentials, options?): Audit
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

[`Audit`](./Vonage-Audit.md)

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
authType: AuthenticationType = AuthenticationType.BASIC;
```

Defined in: [audit/lib/audit.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/audit.ts#L33)

The type of authentication used for the client's requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

##### BASE\_PATH

```ts
protected BASE_PATH: string = 'beta';
```

Defined in: [audit/lib/audit.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/audit.ts#L30)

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

##### getConfig()

```ts
getConfig(): ConfigParams
```

Defined in: server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

##### getEvent()

```ts
getEvent(eventId): Promise<AuditEvent>
```

Defined in: [audit/lib/audit.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/audit.ts#L105)

Retrieves a specific audit event by its ID.

###### Parameters

###### eventId

`string`

The ID of the audit event to retrieve.

###### Returns

`Promise`\<[`AuditEvent`](./Vonage-Audit.md)\>

A promise that resolves to the retrieved audit event.

###### Example

Retrieve a specific audit event

```ts
const auditEvent = await auditClient.getEvent('event-id');
console.log(auditEvent.id);
```

##### getEvents()

```ts
getEvents(params): AsyncGenerator<AuditEvent, void, undefined>
```

Defined in: [audit/lib/audit.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/audit.ts#L68)

Retrieves a list of audit events based on specified parameters.

###### Parameters

###### params

[`AuditParams`](./Vonage-Audit.md)

The query parameters for filtering audit events.

###### Returns

`AsyncGenerator`\<[`AuditEvent`](./Vonage-Audit.md), `void`, `undefined`\>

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

## Type Aliases

### AuditEvent

```ts
type AuditEvent = object;
```

Defined in: [audit/lib/types/auditEvent.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/types/auditEvent.ts#L5)

Represents an Audit Event.

#### Type declaration

##### accountId

```ts
accountId: string;
```

The API_KEY of the Vonage API account that the audit event is associated with.

##### context?

```ts
optional context: unknown;
```

Additional context information for the audit event.

##### createdAt

```ts
createdAt: string;
```

The date when the audit event was created.

##### eventType

```ts
eventType: AuditEventTypes | string;
```

The type of the audit event.

##### id

```ts
id: string;
```

UUID of the audit event.

##### source

```ts
source: "CD" | "DEVAPI";
```

The source of the event.

##### sourceCountry

```ts
sourceCountry: string;
```

ISO 3166-1 Alpha-2 country code recorded for the event.

##### sourceDescription

```ts
sourceDescription: "Customer Dashboard" | "Developer API";
```

Description of the audit event source.

##### userEmail?

```ts
optional userEmail: string;
```

Email of the user whose account the audit event is associated with.

##### userId?

```ts
optional userId: string;
```

The ID of the user that the audit event is associated with.

***

### AuditEventListResponse

```ts
type AuditEventListResponse = object;
```

Defined in: [audit/lib/types/auditEventListResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/types/auditEventListResponse.ts#L12)

Represents the response containing a list of audit events.

#### Type declaration

##### \_embedded?

```ts
optional _embedded: object;
```

An object containing an array of audit events.

###### \_embedded.events

```ts
_embedded.events: AuditEvent[];
```

##### \_links

```ts
_links: APILinks;
```

Links associated with the API response.

##### page

```ts
page: AuditEventPage;
```

Information about the pagination and page details.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### AuditEventPage

```ts
type AuditEventPage = object;
```

Defined in: [audit/lib/types/auditEventPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/types/auditEventPage.ts#L4)

Represents information about the pagination of audit events.

#### Type declaration

##### number

```ts
number: number;
```

The current page number.

##### size

```ts
size: number;
```

The number of items per page.

##### totalElements

```ts
totalElements: number;
```

The total number of elements across all pages.

##### totalPages

```ts
totalPages: number;
```

The total number of pages available.

***

### AuditEventResponse

```ts
type AuditEventResponse = object & Pick<AuditEvent, "id" | "source" | "context">;
```

Defined in: [audit/lib/types/auditEventResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/types/auditEventResponse.ts#L11)

Represents an Audit Event.

#### Type declaration

##### account\_id

```ts
account_id: string;
```

The API_KEY of the Vonage API account that the audit event is associated with.

##### created\_at

```ts
created_at: string;
```

The date when the audit event was created.

##### event\_type

```ts
event_type: AuditEventTypes | string;
```

The type of the audit event.

##### source\_country

```ts
source_country: string;
```

ISO 3166-1 Alpha-2 country code recorded for the event.

##### source\_description

```ts
source_description: Pick<AuditEvent, "sourceDescription">;
```

Description of the audit event source.

##### user\_email?

```ts
optional user_email: string;
```

Email of the user whose account the audit event is associated with.

##### user\_id?

```ts
optional user_id: string;
```

The ID of the user that the audit event is associated with.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

***

### AuditParams

```ts
type AuditParams = object;
```

Defined in: [audit/lib/types/auditParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/types/auditParams.ts#L6)

Represents parameters for querying audit events.

#### Type declaration

##### dateFrom?

```ts
optional dateFrom: string;
```

The start date for the audit event query.

##### dateTo?

```ts
optional dateTo: string;
```

The end date for the audit event query.

##### eventType?

```ts
optional eventType: AuditEventTypes | string;
```

The type of the audit event to filter by.

##### page?

```ts
optional page: number;
```

The page number for paginated results.

##### searchText?

```ts
optional searchText: string;
```

Text to search within audit event descriptions.

##### size?

```ts
optional size: number;
```

The number of items per page.

***

### ~~AuditResponse\<T\>~~

```ts
type AuditResponse<T> = VetchResponse<T>;
```

Defined in: [audit/lib/types/auditResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5eff47290ed6f65e3a8da3ee5ac1f624d2939813/packages/audit/lib/types/auditResponse.ts#L6)

#### Type Parameters

• **T**

#### Deprecated

this is not used
