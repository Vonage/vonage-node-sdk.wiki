[**Vonage Subaccounts**](Vonage%20Subaccounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Subaccounts](Vonage%20Subaccounts/README.md) / SubAccounts

# Class: SubAccounts

Represents a client for interacting with Vonage Subaccounts API. This class provides methods
for managing subaccounts, credit transfers, balance transfers, and number transfers.

## Extends

- [`Client`](Vonage%20Server%20Client.Class.Client.md)

## Constructors

### new SubAccounts()

> **new SubAccounts**(`credentials`, `options`?): [`SubAccounts`](Vonage%20Subaccounts.Class.SubAccounts.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md) \| [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`SubAccounts`](Vonage%20Subaccounts.Class.SubAccounts.md)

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

> `protected` **authType**: [`AuthenticationType`](Vonage%20Server%20Client.Enumeration.AuthenticationType.md) = `AuthenticationType.BASIC`

The type of authentication used for the client's requests.

#### Overrides

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`authType`](Vonage%20Server%20Client.Class.Client.md#authtype)

#### Source

[subaccounts/lib/subaccount.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L30)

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

### createSubAccount()

> **createSubAccount**(`subAccount`): `Promise`\<[`SubAccount`](Vonage%20Subaccounts.Type.SubAccount.md)\>

Creates a new subaccount under the primary account.

#### Parameters

• **subAccount**: [`SubAccountCreateParameters`](Vonage%20Subaccounts.Type.SubAccountCreateParameters.md)

The parameters for creating the subaccount.

#### Returns

`Promise`\<[`SubAccount`](Vonage%20Subaccounts.Type.SubAccount.md)\>

A promise that resolves to the created subaccount information.

#### Source

[subaccounts/lib/subaccount.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L73)

***

### getPrimaryAccount()

> **getPrimaryAccount**(): `Promise`\<[`Account`](Vonage%20Subaccounts.Type.Account.md)\>

Retrieves information about the primary account associated with the subaccounts.

#### Returns

`Promise`\<[`Account`](Vonage%20Subaccounts.Type.Account.md)\>

A promise that resolves to information about the primary account.

#### Source

[subaccounts/lib/subaccount.ts:60](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L60)

***

### getSubAccount()

> **getSubAccount**(`subAccountId`): `Promise`\<[`SubAccount`](Vonage%20Subaccounts.Type.SubAccount.md)\>

Retrieves information about a specific subaccount by its ID.

#### Parameters

• **subAccountId**: `string`

The ID of the subaccount to retrieve.

#### Returns

`Promise`\<[`SubAccount`](Vonage%20Subaccounts.Type.SubAccount.md)\>

A promise that resolves to the subaccount information.

#### Source

[subaccounts/lib/subaccount.ts:90](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L90)

***

### getSubAccountPage()

> **getSubAccountPage**(): `Promise`\<[`SubAccountResponsePage`](Vonage%20Subaccounts.Type.SubAccountResponsePage.md)\>

Retrieves a page of subaccounts associated with the primary account.

#### Returns

`Promise`\<[`SubAccountResponsePage`](Vonage%20Subaccounts.Type.SubAccountResponsePage.md)\>

A promise that resolves to a page of subaccount information.

#### Source

[subaccounts/lib/subaccount.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L37)

***

### listBalanceTransfers()

> **listBalanceTransfers**(`params`): `Promise`\<[`BalanceTransfer`](Vonage%20Subaccounts.Type.BalanceTransfer.md)[]\>

Retrieves a list of balance transfers that have taken place for a primary account within a specified time period.

#### Parameters

• **params**: [`BalanceTransferListParameters`](Vonage%20Subaccounts.Type.BalanceTransferListParameters.md)

The parameters for filtering balance transfers.

#### Returns

`Promise`\<[`BalanceTransfer`](Vonage%20Subaccounts.Type.BalanceTransfer.md)[]\>

A promise that resolves to an array of balance transfer information.

#### Source

[subaccounts/lib/subaccount.ts:159](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L159)

***

### listCreditTransfers()

> **listCreditTransfers**(`params`): `Promise`\<[`CreditTransfer`](Vonage%20Subaccounts.Type.CreditTransfer.md)[]\>

Retrieves a list of credit transfers that have taken place for a primary account within a specified time period.

#### Parameters

• **params**: [`CreditTransferListParameters`](Vonage%20Subaccounts.Type.CreditTransferListParameters.md)

The parameters for filtering the list of credit transfers.

#### Returns

`Promise`\<[`CreditTransfer`](Vonage%20Subaccounts.Type.CreditTransfer.md)[]\>

A promise that resolves to an array of credit transfer information.

#### Source

[subaccounts/lib/subaccount.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L123)

***

### listSubAccounts()

> **listSubAccounts**(): `Promise`\<[`SubAccount`](Vonage%20Subaccounts.Type.SubAccount.md)[]\>

Retrieves a list of subaccounts associated with the primary account.

#### Returns

`Promise`\<[`SubAccount`](Vonage%20Subaccounts.Type.SubAccount.md)[]\>

A promise that resolves to an array of subaccount information.

#### Source

[subaccounts/lib/subaccount.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L50)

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

### transferBalance()

> **transferBalance**(`params`): `Promise`\<[`BalanceTransfer`](Vonage%20Subaccounts.Type.BalanceTransfer.md)\>

Transfers balance between a primary account and one of its subaccounts.

#### Parameters

• **params**: [`BalanceTransferParameters`](Vonage%20Subaccounts.Type.BalanceTransferParameters.md)

The parameters for the balance transfer.

#### Returns

`Promise`\<[`BalanceTransfer`](Vonage%20Subaccounts.Type.BalanceTransfer.md)\>

A promise that resolves to the details of the balance transfer.

#### Source

[subaccounts/lib/subaccount.ts:178](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L178)

***

### transferCredit()

> **transferCredit**(`params`): `Promise`\<[`CreditTransfer`](Vonage%20Subaccounts.Type.CreditTransfer.md)\>

Transfers credit limit between a primary account and one of its subaccounts.

#### Parameters

• **params**: [`CreditTransferParameters`](Vonage%20Subaccounts.Type.CreditTransferParameters.md)

The parameters for transferring credit.

#### Returns

`Promise`\<[`CreditTransfer`](Vonage%20Subaccounts.Type.CreditTransfer.md)\>

A promise that resolves to information about the credit transfer.

#### Source

[subaccounts/lib/subaccount.ts:142](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L142)

***

### transferNumber()

> **transferNumber**(`params`): `Promise`\<[`NumberTransfer`](Vonage%20Subaccounts.Type.NumberTransfer.md)\>

Transfers a phone number from one account to another.

#### Parameters

• **params**: [`NumberTransfer`](Vonage%20Subaccounts.Type.NumberTransfer.md)

The parameters for the number transfer.

#### Returns

`Promise`\<[`NumberTransfer`](Vonage%20Subaccounts.Type.NumberTransfer.md)\>

A promise that resolves to the details of the number transfer.

#### Source

[subaccounts/lib/subaccount.ts:197](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L197)

***

### updateSubAccount()

> **updateSubAccount**(`subAccountId`, `params`): `Promise`\<[`SubAccount`](Vonage%20Subaccounts.Type.SubAccount.md)\>

Modifies one or more properties of a specific subaccount.

#### Parameters

• **subAccountId**: `string`

The ID of the subaccount to modify.

• **params**: [`SubAccountModifyParameters`](Vonage%20Subaccounts.Type.SubAccountModifyParameters.md)

The parameters for modifying the subaccount.

#### Returns

`Promise`\<[`SubAccount`](Vonage%20Subaccounts.Type.SubAccount.md)\>

A promise that resolves to the modified subaccount information.

#### Source

[subaccounts/lib/subaccount.ts:105](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/subaccounts/lib/subaccount.ts#L105)
