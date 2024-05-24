[**Vonage Users**](index.md) • **Docs**

***

[Documentation](../packages.md) / Vonage Users

# Vonage Users

## Enumerations

### SortOrder

Enum representing the sorting order.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `ASC` | `"ASC"` | Ascending order. |
| `DESC` | `"DESC"` | Descending order. |

## Classes

### Users

The `Users` class provides methods for managing user data through API requests.

Vonage API responses and requests use `snake_case` for property names, but
this class performs the necessary key transformations to work with
`camelCase` property names in your application.

#### Extends

- [`Client`](../Vonage%20Server%20Client/globals.md#client)

#### Constructors

##### new Users()

```ts
new Users(credentials, options?): Users
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/globals.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/globals.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Users`](globals.md#users)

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
protected authType: AuthenticationType = AuthenticationType.JWT;
```

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client/globals.md#authtype)

###### Source

[users/lib/user.ts:94](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/user.ts#L94)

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

##### createUser()

```ts
createUser(user): Promise<UserType>
```

Creates a new user with the provided user data.

###### Parameters

• **user**: [`UserType`](globals.md#usertype)

The user data to create a new user.

###### Returns

`Promise`\<[`UserType`](globals.md#usertype)\>

A Promise that resolves to the newly created user.

###### Throws

If there is an issue with the request or response.

###### Source

[users/lib/user.ts:152](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/user.ts#L152)

##### deleteUser()

```ts
deleteUser(userId): Promise<void>
```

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

[users/lib/user.ts:199](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/user.ts#L199)

##### getUser()

```ts
getUser(userId): Promise<UserType>
```

Retrieves user information for the specified user ID.

###### Parameters

• **userId**: `string`

The unique identifier of the user to retrieve.

###### Returns

`Promise`\<[`UserType`](globals.md#usertype)\>

A Promise that resolves to the user information for the specified user ID.

###### Throws

If there is an issue with the request or response, or if the user with the specified ID is not found.

###### Source

[users/lib/user.ts:168](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/user.ts#L168)

##### getUserPage()

```ts
getUserPage(params?): Promise<UserPageResponse>
```

Retrieves a page of users based on the provided parameters, such as pagination and filtering.

###### Parameters

• **params?**: [`UserListParameters`](globals.md#userlistparameters)= `{}`

Optional parameters to filter and paginate the list of users.

###### Returns

`Promise`\<[`UserPageResponse`](globals.md#userpageresponse)\>

A Promise that resolves to a UserPageResponse object containing the user page data.

###### Throws

If there is an issue with the request or response.

###### Source

[users/lib/user.ts:134](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/user.ts#L134)

##### listAllUsers()

```ts
listAllUsers(params): AsyncGenerator<UserType, void & UserType, undefined>
```

Retrieves a list of users, optionally paginated, based on the provided parameters.

###### Parameters

• **params**: [`UserListParameters`](globals.md#userlistparameters)= `{}`

Optional parameters to filter and paginate the list of users.

###### Returns

`AsyncGenerator`\<[`UserType`](globals.md#usertype), `void` & [`UserType`](globals.md#usertype), `undefined`\>

An async generator that yields user objects.

###### Source

[users/lib/user.ts:102](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/user.ts#L102)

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

##### updateUser()

```ts
updateUser(user): Promise<UserType>
```

Updates the user information for the specified user.

###### Parameters

• **user**: [`UserType`](globals.md#usertype)

The user object containing the updated information.

###### Returns

`Promise`\<[`UserType`](globals.md#usertype)\>

A Promise that resolves to the updated user information.

###### Throws

If there is an issue with the request or response, or if the user with the specified ID is not found.

###### Source

[users/lib/user.ts:183](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/user.ts#L183)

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

#### Source

[users/lib/types/messengerChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/messengerChannel.ts#L4)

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

#### Source

[users/lib/types/mmsChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/mmsChannel.ts#L4)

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

#### Source

[users/lib/types/pstnChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/pstnChannel.ts#L4)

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

#### Source

[users/lib/types/sipChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/sipChannel.ts#L4)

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

#### Source

[users/lib/types/smsChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/smsChannel.ts#L4)

***

### UserChannelsRequest

```ts
type UserChannelsRequest: object & Omit<Pick<UserType, "channels">, "websocket">;
```

Represents a request to create or update a user's channels.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### websocket

```ts
websocket: WebSocketChannelRequest[];
```

An array of WebSocket channel requests.

#### Source

[users/lib/types/requests/userRequest.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/requests/userRequest.ts#L27)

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

#### Source

[users/lib/types/parameters/userListParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/parameters/userListParameters.ts#L6)

***

### UserPageResponse

```ts
type UserPageResponse: object & APILinks;
```

Represents a page response containing a list of users.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

An object containing an array of user responses.

##### \_embedded.users

```ts
users: UserResponse[];
```

##### page\_size

```ts
page_size: number;
```

The number of records returned in this response.

#### Source

[users/lib/types/responses/userPageResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/responses/userPageResponse.ts#L11)

***

### UserPropertiesRequest

```ts
type UserPropertiesRequest: object;
```

Represents a request to create or update a user's properties.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### custom\_data

```ts
custom_data: Record<string, string>;
```

Custom key-value pairs associated with the user.

###### Remarks

Data here will not have their properties transformed

#### Source

[users/lib/types/requests/userRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/requests/userRequest.ts#L11)

***

### UserRequest

```ts
type UserRequest: object & Omit<UserType, "imageUrl" | "properties">;
```

Represents a request to create or update a user.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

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

#### Source

[users/lib/types/requests/userRequest.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/requests/userRequest.ts#L41)

***

### UserResponse

```ts
type UserResponse: UserRequest & APILinks;
```

Represents a response containing user information.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Source

[users/lib/types/responses/userResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/responses/userResponse.ts#L11)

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

##### channels.messenger?

```ts
optional messenger: MessengerChannel[];
```

Messenger channels.

##### channels.mms?

```ts
optional mms: MmsChannel[];
```

MMS (Multimedia Messaging Service) channels.

##### channels.pstn?

```ts
optional pstn: PstnChannel[];
```

PSTN (Public Switched Telephone Network) channels.

##### channels.sip?

```ts
optional sip: SipChannel[];
```

SIP (Session Initiation Protocol) channels.

##### channels.sms?

```ts
optional sms: SmsChannel[];
```

SMS (Short Message Service) channels.

##### channels.vbc?

```ts
optional vbc: VbcChannel[];
```

VBC (Voice Business Communication) channels.

##### channels.viber?

```ts
optional viber: ViberChannel[];
```

Viber channels.

##### channels.websocket?

```ts
optional websocket: WebsocketChannel[];
```

WebSocket channels.

##### channels.whatsapp?

```ts
optional whatsapp: WhatsappChannel[];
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

##### properties.customData

```ts
customData: Record<string, string>;
```

Custom key-value pairs for user data.

#### Source

[users/lib/types/userType.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/userType.ts#L14)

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

#### Source

[users/lib/types/vbcChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/vbcChannel.ts#L4)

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

#### Source

[users/lib/types/viberChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/viberChannel.ts#L4)

***

### WebSocketChannelRequest

```ts
type WebSocketChannelRequest: object & Omit<WebsocketChannel, "contentType">;
```

Represents a request to create or update a WebSocket channel.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### content-type

```ts
content-type: string;
```

The content type associated with the WebSocket channel.

#### Source

[users/lib/types/requests/websocketChannelRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/requests/websocketChannelRequest.ts#L10)

***

### WebSocketChannelResponse

```ts
type WebSocketChannelResponse: object & Omit<WebsocketChannel, "contentType">;
```

Represents a response containing WebSocket channel information.

#### Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

#### Type declaration

##### content-type

```ts
content-type: string;
```

The content type associated with the WebSocket channel.

#### Source

[users/lib/types/responses/websocketChannelResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/responses/websocketChannelResponse.ts#L9)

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

#### Source

[users/lib/types/websocketChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/websocketChannel.ts#L4)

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

#### Source

[users/lib/types/whatsappChannel.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/5987842687100f1d4892243289cbbb30ec31676b/packages/users/lib/types/whatsappChannel.ts#L4)
