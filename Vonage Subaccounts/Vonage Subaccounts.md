[**Vonage Subaccounts**](index.md)

***

[Documentation](./HOME) / Vonage Subaccounts

# Vonage Subaccounts

## Classes

### SubAccounts

Defined in: [subaccounts/lib/subaccount.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L29)

Represents a client for interacting with Vonage Subaccounts API. This class provides methods
for managing subaccounts, credit transfers, balance transfers, and number transfers.

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new SubAccounts()

```ts
new SubAccounts(credentials, options?): SubAccounts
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

[`SubAccounts`](./Vonage-Subaccounts.md)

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
protected authType: AuthenticationType = AuthenticationType.BASIC;
```

Defined in: [subaccounts/lib/subaccount.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L30)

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

##### createSubAccount()

```ts
createSubAccount(subAccount): Promise<SubAccount>
```

Defined in: [subaccounts/lib/subaccount.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L73)

Creates a new subaccount under the primary account.

###### Parameters

###### subAccount

[`SubAccountCreateParameters`](./Vonage-Subaccounts.md)

The parameters for creating the subaccount.

###### Returns

`Promise`\<[`SubAccount`](./Vonage-Subaccounts.md)\>

A promise that resolves to the created subaccount information.

##### getConfig()

```ts
getConfig(): ConfigParams
```

Defined in: server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

##### getPrimaryAccount()

```ts
getPrimaryAccount(): Promise<Account>
```

Defined in: [subaccounts/lib/subaccount.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L60)

Retrieves information about the primary account associated with the subaccounts.

###### Returns

`Promise`\<[`Account`](./Vonage-Subaccounts.md)\>

A promise that resolves to information about the primary account.

##### getSubAccount()

```ts
getSubAccount(subAccountId): Promise<SubAccount>
```

Defined in: [subaccounts/lib/subaccount.ts:90](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L90)

Retrieves information about a specific subaccount by its ID.

###### Parameters

###### subAccountId

`string`

The ID of the subaccount to retrieve.

###### Returns

`Promise`\<[`SubAccount`](./Vonage-Subaccounts.md)\>

A promise that resolves to the subaccount information.

##### getSubAccountPage()

```ts
getSubAccountPage(): Promise<SubAccountResponsePage>
```

Defined in: [subaccounts/lib/subaccount.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L37)

Retrieves a page of subaccounts associated with the primary account.

###### Returns

`Promise`\<[`SubAccountResponsePage`](./Vonage-Subaccounts.md)\>

A promise that resolves to a page of subaccount information.

##### listBalanceTransfers()

```ts
listBalanceTransfers(params): Promise<BalanceTransfer[]>
```

Defined in: [subaccounts/lib/subaccount.ts:159](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L159)

Retrieves a list of balance transfers that have taken place for a primary account within a specified time period.

###### Parameters

###### params

[`BalanceTransferListParameters`](./Vonage-Subaccounts.md)

The parameters for filtering balance transfers.

###### Returns

`Promise`\<[`BalanceTransfer`](./Vonage-Subaccounts.md)[]\>

A promise that resolves to an array of balance transfer information.

##### listCreditTransfers()

```ts
listCreditTransfers(params): Promise<CreditTransfer[]>
```

Defined in: [subaccounts/lib/subaccount.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L123)

Retrieves a list of credit transfers that have taken place for a primary account within a specified time period.

###### Parameters

###### params

[`CreditTransferListParameters`](./Vonage-Subaccounts.md)

The parameters for filtering the list of credit transfers.

###### Returns

`Promise`\<[`CreditTransfer`](./Vonage-Subaccounts.md)[]\>

A promise that resolves to an array of credit transfer information.

##### listSubAccounts()

```ts
listSubAccounts(): Promise<SubAccount[]>
```

Defined in: [subaccounts/lib/subaccount.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L50)

Retrieves a list of subaccounts associated with the primary account.

###### Returns

`Promise`\<[`SubAccount`](./Vonage-Subaccounts.md)[]\>

A promise that resolves to an array of subaccount information.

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

##### transferBalance()

```ts
transferBalance(params): Promise<BalanceTransfer>
```

Defined in: [subaccounts/lib/subaccount.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L178)

Transfers balance between a primary account and one of its subaccounts.

###### Parameters

###### params

[`BalanceTransferParameters`](./Vonage-Subaccounts.md)

The parameters for the balance transfer.

###### Returns

`Promise`\<[`BalanceTransfer`](./Vonage-Subaccounts.md)\>

A promise that resolves to the details of the balance transfer.

##### transferCredit()

```ts
transferCredit(params): Promise<CreditTransfer>
```

Defined in: [subaccounts/lib/subaccount.ts:142](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L142)

Transfers credit limit between a primary account and one of its subaccounts.

###### Parameters

###### params

[`CreditTransferParameters`](./Vonage-Subaccounts.md)

The parameters for transferring credit.

###### Returns

`Promise`\<[`CreditTransfer`](./Vonage-Subaccounts.md)\>

A promise that resolves to information about the credit transfer.

##### transferNumber()

```ts
transferNumber(params): Promise<NumberTransfer>
```

Defined in: [subaccounts/lib/subaccount.ts:197](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L197)

Transfers a phone number from one account to another.

###### Parameters

###### params

[`NumberTransfer`](./Vonage-Subaccounts.md)

The parameters for the number transfer.

###### Returns

`Promise`\<[`NumberTransfer`](./Vonage-Subaccounts.md)\>

A promise that resolves to the details of the number transfer.

##### updateSubAccount()

```ts
updateSubAccount(subAccountId, params): Promise<SubAccount>
```

Defined in: [subaccounts/lib/subaccount.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/subaccount.ts#L105)

Modifies one or more properties of a specific subaccount.

###### Parameters

###### subAccountId

`string`

The ID of the subaccount to modify.

###### params

[`SubAccountModifyParameters`](./Vonage-Subaccounts.md)

The parameters for modifying the subaccount.

###### Returns

`Promise`\<[`SubAccount`](./Vonage-Subaccounts.md)\>

A promise that resolves to the modified subaccount information.

## Type Aliases

### Account

```ts
type Account = object;
```

Defined in: [subaccounts/lib/types/account.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/account.ts#L5)

Type definition representing an account, which includes properties such as
`apiKey`, `name`, `createdAt`, `suspended`, `balance`, and `creditLimit`.

#### Type declaration

##### apiKey

```ts
apiKey: string;
```

The API key associated with the account.

##### balance

```ts
balance: number;
```

The balance of the account.

##### createdAt

```ts
createdAt: string;
```

The creation date and time of the account.

##### creditLimit

```ts
creditLimit: number;
```

The credit limit of the account.

##### name

```ts
name: string;
```

The name of the account.

##### suspended

```ts
suspended: boolean;
```

The suspension status of the account.

***

### AccountResponse

```ts
type AccountResponse = object & Omit<SubAccount, 
  | "apiKey"
  | "primaryAccountApiKey"
  | "usePrimaryAccountBalance"
  | "createdAt"
| "creditLimit">;
```

Defined in: [subaccounts/lib/types/responses/accountResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/responses/accountResponse.ts#L13)

Type definition for the response representing an account, which includes
properties such as `api_key`, `created_at`, `balance`, and `credit_limit`.
This type combines properties from the account response with the properties
of a subaccount (excluding specific subaccount-related properties).

#### Type declaration

##### api\_key

```ts
api_key: string;
```

The API key associated with the account.

##### balance

```ts
balance: number;
```

The balance of the account.

##### created\_at

```ts
created_at: string;
```

The creation date and time of the account.

##### credit\_limit

```ts
credit_limit: number;
```

The credit limit of the account.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### BalanceTransfer

```ts
type BalanceTransfer = object;
```

Defined in: [subaccounts/lib/types/balanceTransfer.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/balanceTransfer.ts#L5)

Type definition representing a balance transfer, which includes properties
such as `balanceTransferId`, `amount`, `from`, `to`, `reference`, and `createdAt`.

#### Type declaration

##### amount

```ts
amount: number;
```

The amount of the balance transfer.

##### balanceTransferId

```ts
balanceTransferId: string;
```

The unique identifier for the balance transfer.

##### createdAt

```ts
createdAt: string;
```

The date and time when the balance transfer was executed.

##### from

```ts
from: string;
```

The source account from which the balance is transferred.

##### reference

```ts
reference: string;
```

A reference for the balance transfer.

##### to

```ts
to: string;
```

The destination account to which the balance is transferred.

***

### BalanceTransferListParameters

```ts
type BalanceTransferListParameters = object;
```

Defined in: [subaccounts/lib/types/parameters/balanceTransferListParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/parameters/balanceTransferListParameters.ts#L4)

Type definition for parameters used to retrieve a list of balance transfers for a primary account.

#### Type declaration

##### endDate?

```ts
optional endDate: string;
```

The end date of the retrieval period. If absent, all transfers until now are returned.

##### startDate

```ts
startDate: string;
```

The start date of the retrieval period.

##### subaccount?

```ts
optional subaccount: string;
```

Subaccount to filter by. You may send this multiple times to filter on multiple subaccounts.

***

### BalanceTransferPageResponse

```ts
type BalanceTransferPageResponse = object & APILinks;
```

Defined in: [subaccounts/lib/types/responses/balanceTransferPageResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/responses/balanceTransferPageResponse.ts#L12)

Type definition for the response representing a page of balance transfers,
which includes an array of `balance_transfers` and APILinks.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

An object containing an array of `balance_transfers`.

###### \_embedded.balance\_transfers

```ts
_embedded.balance_transfers: BalanceTransferResponse[];
```

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### BalanceTransferParameters

```ts
type BalanceTransferParameters = object;
```

Defined in: [subaccounts/lib/types/parameters/balanceTransferParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/parameters/balanceTransferParameters.ts#L4)

Type definition for parameters used to transfer balance between accounts.

#### Type declaration

##### amount

```ts
amount: number;
```

The amount of balance to transfer.

##### from

```ts
from: string;
```

The account ID from which the balance is transferred.

##### reference?

```ts
optional reference: string;
```

(Optional) A reference for the balance transfer.

##### to

```ts
to: string;
```

The account ID to which the balance is transferred.

***

### BalanceTransferResponse

```ts
type BalanceTransferResponse = object & Omit<BalanceTransfer, "balanceTransferId" | "createdAt">;
```

Defined in: [subaccounts/lib/types/responses/balanceTransferResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/responses/balanceTransferResponse.ts#L12)

Type definition for the response representing a balance transfer, which includes properties such as
`balance_transfer_id` and `created_at`. This type combines properties from the balance transfer response with the
properties of a `BalanceTransfer` (excluding specific properties).

#### Type declaration

##### balance\_transfer\_id

```ts
balance_transfer_id: string;
```

The unique identifier for the balance transfer.

##### created\_at

```ts
created_at: string;
```

The date and time when the balance transfer was executed.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the pure response before the client will
transform the keys into `camelCase`.

***

### CreditTransfer

```ts
type CreditTransfer = object;
```

Defined in: [subaccounts/lib/types/creditTransfer.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/creditTransfer.ts#L5)

Type definition representing a credit transfer, which includes properties such as `creditTransferId`, `amount`,
`from`, `to`, `reference`, and `createdAt`.

#### Type declaration

##### amount

```ts
amount: number;
```

The amount of the credit transfer.

##### createdAt

```ts
createdAt: string;
```

The date and time when the credit transfer was executed.

##### creditTransferId

```ts
creditTransferId: string;
```

The unique identifier for the credit transfer.

##### from

```ts
from: string;
```

The source account from which the credit is transferred.

##### reference

```ts
reference: string;
```

A reference for the credit transfer.

##### to

```ts
to: string;
```

The destination account to which the credit is transferred.

***

### CreditTransferListParameters

```ts
type CreditTransferListParameters = object;
```

Defined in: [subaccounts/lib/types/parameters/creditTransferListParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/parameters/creditTransferListParameters.ts#L4)

Type definition for parameters used to retrieve a list of credit transfers for a primary account.

#### Type declaration

##### endDate?

```ts
optional endDate: string;
```

(Optional) The end date of the retrieval period. If absent, all transfers until now are returned.

##### startDate

```ts
startDate: string;
```

The start date of the retrieval period.

##### sub?

```ts
optional sub: string;
```

(Optional) Subaccount to filter by. You may send this multiple times to filter on multiple subaccounts.

***

### CreditTransferParameters

```ts
type CreditTransferParameters = object;
```

Defined in: [subaccounts/lib/types/parameters/creditTransferParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/parameters/creditTransferParameters.ts#L4)

Type definition for parameters used to perform a credit transfer between accounts.

#### Type declaration

##### amount

```ts
amount: string;
```

The amount of credit to transfer.

##### from

```ts
from: string;
```

The account ID from which the credit is transferred.

##### reference?

```ts
optional reference: string;
```

(Optional) A reference for the credit transfer.

##### to

```ts
to: string;
```

The account ID to which the credit is transferred.

***

### CreditTransferResponse

```ts
type CreditTransferResponse = object & Omit<CreditTransfer, "creditTransferId" | "createdAt">;
```

Defined in: [subaccounts/lib/types/responses/creditTransferResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/responses/creditTransferResponse.ts#L13)

Type definition for the response representing a credit transfer, which
includes properties such as `credit_transfer_id` and `created_at`. This type
combines properties from the credit transfer response with the properties of
a `CreditTransfer` (excluding specific properties).

#### Type declaration

##### created\_at

```ts
created_at: string;
```

The date and time when the credit transfer was executed.

##### credit\_transfer\_id

```ts
credit_transfer_id: string;
```

The unique identifier for the credit transfer.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### CreditTransferResponsePage

```ts
type CreditTransferResponsePage = object;
```

Defined in: [subaccounts/lib/types/responses/creditTransferResponsePage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/responses/creditTransferResponsePage.ts#L11)

Type definition for the response representing a page of credit transfers,
which includes an array of `credit_transfers`.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

An object containing an array of `credit_transfers`.

###### \_embedded.credit\_transfers

```ts
_embedded.credit_transfers: CreditTransferResponse[];
```

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### NumberTransfer

```ts
type NumberTransfer = object;
```

Defined in: [subaccounts/lib/types/numberTransfer.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/numberTransfer.ts#L5)

Type definition representing a number transfer, which includes properties such as `number`, `country`, `from`, and
`to`.

#### Type declaration

##### country

```ts
country: string;
```

The two-character country code in ISO 3166-1 alpha-2 format.

##### from

```ts
from: string;
```

The source account from which the number is transferred.

##### number

```ts
number: string;
```

The number being transferred.

##### to

```ts
to: string;
```

The destination account to which the number is transferred.

***

### SubAccount

```ts
type SubAccount = object & Account;
```

Defined in: [subaccounts/lib/types/subAccount.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/subAccount.ts#L8)

Type definition representing a subaccount, which includes properties such
as `primaryAccountApiKey` and `usePrimaryAccountBalance`, in addition to
properties from the `Account` type.

#### Type declaration

##### primaryAccountApiKey

```ts
primaryAccountApiKey: string;
```

The API key associated with the primary account.

##### usePrimaryAccountBalance

```ts
usePrimaryAccountBalance: boolean;
```

Flag indicating whether to use the primary account balance (true) or not (false).

***

### SubAccountCreateParameters

```ts
type SubAccountCreateParameters = object;
```

Defined in: [subaccounts/lib/types/parameters/subAccountCreateParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/parameters/subAccountCreateParameters.ts#L4)

Type definition for parameters used to create a subaccount for a primary account.

#### Type declaration

##### name

```ts
name: string;
```

Name of the subaccount.

##### secret?

```ts
optional secret: string;
```

API secret of the subaccount.
- At least 8 characters and no more than 25 characters
- Contains at least 1 lower-case letter
- Contains at least 1 capital letter
- Contains at least 1 digit
- Must be unique

If this parameter is not provided, a secret will be automatically generated and you can check it on the dashboard.

##### usePrimaryAccountBalance?

```ts
optional usePrimaryAccountBalance: boolean;
```

Flag indicating whether to use the primary account balance (true) or not (false).
Default value is true.

***

### SubAccountCreateRequest

```ts
type SubAccountCreateRequest = object & Omit<SubAccountCreateParameters, "usePrimaryAccountBalance">;
```

Defined in: [subaccounts/lib/types/requests/subAccountCreateRequest.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/requests/subAccountCreateRequest.ts#L8)

Type definition for the request used to create a subaccount for a primary account.
It combines the `use_primary_account_balance` property with the properties from `SubAccountCreateParameters`
while omitting the `usePrimaryAccountBalance` property.

#### Type declaration

##### use\_primary\_account\_balance

```ts
use_primary_account_balance: boolean;
```

Flag indicating whether to use the primary account balance (true) or not (false).

***

### SubAccountModifyParameters

```ts
type SubAccountModifyParameters = object;
```

Defined in: [subaccounts/lib/types/parameters/subAccountModifyParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/parameters/subAccountModifyParameters.ts#L4)

Type definition for parameters used to modify a subaccount's properties.

#### Type declaration

##### name?

```ts
optional name: string;
```

(Optional) New name for the subaccount.

##### suspended?

```ts
optional suspended: boolean;
```

(Optional) Indicates whether the subaccount should be suspended (true) or not (false).

***

### SubAccountResponse

```ts
type SubAccountResponse = object & AccountResponse;
```

Defined in: [subaccounts/lib/types/responses/subAccountResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/responses/subAccountResponse.ts#L13)

Type definition for the response representing a subaccount, which includes
properties such as `primary_account_api_key` and
`use_primary_account_balance`. This type combines properties from the
subaccount response with the properties of an `AccountResponse`.

#### Type declaration

##### primary\_account\_api\_key

```ts
primary_account_api_key: string;
```

The API key associated with the primary account.

##### use\_primary\_account\_balance

```ts
use_primary_account_balance: boolean;
```

Flag indicating whether to use the primary account balance (true) or not (false).

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### SubAccountResponsePage

```ts
type SubAccountResponsePage = object & APILinks;
```

Defined in: [subaccounts/lib/types/responses/subAccountResponsePage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/responses/subAccountResponsePage.ts#L14)

Type definition for the response representing a page of subaccounts, which
includes properties such as `total_balance`, `total_credit_limit`,
`_embedded` with `primary_account`, `subaccounts`, and APILinks.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

An object containing the primary account information and an array of `subaccounts`.

###### \_embedded.primary\_account

```ts
_embedded.primary_account: AccountResponse;
```

###### \_embedded.subaccounts

```ts
_embedded.subaccounts: SubAccountResponse[];
```

##### total\_balance

```ts
total_balance: number;
```

The total balance of the subaccounts.

##### total\_credit\_limit

```ts
total_credit_limit: number;
```

The total credit limit of the subaccounts.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

***

### TransferListParameters

```ts
type TransferListParameters = object;
```

Defined in: [subaccounts/lib/types/parameters/transferListParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/aa9d54a242b4e5ff22e3c7219776ae7a2db3b81a/packages/subaccounts/lib/types/parameters/transferListParameters.ts#L4)

Type definition for parameters used to retrieve a list of transfers for a primary account.

#### Type declaration

##### endDate?

```ts
optional endDate: string;
```

(Optional) The end date of the retrieval period. If absent, all transfers until now are returned.

##### startDate

```ts
startDate: string;
```

The start date of the retrieval period.

##### subAccount?

```ts
optional subAccount: string;
```

(Optional) Subaccount to filter by. You may send this multiple times to filter on multiple subaccounts.
