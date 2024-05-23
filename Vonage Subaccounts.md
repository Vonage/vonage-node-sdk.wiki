**Vonage Subaccounts** • **Docs**

***

[Documentation](../README.md) / Vonage Subaccounts

# Vonage Sub Accounts SDK for Node.js

![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/npm/v/@vonage/subaccounts?label=%40vonage%2Fsubaccounts&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/accounts?label=License&style=flat-square)][license]

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Sub Accounts SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free at vonage.com][signup].

For full API documentation refer to [developer.vonage.com](https://developer.vonage.com/).

-   [Installation](#installation)
-   [Usage](#usage)
-   [Promises](#promises)
-   [Testing](#testing)

## Installation

### With NPM

```bash
npm install @vonage/subaccounts
```

### With Yarn

```bash
yarn add @vonage/subaccounts
```

## Usage

Unlike the other SDK's this package is not include in the [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk)

```js
const { Auth } = require('@vonage/auth')
const { SubAccounts } = require('@vonage/subaccounts')

const credentials = new Auth({
  applicationId: APP_ID,
  privateKey: PRIAVTE_KEY,
})
const options = {}
const subAccountClient = new SubAccounts(credentials, options)
```

Where `credentials` is any option from [`@vonage/auth`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/auth/README.md#options), and `options` is any option from [`@vonage/server-client`](https://github.com/Vonage/vonage-node-sdk/blob/3.x/packages/server-client/README.md#options)

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to wait for a response.

```js
const resp = await subAccountClient.listSubAccounts()

subAccountClient
  .listSubAccounts()
  .then((resp) => console.log(resp))
  .catch((err) => console.error(err))
```

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk
[license]: ../../LICENSE.txt

## Classes

### SubAccounts

Represents a client for interacting with Vonage Subaccounts API. This class provides methods
for managing subaccounts, credit transfers, balance transfers, and number transfers.

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new SubAccounts()

> **new SubAccounts**(`credentials`, `options`?): [`SubAccounts`](README.md#subaccounts)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`SubAccounts`](README.md#subaccounts)

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`constructor`](../Vonage%20Server%20Client/README.md#constructors)

###### Source

server-client/dist/client.d.ts:30

#### Properties

##### auth

> `protected` **auth**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface)

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](../Vonage%20Server%20Client/README.md#client).[`auth`](../Vonage%20Server%20Client/README.md#auth)

###### Source

server-client/dist/client.d.ts:19

##### authType

> `protected` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.BASIC`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[subaccounts/lib/subaccount.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L30)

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

##### createSubAccount()

> **createSubAccount**(`subAccount`): `Promise`\<[`SubAccount`](README.md#subaccount-1)\>

Creates a new subaccount under the primary account.

###### Parameters

• **subAccount**: [`SubAccountCreateParameters`](README.md#subaccountcreateparameters)

The parameters for creating the subaccount.

###### Returns

`Promise`\<[`SubAccount`](README.md#subaccount-1)\>

A promise that resolves to the created subaccount information.

###### Source

[subaccounts/lib/subaccount.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L73)

##### getPrimaryAccount()

> **getPrimaryAccount**(): `Promise`\<[`Account`](README.md#account)\>

Retrieves information about the primary account associated with the subaccounts.

###### Returns

`Promise`\<[`Account`](README.md#account)\>

A promise that resolves to information about the primary account.

###### Source

[subaccounts/lib/subaccount.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L60)

##### getSubAccount()

> **getSubAccount**(`subAccountId`): `Promise`\<[`SubAccount`](README.md#subaccount-1)\>

Retrieves information about a specific subaccount by its ID.

###### Parameters

• **subAccountId**: `string`

The ID of the subaccount to retrieve.

###### Returns

`Promise`\<[`SubAccount`](README.md#subaccount-1)\>

A promise that resolves to the subaccount information.

###### Source

[subaccounts/lib/subaccount.ts:90](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L90)

##### getSubAccountPage()

> **getSubAccountPage**(): `Promise`\<[`SubAccountResponsePage`](README.md#subaccountresponsepage)\>

Retrieves a page of subaccounts associated with the primary account.

###### Returns

`Promise`\<[`SubAccountResponsePage`](README.md#subaccountresponsepage)\>

A promise that resolves to a page of subaccount information.

###### Source

[subaccounts/lib/subaccount.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L37)

##### listBalanceTransfers()

> **listBalanceTransfers**(`params`): `Promise`\<[`BalanceTransfer`](README.md#balancetransfer)[]\>

Retrieves a list of balance transfers that have taken place for a primary account within a specified time period.

###### Parameters

• **params**: [`BalanceTransferListParameters`](README.md#balancetransferlistparameters)

The parameters for filtering balance transfers.

###### Returns

`Promise`\<[`BalanceTransfer`](README.md#balancetransfer)[]\>

A promise that resolves to an array of balance transfer information.

###### Source

[subaccounts/lib/subaccount.ts:159](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L159)

##### listCreditTransfers()

> **listCreditTransfers**(`params`): `Promise`\<[`CreditTransfer`](README.md#credittransfer)[]\>

Retrieves a list of credit transfers that have taken place for a primary account within a specified time period.

###### Parameters

• **params**: [`CreditTransferListParameters`](README.md#credittransferlistparameters)

The parameters for filtering the list of credit transfers.

###### Returns

`Promise`\<[`CreditTransfer`](README.md#credittransfer)[]\>

A promise that resolves to an array of credit transfer information.

###### Source

[subaccounts/lib/subaccount.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L123)

##### listSubAccounts()

> **listSubAccounts**(): `Promise`\<[`SubAccount`](README.md#subaccount-1)[]\>

Retrieves a list of subaccounts associated with the primary account.

###### Returns

`Promise`\<[`SubAccount`](README.md#subaccount-1)[]\>

A promise that resolves to an array of subaccount information.

###### Source

[subaccounts/lib/subaccount.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L50)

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

##### transferBalance()

> **transferBalance**(`params`): `Promise`\<[`BalanceTransfer`](README.md#balancetransfer)\>

Transfers balance between a primary account and one of its subaccounts.

###### Parameters

• **params**: [`BalanceTransferParameters`](README.md#balancetransferparameters)

The parameters for the balance transfer.

###### Returns

`Promise`\<[`BalanceTransfer`](README.md#balancetransfer)\>

A promise that resolves to the details of the balance transfer.

###### Source

[subaccounts/lib/subaccount.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L178)

##### transferCredit()

> **transferCredit**(`params`): `Promise`\<[`CreditTransfer`](README.md#credittransfer)\>

Transfers credit limit between a primary account and one of its subaccounts.

###### Parameters

• **params**: [`CreditTransferParameters`](README.md#credittransferparameters)

The parameters for transferring credit.

###### Returns

`Promise`\<[`CreditTransfer`](README.md#credittransfer)\>

A promise that resolves to information about the credit transfer.

###### Source

[subaccounts/lib/subaccount.ts:142](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L142)

##### transferNumber()

> **transferNumber**(`params`): `Promise`\<[`NumberTransfer`](README.md#numbertransfer)\>

Transfers a phone number from one account to another.

###### Parameters

• **params**: [`NumberTransfer`](README.md#numbertransfer)

The parameters for the number transfer.

###### Returns

`Promise`\<[`NumberTransfer`](README.md#numbertransfer)\>

A promise that resolves to the details of the number transfer.

###### Source

[subaccounts/lib/subaccount.ts:197](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L197)

##### updateSubAccount()

> **updateSubAccount**(`subAccountId`, `params`): `Promise`\<[`SubAccount`](README.md#subaccount-1)\>

Modifies one or more properties of a specific subaccount.

###### Parameters

• **subAccountId**: `string`

The ID of the subaccount to modify.

• **params**: [`SubAccountModifyParameters`](README.md#subaccountmodifyparameters)

The parameters for modifying the subaccount.

###### Returns

`Promise`\<[`SubAccount`](README.md#subaccount-1)\>

A promise that resolves to the modified subaccount information.

###### Source

[subaccounts/lib/subaccount.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/subaccount.ts#L105)

## Type Aliases

### Account

> **Account**: `object`

Type definition representing an account, which includes properties such as
`apiKey`, `name`, `createdAt`, `suspended`, `balance`, and `creditLimit`.

#### Type declaration

##### apiKey

> **apiKey**: `string`

The API key associated with the account.

##### balance

> **balance**: `number`

The balance of the account.

##### createdAt

> **createdAt**: `string`

The creation date and time of the account.

##### creditLimit

> **creditLimit**: `number`

The credit limit of the account.

##### name

> **name**: `string`

The name of the account.

##### suspended

> **suspended**: `boolean`

The suspension status of the account.

#### Source

[subaccounts/lib/types/account.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/account.ts#L5)

***

### AccountResponse

> **AccountResponse**: `object` & `Omit`\<[`SubAccount`](README.md#subaccount-1), `"apiKey"` \| `"primaryAccountApiKey"` \| `"usePrimaryAccountBalance"` \| `"createdAt"` \| `"creditLimit"`\>

Type definition for the response representing an account, which includes
properties such as `api_key`, `created_at`, `balance`, and `credit_limit`.
This type combines properties from the account response with the properties
of a subaccount (excluding specific subaccount-related properties).

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### api\_key

> **api\_key**: `string`

The API key associated with the account.

##### balance

> **balance**: `number`

The balance of the account.

##### created\_at

> **created\_at**: `string`

The creation date and time of the account.

##### credit\_limit

> **credit\_limit**: `number`

The credit limit of the account.

#### Source

[subaccounts/lib/types/responses/accountResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/responses/accountResponse.ts#L13)

***

### BalanceTransfer

> **BalanceTransfer**: `object`

Type definition representing a balance transfer, which includes properties
such as `balanceTransferId`, `amount`, `from`, `to`, `reference`, and `createdAt`.

#### Type declaration

##### amount

> **amount**: `number`

The amount of the balance transfer.

##### balanceTransferId

> **balanceTransferId**: `string`

The unique identifier for the balance transfer.

##### createdAt

> **createdAt**: `string`

The date and time when the balance transfer was executed.

##### from

> **from**: `string`

The source account from which the balance is transferred.

##### reference

> **reference**: `string`

A reference for the balance transfer.

##### to

> **to**: `string`

The destination account to which the balance is transferred.

#### Source

[subaccounts/lib/types/balanceTransfer.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/balanceTransfer.ts#L5)

***

### BalanceTransferListParameters

> **BalanceTransferListParameters**: `object`

Type definition for parameters used to retrieve a list of balance transfers for a primary account.

#### Type declaration

##### endDate?

> `optional` **endDate**: `string`

The end date of the retrieval period. If absent, all transfers until now are returned.

##### startDate

> **startDate**: `string`

The start date of the retrieval period.

##### subaccount?

> `optional` **subaccount**: `string`

Subaccount to filter by. You may send this multiple times to filter on multiple subaccounts.

#### Source

[subaccounts/lib/types/parameters/balanceTransferListParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/parameters/balanceTransferListParameters.ts#L4)

***

### BalanceTransferPageResponse

> **BalanceTransferPageResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Type definition for the response representing a page of balance transfers,
which includes an array of `balance_transfers` and APILinks.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

An object containing an array of `balance_transfers`.

##### \_embedded.balance\_transfers

> **balance\_transfers**: [`BalanceTransferResponse`](README.md#balancetransferresponse)[]

#### Source

[subaccounts/lib/types/responses/balanceTransferPageResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/responses/balanceTransferPageResponse.ts#L12)

***

### BalanceTransferParameters

> **BalanceTransferParameters**: `object`

Type definition for parameters used to transfer balance between accounts.

#### Type declaration

##### amount

> **amount**: `string`

The amount of balance to transfer.

##### from

> **from**: `string`

The account ID from which the balance is transferred.

##### reference?

> `optional` **reference**: `string`

(Optional) A reference for the balance transfer.

##### to

> **to**: `string`

The account ID to which the balance is transferred.

#### Source

[subaccounts/lib/types/parameters/balanceTransferParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/parameters/balanceTransferParameters.ts#L4)

***

### BalanceTransferResponse

> **BalanceTransferResponse**: `object` & `Omit`\<[`BalanceTransfer`](README.md#balancetransfer), `"balanceTransferId"` \| `"createdAt"`\>

Type definition for the response representing a balance transfer, which includes properties such as
`balance_transfer_id` and `created_at`. This type combines properties from the balance transfer response with the
properties of a `BalanceTransfer` (excluding specific properties).

#### Remarks

Vonage API's will return information using `snake_case`. This represents the pure response before the client will
transform the keys into `camelCase`.

#### Type declaration

##### balance\_transfer\_id

> **balance\_transfer\_id**: `string`

The unique identifier for the balance transfer.

##### created\_at

> **created\_at**: `string`

The date and time when the balance transfer was executed.

#### Source

[subaccounts/lib/types/responses/balanceTransferResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/responses/balanceTransferResponse.ts#L12)

***

### CreditTransfer

> **CreditTransfer**: `object`

Type definition representing a credit transfer, which includes properties such as `creditTransferId`, `amount`,
`from`, `to`, `reference`, and `createdAt`.

#### Type declaration

##### amount

> **amount**: `number`

The amount of the credit transfer.

##### createdAt

> **createdAt**: `string`

The date and time when the credit transfer was executed.

##### creditTransferId

> **creditTransferId**: `string`

The unique identifier for the credit transfer.

##### from

> **from**: `string`

The source account from which the credit is transferred.

##### reference

> **reference**: `string`

A reference for the credit transfer.

##### to

> **to**: `string`

The destination account to which the credit is transferred.

#### Source

[subaccounts/lib/types/creditTransfer.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/creditTransfer.ts#L5)

***

### CreditTransferListParameters

> **CreditTransferListParameters**: `object`

Type definition for parameters used to retrieve a list of credit transfers for a primary account.

#### Type declaration

##### endDate?

> `optional` **endDate**: `string`

(Optional) The end date of the retrieval period. If absent, all transfers until now are returned.

##### startDate

> **startDate**: `string`

The start date of the retrieval period.

##### sub?

> `optional` **sub**: `string`

(Optional) Subaccount to filter by. You may send this multiple times to filter on multiple subaccounts.

#### Source

[subaccounts/lib/types/parameters/creditTransferListParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/parameters/creditTransferListParameters.ts#L4)

***

### CreditTransferParameters

> **CreditTransferParameters**: `object`

Type definition for parameters used to perform a credit transfer between accounts.

#### Type declaration

##### amount

> **amount**: `string`

The amount of credit to transfer.

##### from

> **from**: `string`

The account ID from which the credit is transferred.

##### reference?

> `optional` **reference**: `string`

(Optional) A reference for the credit transfer.

##### to

> **to**: `string`

The account ID to which the credit is transferred.

#### Source

[subaccounts/lib/types/parameters/creditTransferParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/parameters/creditTransferParameters.ts#L4)

***

### CreditTransferResponse

> **CreditTransferResponse**: `object` & `Omit`\<[`CreditTransfer`](README.md#credittransfer), `"creditTransferId"` \| `"createdAt"`\>

Type definition for the response representing a credit transfer, which
includes properties such as `credit_transfer_id` and `created_at`. This type
combines properties from the credit transfer response with the properties of
a `CreditTransfer` (excluding specific properties).

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### created\_at

> **created\_at**: `string`

The date and time when the credit transfer was executed.

##### credit\_transfer\_id

> **credit\_transfer\_id**: `string`

The unique identifier for the credit transfer.

#### Source

[subaccounts/lib/types/responses/creditTransferResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/responses/creditTransferResponse.ts#L13)

***

### CreditTransferResponsePage

> **CreditTransferResponsePage**: `object`

Type definition for the response representing a page of credit transfers,
which includes an array of `credit_transfers`.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

An object containing an array of `credit_transfers`.

##### \_embedded.credit\_transfers

> **credit\_transfers**: [`CreditTransferResponse`](README.md#credittransferresponse)[]

#### Source

[subaccounts/lib/types/responses/creditTransferResponsePage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/responses/creditTransferResponsePage.ts#L11)

***

### NumberTransfer

> **NumberTransfer**: `object`

Type definition representing a number transfer, which includes properties such as `number`, `country`, `from`, and
`to`.

#### Type declaration

##### country

> **country**: `string`

The two-character country code in ISO 3166-1 alpha-2 format.

##### from

> **from**: `string`

The source account from which the number is transferred.

##### number

> **number**: `string`

The number being transferred.

##### to

> **to**: `string`

The destination account to which the number is transferred.

#### Source

[subaccounts/lib/types/numberTransfer.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/numberTransfer.ts#L5)

***

### SubAccount

> **SubAccount**: `object` & [`Account`](README.md#account)

Type definition representing a subaccount, which includes properties such
as `primaryAccountApiKey` and `usePrimaryAccountBalance`, in addition to
properties from the `Account` type.

#### Type declaration

##### primaryAccountApiKey

> **primaryAccountApiKey**: `string`

The API key associated with the primary account.

##### usePrimaryAccountBalance

> **usePrimaryAccountBalance**: `boolean`

Flag indicating whether to use the primary account balance (true) or not (false).

#### Source

[subaccounts/lib/types/subAccount.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/subAccount.ts#L8)

***

### SubAccountCreateParameters

> **SubAccountCreateParameters**: `object`

Type definition for parameters used to create a subaccount for a primary account.

#### Type declaration

##### name

> **name**: `string`

Name of the subaccount.

##### secret

> **secret**: `string`

API secret of the subaccount.

##### usePrimaryAccountBalance

> **usePrimaryAccountBalance**: `boolean`

Flag indicating whether to use the primary account balance (true) or not (false).

#### Source

[subaccounts/lib/types/parameters/subAccountCreateParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/parameters/subAccountCreateParameters.ts#L4)

***

### SubAccountCreateRequest

> **SubAccountCreateRequest**: `object` & `Omit`\<[`SubAccountCreateParameters`](README.md#subaccountcreateparameters), `"usePrimaryAccountBalance"`\>

Type definition for the request used to create a subaccount for a primary account.
It combines the `use_primary_account_balance` property with the properties from `SubAccountCreateParameters`
while omitting the `usePrimaryAccountBalance` property.

#### Type declaration

##### use\_primary\_account\_balance

> **use\_primary\_account\_balance**: `boolean`

Flag indicating whether to use the primary account balance (true) or not (false).

#### Source

[subaccounts/lib/types/requests/subAccountCreateRequest.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/requests/subAccountCreateRequest.ts#L8)

***

### SubAccountModifyParameters

> **SubAccountModifyParameters**: `object`

Type definition for parameters used to modify a subaccount's properties.

#### Type declaration

##### name?

> `optional` **name**: `string`

(Optional) New name for the subaccount.

##### suspended?

> `optional` **suspended**: `boolean`

(Optional) Indicates whether the subaccount should be suspended (true) or not (false).

#### Source

[subaccounts/lib/types/parameters/subAccountModifyParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/parameters/subAccountModifyParameters.ts#L4)

***

### SubAccountResponse

> **SubAccountResponse**: `object` & [`AccountResponse`](README.md#accountresponse)

Type definition for the response representing a subaccount, which includes
properties such as `primary_account_api_key` and
`use_primary_account_balance`. This type combines properties from the
subaccount response with the properties of an `AccountResponse`.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### primary\_account\_api\_key

> **primary\_account\_api\_key**: `string`

The API key associated with the primary account.

##### use\_primary\_account\_balance

> **use\_primary\_account\_balance**: `boolean`

Flag indicating whether to use the primary account balance (true) or not (false).

#### Source

[subaccounts/lib/types/responses/subAccountResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/responses/subAccountResponse.ts#L13)

***

### SubAccountResponsePage

> **SubAccountResponsePage**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Type definition for the response representing a page of subaccounts, which
includes properties such as `total_balance`, `total_credit_limit`,
`_embedded` with `primary_account`, `subaccounts`, and APILinks.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

An object containing the primary account information and an array of `subaccounts`.

##### \_embedded.primary\_account

> **primary\_account**: [`AccountResponse`](README.md#accountresponse)

##### \_embedded.subaccounts

> **subaccounts**: [`SubAccountResponse`](README.md#subaccountresponse)[]

##### total\_balance

> **total\_balance**: `number`

The total balance of the subaccounts.

##### total\_credit\_limit

> **total\_credit\_limit**: `number`

The total credit limit of the subaccounts.

#### Source

[subaccounts/lib/types/responses/subAccountResponsePage.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/responses/subAccountResponsePage.ts#L14)

***

### TransferListParameters

> **TransferListParameters**: `object`

Type definition for parameters used to retrieve a list of transfers for a primary account.

#### Type declaration

##### endDate?

> `optional` **endDate**: `string`

(Optional) The end date of the retrieval period. If absent, all transfers until now are returned.

##### startDate

> **startDate**: `string`

The start date of the retrieval period.

##### subAccount?

> `optional` **subAccount**: `string`

(Optional) Subaccount to filter by. You may send this multiple times to filter on multiple subaccounts.

#### Source

[subaccounts/lib/types/parameters/transferListParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/e90e54c9f66bace95913a32b7a0b3c08980f745c/packages/subaccounts/lib/types/parameters/transferListParameters.ts#L4)
