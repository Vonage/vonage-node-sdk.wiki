[**Vonage Accounts**](index.md) • **Docs**

***

[Documentation](../packages.md) / Vonage Accounts

# Vonage Accounts

## Classes

### Accounts

Client class to interact with the Account API which enables users to manage
their Vonage API Account programmatically.

#### See

[https://developer.nexmo.com/en/account/overview](https://developer.nexmo.com/en/account/overview)

#### Examples

Create a standalone Account client

```ts
import { Accounts } from '@vonage/account';

const accountClient = new Accounts({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

Create an Account client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  apiKey: VONAGE_API_KEY,
  apiSecret: VONAGE_API_SECRET
});

const accountClient = vonage.account;
```

#### Extends

- [`Client`](../Vonage%20Server%20Client/globals.md#client)

#### Constructors

##### new Accounts()

```ts
new Accounts(credentials, options?): Accounts
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/globals.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/globals.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Accounts`](globals.md#accounts)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client/globals.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client/globals.md#auth)

###### Source

server-client/dist/client.d.ts:19

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.QUERY_KEY_SECRET;
```

###### See

[Client.authType](../Vonage%20Messages/globals.md#authtype)

###### Overrides

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client/globals.md#authtype)

###### Source

[accounts/lib/accounts.ts:44](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/accounts.ts#L44)

##### config

```ts
protected config: ConfigParams;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client/globals.md#config)

###### Source

server-client/dist/client.d.ts:23

##### transformers

```ts
static transformers: __module;
```

Static property containing utility transformers.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client/globals.md#transformers)

###### Source

server-client/dist/client.d.ts:11

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client/globals.md#addauthenticationtorequest)

###### Source

server-client/dist/client.d.ts:37

##### getBalance()

```ts
getBalance(): Promise<GetBalanceResponse>
```

Retrieves the current balance of the Vonage API account.

###### Returns

`Promise`\<[`GetBalanceResponse`](globals.md#getbalanceresponse)\>

The current balance of the account in EUR.

###### See

[https://rest.nexmo.com/account/get-balance](https://rest.nexmo.com/account/get-balance)

###### Example

```ts
const balance = await accontClient.getBalance();

console.log(`The current account balance is ${balance.value} ${balance.currency}`);
console.log(`Auto-reload is ${balance.autoReload ? 'enabled' : 'disabled'}`);
```

###### Source

[accounts/lib/accounts.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/accounts.ts#L58)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Parses the response based on its content type.

###### Type parameters

• **T**

The expected type of the parsed response data.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The request options.

• **response**: `Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`parseResponse`](../Vonage%20Server%20Client/globals.md#parseresponse)

###### Source

server-client/dist/client.d.ts:134

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

Prepares the body for the request based on the content type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`prepareBody`](../Vonage%20Server%20Client/globals.md#preparebody)

###### Source

server-client/dist/client.d.ts:124

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`prepareRequest`](../Vonage%20Server%20Client/globals.md#preparerequest)

###### Source

server-client/dist/client.d.ts:117

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Sends a DELETE request to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client/globals.md#senddeleterequest)

###### Source

server-client/dist/client.d.ts:44

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request with form data to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client/globals.md#sendformsubmitrequest)

###### Source

server-client/dist/client.d.ts:52

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Sends a GET request to the specified URL with optional query parameters.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendGetRequest`](../Vonage%20Server%20Client/globals.md#sendgetrequest)

###### Source

server-client/dist/client.d.ts:60

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PATCH request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client/globals.md#sendpatchrequest)

###### Source

server-client/dist/client.d.ts:70

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendPostRequest`](../Vonage%20Server%20Client/globals.md#sendpostrequest)

###### Source

server-client/dist/client.d.ts:80

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PUT request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendPutRequest`](../Vonage%20Server%20Client/globals.md#sendputrequest)

###### Source

server-client/dist/client.d.ts:90

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendRequest`](../Vonage%20Server%20Client/globals.md#sendrequest)

###### Source

server-client/dist/client.d.ts:110

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type parameters

• **T**

###### Parameters

• **method**: `POST` \| `PUT` \| `PATCH`

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client/globals.md#sendrequestwithdata)

###### Source

server-client/dist/client.d.ts:101

##### topUpBalance()

```ts
topUpBalance(trx): Promise<TopUpBalanceResponse>
```

Tops up the account balance when auto-reload is enabled.
The top-up amount corresponds to the amount added when auto-reload was enabled.

###### Parameters

• **trx**: `string`

The transaction reference for the balance addition and auto-reload activation.

###### Returns

`Promise`\<[`TopUpBalanceResponse`](globals.md#topupbalanceresponse)\>

Response indicating the success of the operation.

###### See

[https://rest.nexmo.com/account/top-up](https://rest.nexmo.com/account/top-up)

###### Example

```ts
const response = await accountClient.topUpBalance('00X123456Y7890123Z');

if (response['error-code'] === '200') {
  console.log(`The account balance has been topped up`);
} else {
  console.log(`The account balance could not be topped up`);
}
```

###### Source

[accounts/lib/accounts.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/accounts.ts#L83)

##### updateAccountCallbacks()

```ts
updateAccountCallbacks(callbacks): Promise<AccountUpdateResponse>
```

Updates the default webhook URLs associated with the account for:
- Inbound SMS messages
- Delivery receipts

###### Parameters

• **callbacks**: [`AccountCallbacks`](globals.md#accountcallbacks)

The new callback URLs for the account.

###### Returns

`Promise`\<[`AccountUpdateResponse`](globals.md#accountupdateresponse)\>

Details of the updated or current settings.

###### See

[https://rest.nexmo.com/account/settings](https://rest.nexmo.com/account/settings)

###### Example

```ts
const callbacks = {
  moCallBackUrl: 'https://example.com/webhooks/inbound-sms',
  drCallBackUrl: 'https://example.com/webhooks/delivery-receipts',
};

const response = await accountClient.updateAccountCallbacks(callbacks);

for (const [key, value] of Object.entries(response)) {
  console.log(`New ${key}: ${value}`);
}
```

###### Source

[accounts/lib/accounts.ts:112](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/accounts.ts#L112)

***

### Secrets

Client class to interact with the Account API to create secrets in
their Vonage API Account programmatically.

#### Remarks

This client is only available as a standalone client. It cannot be
instantiated from the server-sdk package.

#### Example

Create a standalone Secret client

```ts
import { Secrets } from '@vonage/account';

const secretClient = new Secrets({
 apiKey: VONAGE_API_KEY,
 apiSecret: VONAGE_API_SECRET
});
```

#### Extends

- [`Client`](../Vonage%20Server%20Client/globals.md#client)

#### Constructors

##### new Secrets()

```ts
new Secrets(credentials, options?): Secrets
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/globals.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/globals.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Secrets`](globals.md#secrets)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client/globals.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client/globals.md#auth)

###### Source

server-client/dist/client.d.ts:19

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.BASIC;
```

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client/globals.md#authtype)

###### Source

[accounts/lib/secrets.ts:26](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/secrets.ts#L26)

##### config

```ts
protected config: ConfigParams;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client/globals.md#config)

###### Source

server-client/dist/client.d.ts:23

##### transformers

```ts
static transformers: __module;
```

Static property containing utility transformers.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`transformers`](../Vonage%20Server%20Client/globals.md#transformers)

###### Source

server-client/dist/client.d.ts:11

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

Adds the appropriate authentication headers or parameters to the request based on the authentication type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The request options to which authentication needs to be added.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)\>

- The request options with the added authentication.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`addAuthenticationToRequest`](../Vonage%20Server%20Client/globals.md#addauthenticationtorequest)

###### Source

server-client/dist/client.d.ts:37

##### createSecret()

```ts
createSecret(apiKey, secret): Promise<APISecretResponse>
```

Create a new API secret for a given API key.

###### Parameters

• **apiKey**: `string`

The API key to manage secrets for.

• **secret**: `string`

The new secret. It must follow the provided rules:
  - Minimum 8 characters.
  - Maximum 25 characters.
  - At least 1 lowercase character.
  - At least 1 uppercase character.
  - At least 1 digit.

###### Returns

`Promise`\<[`APISecretResponse`](globals.md#apisecretresponse)\>

A promise that resolves to an object representing the created API secret.

###### Example

```ts
const { id } = await secretClient.createSecret(
 'new-api-key',
 'SuperSecret123!'
);

console.log(`Created secret with ID ${id}`);
```

###### Source

[accounts/lib/secrets.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/secrets.ts#L49)

##### deleteSecret()

```ts
deleteSecret(apiKey, id): Promise<void>
```

Revoke (delete) an existing API secret for a given API key.

###### Parameters

• **apiKey**: `string`

The API key to manage secrets for.

• **id**: `string`

The ID of the API secret to revoke.

###### Returns

`Promise`\<`void`\>

A promise that resolves when the secret has been revoked.

###### Example

```ts
await secretClient.deleteSecret('my-api-key', 'my-secret-id');
```

###### Source

[accounts/lib/secrets.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/secrets.ts#L70)

##### getSecret()

```ts
getSecret(apiKey, id): Promise<APISecretResponse>
```

Retrieve the details of a specific API secret for a given API key.

###### Parameters

• **apiKey**: `string`

The API key to manage secrets for.

• **id**: `string`

The ID of the API secret to retrieve.

###### Returns

`Promise`\<[`APISecretResponse`](globals.md#apisecretresponse)\>

A promise that resolves to an object representing the API secret.

###### Example

```ts
const { id } = await secretClient.getSecret('my-api-key', 'my-secret-id');
console.log(`Secret with ID ${id} has been retrieved`);
```

###### Source

[accounts/lib/secrets.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/secrets.ts#L88)

##### listSecrets()

```ts
listSecrets(apiKey): Promise<ListAPISecretsResponse>
```

List all the secrets associated with a particular API key.

###### Parameters

• **apiKey**: `string`

The API key for which to list secrets.

###### Returns

`Promise`\<[`ListAPISecretsResponse`](globals.md#listapisecretsresponse)\>

A promise that resolves to an object containing a list of API secrets.

###### Example

```ts
const response = await secretClient.listSecrets('my-api-key');

for (const secret of response._embedded.secrets) {
  console.log(`Secret with ID ${secret.id} has been retrieved`);
}
```

###### Source

[accounts/lib/secrets.ts:112](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/secrets.ts#L112)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

Parses the response based on its content type.

###### Type parameters

• **T**

The expected type of the parsed response data.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The request options.

• **response**: `Response`

The raw response from the request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The parsed response.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`parseResponse`](../Vonage%20Server%20Client/globals.md#parseresponse)

###### Source

server-client/dist/client.d.ts:134

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

Prepares the body for the request based on the content type.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The request options.

###### Returns

`undefined` \| `string`

- The prepared request body as a string or undefined.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`prepareBody`](../Vonage%20Server%20Client/globals.md#preparebody)

###### Source

server-client/dist/client.d.ts:124

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

Prepares the request with necessary headers, authentication, and query parameters.

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The initial request options.

###### Returns

`Promise`\<[`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)\>

- The modified request options.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`prepareRequest`](../Vonage%20Server%20Client/globals.md#preparerequest)

###### Source

server-client/dist/client.d.ts:117

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

Sends a DELETE request to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the DELETE request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the DELETE request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendDeleteRequest`](../Vonage%20Server%20Client/globals.md#senddeleterequest)

###### Source

server-client/dist/client.d.ts:44

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request with form data to the specified URL.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**: `Record`\<`string`, `string`\>

Optional payload containing form data to send with the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendFormSubmitRequest`](../Vonage%20Server%20Client/globals.md#sendformsubmitrequest)

###### Source

server-client/dist/client.d.ts:52

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

Sends a GET request to the specified URL with optional query parameters.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the GET request.

• **queryParams?**

Optional query parameters to append to the URL. These should be compatible with Node's URLSearchParams.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the GET request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendGetRequest`](../Vonage%20Server%20Client/globals.md#sendgetrequest)

###### Source

server-client/dist/client.d.ts:60

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PATCH request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PATCH request.

• **payload?**

Optional payload to be sent as the body of the PATCH request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the PATCH request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendPatchRequest`](../Vonage%20Server%20Client/globals.md#sendpatchrequest)

###### Source

server-client/dist/client.d.ts:70

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a POST request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the POST request.

• **payload?**

Optional payload to be sent as the body of the POST request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the POST request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendPostRequest`](../Vonage%20Server%20Client/globals.md#sendpostrequest)

###### Source

server-client/dist/client.d.ts:80

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

Sends a PUT request to the specified URL with an optional payload.

###### Type parameters

• **T**

###### Parameters

• **url**: `string`

The URL endpoint for the PUT request.

• **payload?**

Optional payload to be sent as the body of the PUT request.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the PUT request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendPutRequest`](../Vonage%20Server%20Client/globals.md#sendputrequest)

###### Source

server-client/dist/client.d.ts:90

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

Sends a request adding necessary headers, handling authentication, and parsing the response.

###### Type parameters

• **T**

###### Parameters

• **request**: [`VetchOptions`](../Vonage%20Vetch/globals.md#vetchoptions)

The options defining the request, including URL, method, headers, and data.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The parsed response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendRequest`](../Vonage%20Server%20Client/globals.md#sendrequest)

###### Source

server-client/dist/client.d.ts:110

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type parameters

• **T**

###### Parameters

• **method**: `POST` \| `PUT` \| `PATCH`

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

• **url**: `string`

The URL endpoint for the request.

• **payload?**

Optional payload to be sent as the body of the request, JSON-encoded.

###### Returns

`Promise`\<[`VetchResponse`](../Vonage%20Vetch/globals.md#vetchresponset)\<`T`\>\>

- The response from the request.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`sendRequestWithData`](../Vonage%20Server%20Client/globals.md#sendrequestwithdata)

###### Source

server-client/dist/client.d.ts:101

## Type Aliases

### APISecretResponse

```ts
type APISecretResponse: APILinks & object;
```

Represents the response structure for an individual API secret.

#### Remarks

Many of the Vonage APIs are accessed using an API key and secret. It is recommended to manage
and occasionally rotate these secrets for security purposes. This structure provides details
for a single API secret.

#### See

[APILinks](../Vonage%20Server%20Client/globals.md#apilinks)

#### Type declaration

##### created\_at

```ts
created_at: string;
```

The timestamp indicating when the API secret was created.

##### id

```ts
id: string;
```

The unique identifier for the API secret.

#### Source

[accounts/lib/types/Response/APISecretResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/types/Response/APISecretResponse.ts#L13)

***

### AccountCallbacks

```ts
type AccountCallbacks: object;
```

Represents the callbacks associated with an account.

#### Type declaration

##### drCallBackUrl?

```ts
optional drCallBackUrl: string;
```

The webhook URL that Vonage makes a request to when a
delivery receipt is available for an SMS sent by one of your Vonage numbers.

###### Remarks

Send an empty string to unset this value.

##### moCallBackUrl?

```ts
optional moCallBackUrl: string;
```

The default webhook URL for inbound SMS. If an SMS is received at a Vonage
number that does not have its own inboud SMS webhook configured, Vonage
makes a request here.

###### Remarks

Send an empty string to unset this value.

#### Source

[accounts/lib/types/AccountCallbacks.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/types/AccountCallbacks.ts#L4)

***

### AccountUpdateResponse

```ts
type AccountUpdateResponse: object;
```

Represents the response structure when updating account settings.

#### Remarks

Settings were updated if supplied; the details of the current settings are included in the response.

#### Type declaration

##### dr-callback-url

```ts
dr-callback-url: string;
```

The current or updated delivery receipt webhook URI.

##### max-calls-per-second

```ts
max-calls-per-second: number;
```

The maximum number of API calls per second.

##### max-inbound-request

```ts
max-inbound-request: number;
```

The maximum number of inbound messages per second.

##### max-outbound-request

```ts
max-outbound-request: number;
```

The maximum number of outbound messages per second.

##### mo-callback-url

```ts
mo-callback-url: string;
```

The current or updated inbound message webhook URI.

#### Source

[accounts/lib/types/Response/AccountUpdateResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/types/Response/AccountUpdateResponse.ts#L7)

***

### GetBalanceResponse

```ts
type GetBalanceResponse: object;
```

Represents the response structure when querying for account balance.

#### Type declaration

##### autoReload

```ts
autoReload: boolean;
```

Indicates if the auto-reload feature is enabled.

##### value

```ts
value: number;
```

The current balance value.

#### Source

[accounts/lib/types/Response/GetBalanceResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/types/Response/GetBalanceResponse.ts#L4)

***

### ListAPISecretsResponse

```ts
type ListAPISecretsResponse: APILinks & object;
```

Represents the response structure when listing API secrets.

#### Remarks

Many of the Vonage APIs are accessed using an API key and secret. It is recommended that you
change or "rotate" your secrets from time to time for security purposes. This section provides
the API interface for achieving this. Note: to work on secrets for your secondary accounts,
you may authenticate with your primary credentials and supply the secondary API keys as URL
parameters to these API endpoints.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

Contains the embedded secrets information.

##### \_embedded.secrets

```ts
secrets: APISecretResponse[];
```

An array of API secrets.

###### See

[APISecretResponse](globals.md#apisecretresponse)

#### Source

[accounts/lib/types/Response/ListAPISecretsResponse.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/types/Response/ListAPISecretsResponse.ts#L16)

***

### TopUpBalanceResponse

```ts
type TopUpBalanceResponse: object;
```

Represents the response structure when performing a top-up operation for account balance.

#### Remarks

You can top up your account using this API when you have enabled auto-reload in the dashboard.
The amount added by the top-up operation will be the same amount as was added in the payment when
auto-reload was enabled. Your account balance is checked every 5-10 minutes and if it falls below
the threshold and auto-reload is enabled, then it will be topped up automatically. Use this endpoint
if you need to top up at times when your credit may be exhausted more quickly than the auto-reload
may occur.

#### Type declaration

##### error-code

```ts
error-code: string;
```

The code associated with any potential errors during the top-up process.

##### error-code-label

```ts
error-code-label: string;
```

A descriptive label for the error code.

#### Source

[accounts/lib/types/Response/TopUpBalanceResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/b2381cb6b9480e62ca5a46f8774d352f60ad561c/packages/accounts/lib/types/Response/TopUpBalanceResponse.ts#L12)
