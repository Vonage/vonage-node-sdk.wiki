[**Vonage Users**](index.md)

***

[Documentation](./HOME) / Vonage Users

# Vonage Users

## Enumerations

### SortOrder

Enum representing the sorting order.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `ASC` | `"ASC"` | Ascending order. | [users/lib/enums/userSort.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/enums/userSort.ts#L8) |
| `DESC` | `"DESC"` | Descending order. | [users/lib/enums/userSort.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/enums/userSort.ts#L13) |

## Classes

### Users

The `Users` class provides methods for managing user data through API requests.

Vonage API responses and requests use `snake_case` for property names, but
this class performs the necessary key transformations to work with
`camelCase` property names in your application.

#### Extends

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Users()

```ts
new Users(credentials, options?): Users
```

Creates a new instance of the Client.

###### Parameters

###### credentials

The authentication credentials or an authentication instance.

[`AuthInterface`](./Vonage%20Auth/globals.md#authinterface) | [`AuthParams`](../Vonage%20Auth#authparams)

###### options?

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

Optional configuration settings for the client.

###### Returns

[`Users`](./Vonage-Users.md)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`constructor`](../Vonage%20Server%20Client#constructors)

###### Defined in

server-client/dist/lib/client.d.ts:35

#### Properties

##### auth

```ts
protected auth: AuthInterface;
```

The authentication instance responsible for generating authentication headers and query parameters.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`auth`](../Vonage%20Server%20Client#auth)

###### Defined in

server-client/dist/lib/client.d.ts:24

##### authType

```ts
protected authType: AuthenticationType = AuthenticationType.JWT;
```

The type of authentication used for the client's requests.

###### Overrides

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client#authtype)

###### Defined in

[users/lib/user.ts:94](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/user.ts#L94)

##### config

```ts
protected config: ConfigParams;
```

Configuration settings for the client, including default hosts for various services and other request settings.

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`config`](../Vonage%20Server%20Client#config)

###### Defined in

server-client/dist/lib/client.d.ts:28

##### transformers

```ts
static transformers: object;
```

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

###### Defined in

server-client/dist/lib/client.d.ts:11

#### Methods

##### addAuthenticationToRequest()

```ts
addAuthenticationToRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:43

##### addBasicAuthToRequest()

```ts
protected addBasicAuthToRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:71

##### addJWTToRequest()

```ts
protected addJWTToRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:64

##### addQueryKeySecretToRequest()

```ts
protected addQueryKeySecretToRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:57

##### addQueryKeySecretToRequestBody()

```ts
protected addQueryKeySecretToRequestBody(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:50

##### createUser()

```ts
createUser(user): Promise<UserType>
```

Creates a new user with the provided user data.

###### Parameters

###### user

[`UserType`](./Vonage-Users.md)

The user data to create a new user.

###### Returns

`Promise`\<[`UserType`](./Vonage-Users.md)\>

A Promise that resolves to the newly created user.

###### Throws

If there is an issue with the request or response.

###### Defined in

[users/lib/user.ts:152](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/user.ts#L152)

##### deleteUser()

```ts
deleteUser(userId): Promise<void>
```

Deletes the user with the specified user ID.

###### Parameters

###### userId

`string`

The unique ID of the user to be deleted.

###### Returns

`Promise`\<`void`\>

A Promise that resolves once the user is successfully deleted.

###### Throws

If there is an issue with the request or response, or if the user with the specified ID is not found.

###### Defined in

[users/lib/user.ts:199](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/user.ts#L199)

##### getConfig()

```ts
getConfig(): ConfigParams
```

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

###### Defined in

server-client/dist/lib/client.d.ts:36

##### getUser()

```ts
getUser(userId): Promise<UserType>
```

Retrieves user information for the specified user ID.

###### Parameters

###### userId

`string`

The unique identifier of the user to retrieve.

###### Returns

`Promise`\<[`UserType`](./Vonage-Users.md)\>

A Promise that resolves to the user information for the specified user ID.

###### Throws

If there is an issue with the request or response, or if the user with the specified ID is not found.

###### Defined in

[users/lib/user.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/user.ts#L168)

##### getUserPage()

```ts
getUserPage(params?): Promise<UserPageResponse>
```

Retrieves a page of users based on the provided parameters, such as pagination and filtering.

###### Parameters

###### params?

[`UserListParameters`](./Vonage-Users.md) = `{}`

Optional parameters to filter and paginate the list of users.

###### Returns

`Promise`\<[`UserPageResponse`](./Vonage-Users.md)\>

A Promise that resolves to a UserPageResponse object containing the user page data.

###### Throws

If there is an issue with the request or response.

###### Defined in

[users/lib/user.ts:134](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/user.ts#L134)

##### listAllUsers()

```ts
listAllUsers(params): AsyncGenerator<UserType, void & UserType, undefined>
```

Retrieves a list of users, optionally paginated, based on the provided parameters.

###### Parameters

###### params

[`UserListParameters`](./Vonage-Users.md) = `{}`

Optional parameters to filter and paginate the list of users.

###### Returns

`AsyncGenerator`\<[`UserType`](./Vonage-Users.md), `undefined`\>

An async generator that yields user objects.

###### Defined in

[users/lib/user.ts:102](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/user.ts#L102)

##### parseResponse()

```ts
protected parseResponse<T>(request, response): Promise<VetchResponse<T>>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:168

##### prepareBody()

```ts
protected prepareBody(request): undefined | string
```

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

###### Defined in

server-client/dist/lib/client.d.ts:158

##### prepareRequest()

```ts
protected prepareRequest(request): Promise<VetchOptions>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:151

##### sendDeleteRequest()

```ts
sendDeleteRequest<T>(url): Promise<VetchResponse<T>>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:78

##### sendFormSubmitRequest()

```ts
sendFormSubmitRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:86

##### sendGetRequest()

```ts
sendGetRequest<T>(url, queryParams?): Promise<VetchResponse<T>>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:94

##### sendPatchRequest()

```ts
sendPatchRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:104

##### sendPostRequest()

```ts
sendPostRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:114

##### sendPutRequest()

```ts
sendPutRequest<T>(url, payload?): Promise<VetchResponse<T>>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:124

##### sendRequest()

```ts
sendRequest<T>(request): Promise<VetchResponse<T>>
```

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

###### Defined in

server-client/dist/lib/client.d.ts:144

##### sendRequestWithData()

```ts
sendRequestWithData<T>(
   method, 
   url, 
payload?): Promise<VetchResponse<T>>
```

Sends a request with JSON-encoded data to the specified URL using the provided HTTP method.

###### Type Parameters

• **T**

###### Parameters

###### method

The HTTP method to be used for the request (only POST, PATCH, or PUT are acceptable).

`POST` | `PUT` | `PATCH`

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

###### Defined in

server-client/dist/lib/client.d.ts:135

##### updateUser()

```ts
updateUser(user): Promise<UserType>
```

Updates the user information for the specified user.

###### Parameters

###### user

[`UserType`](./Vonage-Users.md)

The user object containing the updated information.

###### Returns

`Promise`\<[`UserType`](./Vonage-Users.md)\>

A Promise that resolves to the updated user information.

###### Throws

If there is an issue with the request or response, or if the user with the specified ID is not found.

###### Defined in

[users/lib/user.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/user.ts#L183)

## Type Aliases

### MessengerChannel

```ts
type MessengerChannel: object;
```

Represents a Messenger channel with an ID.

#### Type declaration

##### id

```ts
id: string;
```

The unique ID associated with the Messenger channel.

#### Defined in

[users/lib/types/messengerChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/messengerChannel.ts#L4)

***

### MmsChannel

```ts
type MmsChannel: object;
```

Represents an MMS (Multimedia Messaging Service) channel with a phone number.

#### Type declaration

##### number

```ts
number: string;
```

The phone number associated with the MMS channel.

#### Defined in

[users/lib/types/mmsChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/mmsChannel.ts#L4)

***

### PstnChannel

```ts
type PstnChannel: object;
```

Represents a PSTN (Public Switched Telephone Network) channel with a phone number.

#### Type declaration

##### number

```ts
number: number;
```

The phone number associated with the PSTN channel.

#### Defined in

[users/lib/types/pstnChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/pstnChannel.ts#L4)

***

### SipChannel

```ts
type SipChannel: object;
```

Represents a SIP (Session Initiation Protocol) channel with the URI, username, and password.

#### Type declaration

##### password

```ts
password: string;
```

The password for authentication with the SIP channel.

##### uri

```ts
uri: string;
```

The SIP URI associated with the channel.

##### username

```ts
username: string;
```

The username for authentication with the SIP channel.

#### Defined in

[users/lib/types/sipChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/sipChannel.ts#L4)

***

### SmsChannel

```ts
type SmsChannel: object;
```

Represents an SMS (Short Message Service) channel with a phone number.

#### Type declaration

##### number

```ts
number: string;
```

The phone number associated with the SMS channel.

#### Defined in

[users/lib/types/smsChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/smsChannel.ts#L4)

***

### UserChannelsRequest

```ts
type UserChannelsRequest: object & Omit<Pick<UserType, "channels">, "websocket">;
```

Represents a request to create or update a user's channels.

#### Type declaration

##### websocket

```ts
websocket: WebSocketChannelRequest[];
```

An array of WebSocket channel requests.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[users/lib/types/requests/userRequest.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/requests/userRequest.ts#L27)

***

### UserListParameters

```ts
type UserListParameters: object;
```

Parameters for listing users.

#### Type declaration

##### cursor?

```ts
optional cursor: string;
```

The cursor to start returning results from. You are not expected to provide this manually,
but to follow the URL provided in _links.next.href or _links.prev.href in the response which contains a cursor
value.

##### name?

```ts
optional name: string;
```

Unique name for a user. Example: 'my_user_name'.

##### order?

```ts
optional order: SortOrder;
```

The sorting order for the records. Must be one of: 'ASC' (Ascending) or 'DESC' (Descending).

##### pageSize?

```ts
optional pageSize: number;
```

The number of records to return in the response. Minimum: 1, Maximum: 100, Default: 10.
Example: 10

#### Defined in

[users/lib/types/parameters/userListParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/parameters/userListParameters.ts#L6)

***

### UserPageResponse

```ts
type UserPageResponse: object & APILinks;
```

Represents a page response containing a list of users.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

An object containing an array of user responses.

###### \_embedded.users

```ts
_embedded.users: UserResponse[];
```

##### page\_size

```ts
page_size: number;
```

The number of records returned in this response.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[users/lib/types/responses/userPageResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/responses/userPageResponse.ts#L11)

***

### UserPropertiesRequest

```ts
type UserPropertiesRequest: object;
```

Represents a request to create or update a user's properties.

#### Type declaration

##### custom\_data

```ts
custom_data: Record<string, string>;
```

Custom key-value pairs associated with the user.

###### Remarks

Data here will not have their properties transformed

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[users/lib/types/requests/userRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/requests/userRequest.ts#L11)

***

### UserRequest

```ts
type UserRequest: object & Omit<UserType, "imageUrl" | "properties">;
```

Represents a request to create or update a user.

#### Type declaration

##### channels

```ts
channels: UserChannelsRequest;
```

Channels for communication, specifically WebSocket channels.

##### image\_url

```ts
image_url: string;
```

The URL of the user's image.

##### properties

```ts
properties: UserPropertiesRequest;
```

User properties including custom data.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[users/lib/types/requests/userRequest.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/requests/userRequest.ts#L41)

***

### UserResponse

```ts
type UserResponse: UserRequest & APILinks;
```

Represents a response containing user information.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[users/lib/types/responses/userResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/responses/userResponse.ts#L11)

***

### UserType

```ts
type UserType: object;
```

Represents a user with various properties and communication channels.

#### Type declaration

##### channels?

```ts
optional channels: object;
```

Communication channels associated with the user.

###### channels.messenger?

```ts
optional channels.messenger: MessengerChannel[];
```

Messenger channels.

###### channels.mms?

```ts
optional channels.mms: MmsChannel[];
```

MMS (Multimedia Messaging Service) channels.

###### channels.pstn?

```ts
optional channels.pstn: PstnChannel[];
```

PSTN (Public Switched Telephone Network) channels.

###### channels.sip?

```ts
optional channels.sip: SipChannel[];
```

SIP (Session Initiation Protocol) channels.

###### channels.sms?

```ts
optional channels.sms: SmsChannel[];
```

SMS (Short Message Service) channels.

###### channels.vbc?

```ts
optional channels.vbc: VbcChannel[];
```

VBC (Voice Business Communication) channels.

###### channels.viber?

```ts
optional channels.viber: ViberChannel[];
```

Viber channels.

###### channels.websocket?

```ts
optional channels.websocket: WebsocketChannel[];
```

WebSocket channels.

###### channels.whatsapp?

```ts
optional channels.whatsapp: WhatsappChannel[];
```

WhatsApp channels.

##### displayName?

```ts
optional displayName: string;
```

The display name of the user.

##### id?

```ts
optional id: string;
```

The unique ID associated with the user.

##### imageUrl?

```ts
optional imageUrl: string;
```

The URL of the user's image.

##### name?

```ts
optional name: string;
```

The name of the user.

##### properties?

```ts
optional properties: object;
```

Custom data associated with the user.

###### properties.customData

```ts
properties.customData: Record<string, string>;
```

Custom key-value pairs for user data.

#### Defined in

[users/lib/types/userType.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/userType.ts#L14)

***

### VbcChannel

```ts
type VbcChannel: object;
```

Represents a VBC (Voice Business Communication) channel with an extension.

#### Type declaration

##### extension

```ts
extension: string;
```

The extension associated with the VBC channel.

#### Defined in

[users/lib/types/vbcChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/vbcChannel.ts#L4)

***

### ViberChannel

```ts
type ViberChannel: object;
```

Represents a Viber channel with a phone number.

#### Type declaration

##### number

```ts
number: string;
```

The phone number associated with the Viber channel.

#### Defined in

[users/lib/types/viberChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/viberChannel.ts#L4)

***

### WebsocketChannel

```ts
type WebsocketChannel: object;
```

Represents a WebSocket channel configuration.

#### Type declaration

##### contentType?

```ts
optional contentType: string;
```

Optional content type for WebSocket channel data.

##### headers?

```ts
optional headers: Record<string, string>;
```

Optional headers for WebSocket channel configuration.

##### uri

```ts
uri: string;
```

The WebSocket URI for the channel.

#### Defined in

[users/lib/types/websocketChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/websocketChannel.ts#L4)

***

### WebSocketChannelRequest

```ts
type WebSocketChannelRequest: object & Omit<WebsocketChannel, "contentType">;
```

Represents a request to create or update a WebSocket channel.

#### Type declaration

##### content-type

```ts
content-type: string;
```

The content type associated with the WebSocket channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[users/lib/types/requests/websocketChannelRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/requests/websocketChannelRequest.ts#L10)

***

### WebSocketChannelResponse

```ts
type WebSocketChannelResponse: object & Omit<WebsocketChannel, "contentType">;
```

Represents a response containing WebSocket channel information.

#### Type declaration

##### content-type

```ts
content-type: string;
```

The content type associated with the WebSocket channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Defined in

[users/lib/types/responses/websocketChannelResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/responses/websocketChannelResponse.ts#L9)

***

### WhatsappChannel

```ts
type WhatsappChannel: object;
```

Represents a WhatsApp channel with a phone number.

#### Type declaration

##### number

```ts
number: string;
```

The phone number associated with the WhatsApp channel.

#### Defined in

[users/lib/types/whatsappChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/837dda8096484c1f457b17593d4c76ea03509992/packages/users/lib/types/whatsappChannel.ts#L4)
