**Vonage Users** • **Docs**

***

[Documentation](../README.md) / Vonage Users

# Vonage Users SDK for Node.js

![GitHub Workflow Status (branch)](https://img.shields.io/github/actions/workflow/status/Vonage/vonage-node-sdk/ci.yml?branch=3.x) [![Codecov](https://img.shields.io/codecov/c/github/vonage/vonage-node-sdk?label=Codecov&logo=codecov&style=flat-square)](https://codecov.io/gh/Vonage/vonage-server-sdk) ![Latest Release](https://img.shields.io/github/v/release/vonage/vonage-node-sdk?logo=npm&style=flat-square) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg?style=flat-square)](../../CODE_OF_CONDUCT.md) [![License](https://img.shields.io/npm/l/@vonage/server-sdk?label=License&style=flat-square)](../../LICENSE.TXT)

<img src="https://developer.nexmo.com/images/logos/vbc-logo.svg" height="48px" alt="Vonage" />

This is the Vonage Users SDK for Node.js for use with [Vonage APIs](https://www.vonage.com/). To use it you will need a Vonage account. Sign up [for free][signup] at vonage.com.

For full API documentation refer to [developer.nexmo.com](https://developer.nexmo.com/).

* [Installation](#installation)
* [Usage](#usage)
* [Promises](#promises)

## Installation

### With NPM

```bash
npm install @vonage/users
```

### With Yarn

```bash
yarn add @vonage/users
```

## Usage

The SDK can be used standalone from the main [Vonage Server SDK for Node.js](https://github.com/vonage/vonage-node-sdk)
if you only need to use the Users API. All you need to do
is `require('@vonage/users')`, and use the returned object to create your own
client.

```js
const {Auth} = require('@vonage/auth');
const {User} = require('@vonage/user');

const usersClient = new User(new Auth({
  apiKey: API_KEY,
  apiSecret: API_SECRET,
  applicationId: APP_ID,
  privateKey: PRIVATE_KEY_PATH,
}), options);
```

## Promises

Most methods that interact with the Vonage API uses Promises. You can either resolve these yourself, or use `await` to
wait for a response.

```js
const resp = await usersClient.getUser(USER_ID);

usersClient.getUser(USER_ID)
  .then(resp => console.log(resp))
  .catch(err => console.error(err));
```

## Testing

Run:

```bash
npm run test
```

[signup]: https://dashboard.nexmo.com/sign-up?utm_source=DEV_REL&utm_medium=github&utm_campaign=node-server-sdk

[license]: https://github.com/Vonage/vonage-node-sdk/blob/3.x/LICENSE.txt

## Enumerations

### SortOrder

Enum representing the sorting order.

#### Enumeration Members

##### ASC

> **ASC**: `"ASC"`

Ascending order.

###### Source

[users/lib/enums/userSort.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/enums/userSort.ts#L8)

##### DESC

> **DESC**: `"DESC"`

Descending order.

###### Source

[users/lib/enums/userSort.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/enums/userSort.ts#L13)

## Classes

### Users

The `Users` class provides methods for managing user data through API requests.

Vonage API responses and requests use `snake_case` for property names, but
this class performs the necessary key transformations to work with
`camelCase` property names in your application.

#### Extends

- [`Client`](../Vonage%20Server%20Client/README.md#client)

#### Constructors

##### new Users()

> **new Users**(`credentials`, `options`?): [`Users`](README.md#users)

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/README.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/README.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/README.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Users`](README.md#users)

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

> `protected` **authType**: [`AuthenticationType`](../Vonage%20Server%20Client/README.md#authenticationtype) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/README.md#client).[`authType`](../Vonage%20Server%20Client/README.md#authtype)

###### Source

[users/lib/user.ts:94](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/user.ts#L94)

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

##### createUser()

> **createUser**(`user`): `Promise`\<[`UserType`](README.md#usertype)\>

Creates a new user with the provided user data.

###### Parameters

• **user**: [`UserType`](README.md#usertype)

The user data to create a new user.

###### Returns

`Promise`\<[`UserType`](README.md#usertype)\>

A Promise that resolves to the newly created user.

###### Throws

If there is an issue with the request or response.

###### Source

[users/lib/user.ts:152](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/user.ts#L152)

##### deleteUser()

> **deleteUser**(`userId`): `Promise`\<`void`\>

Deletes the user with the specified user ID.

###### Parameters

• **userId**: `string`

The unique ID of the user to be deleted.

###### Returns

`Promise`\<`void`\>

A Promise that resolves once the user is successfully deleted.

###### Throws

If there is an issue with the request or response, or if the user with the specified ID is not found.

###### Source

[users/lib/user.ts:199](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/user.ts#L199)

##### getUser()

> **getUser**(`userId`): `Promise`\<[`UserType`](README.md#usertype)\>

Retrieves user information for the specified user ID.

###### Parameters

• **userId**: `string`

The unique identifier of the user to retrieve.

###### Returns

`Promise`\<[`UserType`](README.md#usertype)\>

A Promise that resolves to the user information for the specified user ID.

###### Throws

If there is an issue with the request or response, or if the user with the specified ID is not found.

###### Source

[users/lib/user.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/user.ts#L168)

##### getUserPage()

> **getUserPage**(`params`?): `Promise`\<[`UserPageResponse`](README.md#userpageresponse)\>

Retrieves a page of users based on the provided parameters, such as pagination and filtering.

###### Parameters

• **params?**: [`UserListParameters`](README.md#userlistparameters)= `{}`

Optional parameters to filter and paginate the list of users.

###### Returns

`Promise`\<[`UserPageResponse`](README.md#userpageresponse)\>

A Promise that resolves to a UserPageResponse object containing the user page data.

###### Throws

If there is an issue with the request or response.

###### Source

[users/lib/user.ts:134](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/user.ts#L134)

##### listAllUsers()

> **listAllUsers**(`params`): `AsyncGenerator`\<[`UserType`](README.md#usertype), `void` & [`UserType`](README.md#usertype), `undefined`\>

Retrieves a list of users, optionally paginated, based on the provided parameters.

###### Parameters

• **params**: [`UserListParameters`](README.md#userlistparameters)= `{}`

Optional parameters to filter and paginate the list of users.

###### Returns

`AsyncGenerator`\<[`UserType`](README.md#usertype), `void` & [`UserType`](README.md#usertype), `undefined`\>

An async generator that yields user objects.

###### Source

[users/lib/user.ts:102](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/user.ts#L102)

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

##### updateUser()

> **updateUser**(`user`): `Promise`\<[`UserType`](README.md#usertype)\>

Updates the user information for the specified user.

###### Parameters

• **user**: [`UserType`](README.md#usertype)

The user object containing the updated information.

###### Returns

`Promise`\<[`UserType`](README.md#usertype)\>

A Promise that resolves to the updated user information.

###### Throws

If there is an issue with the request or response, or if the user with the specified ID is not found.

###### Source

[users/lib/user.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/user.ts#L183)

## Type Aliases

### MessengerChannel

> **MessengerChannel**: `object`

Represents a Messenger channel with an ID.

#### Type declaration

##### id

> **id**: `string`

The unique ID associated with the Messenger channel.

#### Source

[users/lib/types/messengerChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/messengerChannel.ts#L4)

***

### MmsChannel

> **MmsChannel**: `object`

Represents an MMS (Multimedia Messaging Service) channel with a phone number.

#### Type declaration

##### number

> **number**: `string`

The phone number associated with the MMS channel.

#### Source

[users/lib/types/mmsChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/mmsChannel.ts#L4)

***

### PstnChannel

> **PstnChannel**: `object`

Represents a PSTN (Public Switched Telephone Network) channel with a phone number.

#### Type declaration

##### number

> **number**: `number`

The phone number associated with the PSTN channel.

#### Source

[users/lib/types/pstnChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/pstnChannel.ts#L4)

***

### SipChannel

> **SipChannel**: `object`

Represents a SIP (Session Initiation Protocol) channel with the URI, username, and password.

#### Type declaration

##### password

> **password**: `string`

The password for authentication with the SIP channel.

##### uri

> **uri**: `string`

The SIP URI associated with the channel.

##### username

> **username**: `string`

The username for authentication with the SIP channel.

#### Source

[users/lib/types/sipChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/sipChannel.ts#L4)

***

### SmsChannel

> **SmsChannel**: `object`

Represents an SMS (Short Message Service) channel with a phone number.

#### Type declaration

##### number

> **number**: `string`

The phone number associated with the SMS channel.

#### Source

[users/lib/types/smsChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/smsChannel.ts#L4)

***

### UserChannelsRequest

> **UserChannelsRequest**: `object` & `Omit`\<`Pick`\<[`UserType`](README.md#usertype), `"channels"`\>, `"websocket"`\>

Represents a request to create or update a user's channels.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### websocket

> **websocket**: [`WebSocketChannelRequest`](README.md#websocketchannelrequest)[]

An array of WebSocket channel requests.

#### Source

[users/lib/types/requests/userRequest.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/requests/userRequest.ts#L27)

***

### UserListParameters

> **UserListParameters**: `object`

Parameters for listing users.

#### Type declaration

##### cursor?

> `optional` **cursor**: `string`

The cursor to start returning results from. You are not expected to provide this manually,
but to follow the URL provided in _links.next.href or _links.prev.href in the response which contains a cursor
value.

##### name?

> `optional` **name**: `string`

Unique name for a user. Example: 'my_user_name'.

##### order?

> `optional` **order**: [`SortOrder`](README.md#sortorder)

The sorting order for the records. Must be one of: 'ASC' (Ascending) or 'DESC' (Descending).

##### pageSize?

> `optional` **pageSize**: `number`

The number of records to return in the response. Minimum: 1, Maximum: 100, Default: 10.
Example: 10

#### Source

[users/lib/types/parameters/userListParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/parameters/userListParameters.ts#L6)

***

### UserPageResponse

> **UserPageResponse**: `object` & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents a page response containing a list of users.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

> **\_embedded**: `object`

An object containing an array of user responses.

##### \_embedded.users

> **users**: [`UserResponse`](README.md#userresponse)[]

##### page\_size

> **page\_size**: `number`

The number of records returned in this response.

#### Source

[users/lib/types/responses/userPageResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/responses/userPageResponse.ts#L11)

***

### UserPropertiesRequest

> **UserPropertiesRequest**: `object`

Represents a request to create or update a user's properties.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### custom\_data

> **custom\_data**: `Record`\<`string`, `string`\>

Custom key-value pairs associated with the user.

###### Remarks

Data here will not have their properties transformed

#### Source

[users/lib/types/requests/userRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/requests/userRequest.ts#L11)

***

### UserRequest

> **UserRequest**: `object` & `Omit`\<[`UserType`](README.md#usertype), `"imageUrl"` \| `"properties"`\>

Represents a request to create or update a user.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### channels

> **channels**: [`UserChannelsRequest`](README.md#userchannelsrequest)

Channels for communication, specifically WebSocket channels.

##### image\_url

> **image\_url**: `string`

The URL of the user's image.

##### properties

> **properties**: [`UserPropertiesRequest`](README.md#userpropertiesrequest)

User properties including custom data.

#### Source

[users/lib/types/requests/userRequest.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/requests/userRequest.ts#L41)

***

### UserResponse

> **UserResponse**: [`UserRequest`](README.md#userrequest) & [`APILinks`](../Vonage%20Server%20Client/README.md#apilinks)

Represents a response containing user information.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Source

[users/lib/types/responses/userResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/responses/userResponse.ts#L11)

***

### UserType

> **UserType**: `object`

Represents a user with various properties and communication channels.

#### Type declaration

##### channels?

> `optional` **channels**: `object`

Communication channels associated with the user.

##### channels.messenger?

> `optional` **messenger**: [`MessengerChannel`](README.md#messengerchannel)[]

Messenger channels.

##### channels.mms?

> `optional` **mms**: [`MmsChannel`](README.md#mmschannel)[]

MMS (Multimedia Messaging Service) channels.

##### channels.pstn?

> `optional` **pstn**: [`PstnChannel`](README.md#pstnchannel)[]

PSTN (Public Switched Telephone Network) channels.

##### channels.sip?

> `optional` **sip**: [`SipChannel`](README.md#sipchannel)[]

SIP (Session Initiation Protocol) channels.

##### channels.sms?

> `optional` **sms**: [`SmsChannel`](README.md#smschannel)[]

SMS (Short Message Service) channels.

##### channels.vbc?

> `optional` **vbc**: [`VbcChannel`](README.md#vbcchannel)[]

VBC (Voice Business Communication) channels.

##### channels.viber?

> `optional` **viber**: [`ViberChannel`](README.md#viberchannel)[]

Viber channels.

##### channels.websocket?

> `optional` **websocket**: [`WebsocketChannel`](README.md#websocketchannel)[]

WebSocket channels.

##### channels.whatsapp?

> `optional` **whatsapp**: [`WhatsappChannel`](README.md#whatsappchannel)[]

WhatsApp channels.

##### displayName?

> `optional` **displayName**: `string`

The display name of the user.

##### id?

> `optional` **id**: `string`

The unique ID associated with the user.

##### imageUrl?

> `optional` **imageUrl**: `string`

The URL of the user's image.

##### name?

> `optional` **name**: `string`

The name of the user.

##### properties?

> `optional` **properties**: `object`

Custom data associated with the user.

##### properties.customData

> **customData**: `Record`\<`string`, `string`\>

Custom key-value pairs for user data.

#### Source

[users/lib/types/userType.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/userType.ts#L14)

***

### VbcChannel

> **VbcChannel**: `object`

Represents a VBC (Voice Business Communication) channel with an extension.

#### Type declaration

##### extension

> **extension**: `string`

The extension associated with the VBC channel.

#### Source

[users/lib/types/vbcChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/vbcChannel.ts#L4)

***

### ViberChannel

> **ViberChannel**: `object`

Represents a Viber channel with a phone number.

#### Type declaration

##### number

> **number**: `string`

The phone number associated with the Viber channel.

#### Source

[users/lib/types/viberChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/viberChannel.ts#L4)

***

### WebSocketChannelRequest

> **WebSocketChannelRequest**: `object` & `Omit`\<[`WebsocketChannel`](README.md#websocketchannel), `"contentType"`\>

Represents a request to create or update a WebSocket channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### content-type

> **content-type**: `string`

The content type associated with the WebSocket channel.

#### Source

[users/lib/types/requests/websocketChannelRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/requests/websocketChannelRequest.ts#L10)

***

### WebSocketChannelResponse

> **WebSocketChannelResponse**: `object` & `Omit`\<[`WebsocketChannel`](README.md#websocketchannel), `"contentType"`\>

Represents a response containing WebSocket channel information.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### content-type

> **content-type**: `string`

The content type associated with the WebSocket channel.

#### Source

[users/lib/types/responses/websocketChannelResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/responses/websocketChannelResponse.ts#L9)

***

### WebsocketChannel

> **WebsocketChannel**: `object`

Represents a WebSocket channel configuration.

#### Type declaration

##### contentType?

> `optional` **contentType**: `string`

Optional content type for WebSocket channel data.

##### headers?

> `optional` **headers**: `Record`\<`string`, `string`\>

Optional headers for WebSocket channel configuration.

##### uri

> **uri**: `string`

The WebSocket URI for the channel.

#### Source

[users/lib/types/websocketChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/websocketChannel.ts#L4)

***

### WhatsappChannel

> **WhatsappChannel**: `object`

Represents a WhatsApp channel with a phone number.

#### Type declaration

##### number

> **number**: `string`

The phone number associated with the WhatsApp channel.

#### Source

[users/lib/types/whatsappChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/da77deb34c4aaf1fecd25cecc1167f765b73b343/packages/users/lib/types/whatsappChannel.ts#L4)
