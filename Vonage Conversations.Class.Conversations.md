[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / Conversations

# Class: Conversations

A client for talking to the Vonage Conversation API.

## Examples

Create a standalone Conversation client

```ts
import { Conversations } from '@vonage/conversation';

const conversationClient = new Conversations({
  applicationId: VONAGE_APPLICATION_ID,
  privateKey: VONAGE_APPLICATION_PRIVATE_KEY_PATH,
});
```

Create an Conversation client from the Vonage client

```ts
import { Vonage } from '@vonage/server-client';

const vonage = new Vonage({
  applicationId: VONAGE_APPLICATION_ID,
  privateKey: VONAGE_APPLICATION_PRIVATE_KEY_PATH,
});

const conversationClient = vonage.conversations
```

## Extends

- [`Client`](Vonage%20Server%20Client.Class.Client.md)

## Constructors

### new Conversations()

> **new Conversations**(`credentials`, `options`?): [`Conversations`](Vonage%20Conversations.Class.Conversations.md)

Creates a new instance of the Client.

#### Parameters

• **credentials**: [`AuthInterface`](Vonage%20Auth.Interface.AuthInterface.md) \| [`AuthParams`](Vonage%20Auth.Type.AuthParams.md)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](Vonage%20Server%20Client.Type.ConfigParams.md)

Optional configuration settings for the client.

#### Returns

[`Conversations`](Vonage%20Conversations.Class.Conversations.md)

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

> **authType**: [`AuthenticationType`](Vonage%20Server%20Client.Enumeration.AuthenticationType.md) = `AuthenticationType.JWT`

The type of authentication used for the client's requests.

#### Overrides

[`Client`](Vonage%20Server%20Client.Class.Client.md).[`authType`](Vonage%20Server%20Client.Class.Client.md#authtype)

#### Source

[conversations/lib/conversations.ts:171](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L171)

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

### createConversation()

> **createConversation**(`conversation`): `Promise`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md)\>

Creates a new conversation with the provided details.

#### Parameters

• **conversation**: [`Conversation`](Vonage%20Conversations.Type.Conversation.md)

The conversation details to be created.

#### Returns

`Promise`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md)\>

- A promise resolving to the created conversation.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#createConversation](https://developer.vonage.com/en/api/conversation#createConversation)

#### Example

Create a new conversation

```ts
const conversation = await conversationClient.createConversation({
  name: 'My Conversation',
});

console.log(conversation.id);
```

#### Source

[conversations/lib/conversations.ts:270](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L270)

***

### createEvent()

> **createEvent**(`conversationId`, `event`): `Promise`\<[`Event`](Vonage%20Conversations.Type.Event.md)\>

Creates a new event with the provided details.

#### Parameters

• **conversationId**: `string`

The conversation id to create the event in.

• **event**: [`Event`](Vonage%20Conversations.Type.Event.md)

The event details to be created.

#### Returns

`Promise`\<[`Event`](Vonage%20Conversations.Type.Event.md)\>

- A promise resolving to the created event.

#### See

API Specification [https://developer.vonage.com/en/api/event#createEvent](https://developer.vonage.com/en/api/event#createEvent)

#### Example

Create a new event

```ts
const event = await eventClient.createEvent({
  name: 'My Event',
});

console.log(event.id);
```

#### Source

[conversations/lib/conversations.ts:803](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L803)

***

### createMember()

> **createMember**(`conversationId`, `member`): `Promise`\<[`Member`](Vonage%20Conversations.Type.Member.md)\>

Creates a new member with the provided details.

#### Parameters

• **conversationId**: `string`

The conversation id to create the member in.

• **member**: [`Member`](Vonage%20Conversations.Type.Member.md)

The member details to be created.

#### Returns

`Promise`\<[`Member`](Vonage%20Conversations.Type.Member.md)\>

- A promise resolving to the created member.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#createMember](https://developer.vonage.com/en/api/conversation#createMember)

#### Example

Create a new member

```ts
const member = await memberClient.createMember(
  CONVERSATION_ID,
  {
    name: 'My Member',
  },
);

console.log(member.id);
```

#### Source

[conversations/lib/conversations.ts:574](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L574)

***

### deleteConversation()

> **deleteConversation**(`conversationId`): `Promise`\<`void`\>

Deletes an conversation by its unique identifier.

#### Parameters

• **conversationId**: `string`

The unique identifier of the conversation to delete.

#### Returns

`Promise`\<`void`\>

- A promise indicating the successful deletion of the conversation.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#deleteConversation](https://developer.vonage.com/en/api/conversation#deleteConversation)

#### Example

Delete an conversation

```ts
await conversationClient.deleteConversation(conversation_ID);
```

#### Source

[conversations/lib/conversations.ts:351](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L351)

***

### deleteEvent()

> **deleteEvent**(`conversationId`, `eventId`): `Promise`\<`void`\>

Deletes an event by its unique identifier.

#### Parameters

• **conversationId**: `string`

The conversation id to delete the event from.

• **eventId**: `string`

The unique identifier of the conversation to delete.

#### Returns

`Promise`\<`void`\>

- A promise indicating the successful deletion of the event.

#### See

API Specification [https://developer.vonage.com/en/api/event#deleteEvent](https://developer.vonage.com/en/api/event#deleteEvent)

#### Example

Delete an event

```ts
await eventClient.deleteEvent(conversation_ID);
```

#### Source

[conversations/lib/conversations.ts:836](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L836)

***

### getConversation()

> **getConversation**(`conversationId`): `Promise`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md)\>

Retrieves an conversation by its unique identifier.

#### Parameters

• **conversationId**: `string`

The unique identifier of the conversation to retrieve.

#### Returns

`Promise`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md)\>

- A promise resolving to the retrieved conversation.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#getConversation](https://developer.vonage.com/en/api/conversation#getConversation)

#### Example

Retrieve an conversation

```ts
const conversation = await conversationClient.getConversation(conversation_ID);
console.log(conversation.name);
```

#### Source

[conversations/lib/conversations.ts:297](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L297)

***

### getConversationPage()

> **getConversationPage**(`filter`): `Promise`\<[`ConversationPage`](Vonage%20Conversations.Type.ConversationPage.md)\>

Retrieves a page of conversations based on filter parameters.

#### Parameters

• **filter**: [`ListConversationsParameters`](Vonage%20Conversations.Type.ListConversationsParameters.md)

The filter parameters for pagination.

#### Returns

`Promise`\<[`ConversationPage`](Vonage%20Conversations.Type.ConversationPage.md)\>

- A promise resolving to a page of conversations.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#listConversation](https://developer.vonage.com/en/api/conversation#listConversation)

#### Example

Get a single page of conversations

```ts
const conversations = await conversationClient.getConversationPage({
  page: 1,
  size: 10
});

conversations.conversations.forEach(conversation => {
  console.log(conversation.name);
});
```

#### Source

[conversations/lib/conversations.ts:227](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L227)

***

### getEvent()

> **getEvent**(`conversationId`, `eventId`): `Promise`\<[`Event`](Vonage%20Conversations.Type.Event.md)\>

Retrieves an event by its unique identifier.

#### Parameters

• **conversationId**: `string`

The conversation id to retrieve the event from.

• **eventId**: `string`

The unique identifier of the event to retrieve.

#### Returns

`Promise`\<[`Event`](Vonage%20Conversations.Type.Event.md)\>

- A promise resolving to the retrieved event.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#getEvent](https://developer.vonage.com/en/api/conversation#getEvent)

#### Example

Retrieve an event

```ts
const event = await eventClient.getEvent(CONVERSATION_ID, event_ID);
console.log(event.name);
```

#### Source

[conversations/lib/conversations.ts:772](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L772)

***

### getEventPage()

> **getEventPage**(`conversationId`, `filter`): `Promise`\<[`EventPage`](Vonage%20Conversations.Type.EventPage.md)\>

Retrieves a page of events based on filter parameters.

#### Parameters

• **conversationId**: `string`

The conversation id to retrieve events from.

• **filter**: [`ListEventParameters`](Vonage%20Conversations.Type.ListEventParameters.md)

The filter parameters for pagination.

#### Returns

`Promise`\<[`EventPage`](Vonage%20Conversations.Type.EventPage.md)\>

- A promise resolving to a page of events.

#### See

API Specification [https://developer.vonage.com/en/api/event#listEvent](https://developer.vonage.com/en/api/event#listEvent)

#### Example

Get a single page of events

```ts
const events = await eventClient.getEventPage({
  page: 1,
  size: 10
});

events.events.forEach(event => {
  console.log(event.name);
});
```

#### Source

[conversations/lib/conversations.ts:734](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L734)

***

### getMe()

> **getMe**(`conversationId`): `Promise`\<[`Member`](Vonage%20Conversations.Type.Member.md)\>

This retrieves the member associated with the sub claim on the JWT

#### Parameters

• **conversationId**: `string`

The conversation id to retrieve the member from.

#### Returns

`Promise`\<[`Member`](Vonage%20Conversations.Type.Member.md)\>

- A promise resolving to the retrieved member.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#getMe](https://developer.vonage.com/en/api/conversation#getMe)

#### Example

Retrieve an member

```ts
const member = await memberClient.getMe(CONVERSATION_ID);
console.log(member.name);
```

#### Source

[conversations/lib/conversations.ts:630](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L630)

***

### getMember()

> **getMember**(`conversationId`, `memberId`): `Promise`\<[`Member`](Vonage%20Conversations.Type.Member.md)\>

Retrieves an member by its unique identifier.

#### Parameters

• **conversationId**: `string`

The conversation id to retrieve the member from.

• **memberId**: `string`

The unique identifier of the member to retrieve.

#### Returns

`Promise`\<[`Member`](Vonage%20Conversations.Type.Member.md)\>

- A promise resolving to the retrieved member.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#getMember](https://developer.vonage.com/en/api/conversation#getMember)

#### Example

Retrieve an member

```ts
const member = await memberClient.getMember(CONVERSATION_ID, MEMBER_ID);
console.log(member.name);
```

#### Source

[conversations/lib/conversations.ts:603](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L603)

***

### getMemberPage()

> **getMemberPage**(`conversationId`, `filter`): `Promise`\<[`MemberPage`](Vonage%20Conversations.Type.MemberPage.md)\>

Retrieves a page of members in a conversation based on filter parameters.

#### Parameters

• **conversationId**: `string`

The conversation id to retrieve members from.

• **filter**: [`ListMemberParameters`](Vonage%20Conversations.Type.ListMemberParameters.md)= `{}`

The filter parameters for pagination.

#### Returns

`Promise`\<[`MemberPage`](Vonage%20Conversations.Type.MemberPage.md)\>

- A promise resolving to a page of members.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#listMember](https://developer.vonage.com/en/api/conversation#listMember)

#### Example

Get a single page of members

```ts
const members = await memberClient.getMemberPage(
  CONVERSATION_ID,
  {
    page: 1,
    size: 10
  }
);

members.members.forEach(member => {
  console.log(member.name);
});
```

#### Source

[conversations/lib/conversations.ts:533](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L533)

***

### getUserSessionsPage()

> **getUserSessionsPage**(`userId`, `filter`): `Promise`\<[`SessionPage`](Vonage%20Conversations.Type.SessionPage.md)\>

Retrieves a page of sessions based on filter parameters.

#### Parameters

• **userId**: `string`

The user id to retrieve sessions from.

• **filter**: [`ListSessionParameters`](Vonage%20Conversations.Type.ListSessionParameters.md)

The filter parameters for pagination.

#### Returns

`Promise`\<[`SessionPage`](Vonage%20Conversations.Type.SessionPage.md)\>

- A promise resolving to a page of sessions.

#### See

API Specification [https://developer.vonage.com/en/api/session#listSession](https://developer.vonage.com/en/api/session#listSession)

#### Example

Get a single page of sessions

```ts
const sessions = await conversationClient.getUserSessionPage(
  USER_ID,
  {
    page: 1,
    size: 10
  }
);

sessions.sessions.forEach(session => {
  console.log(session.id);
});
```

#### Source

[conversations/lib/conversations.ts:454](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L454)

***

### listAllConversations()

> **listAllConversations**(`params`?): `AsyncGenerator`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md), `void` & [`Conversation`](Vonage%20Conversations.Type.Conversation.md), `undefined`\>

Retrieves all conversations, iterating over paginated results.

#### Parameters

• **params?**: [`ListConversationsParameters`](Vonage%20Conversations.Type.ListConversationsParameters.md)= `{}`

Optional filter parameters.

#### Returns

`AsyncGenerator`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md), `void` & [`Conversation`](Vonage%20Conversations.Type.Conversation.md), `undefined`\>

- An asynchronous generator.

#### Yields

- Yields conversation items.

#### Example

List conversations with pagination using an iterator

```ts
for await (const conversation of conversationClient.listAllConversations()) {
  console.log(conversation.name);
}
```

#### Source

[conversations/lib/conversations.ts:189](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L189)

***

### listAllEvents()

> **listAllEvents**(`conversationId`, `params`?): `AsyncGenerator`\<[`Event`](Vonage%20Conversations.Type.Event.md), `void` & [`Event`](Vonage%20Conversations.Type.Event.md), `undefined`\>

Retrieves all events, iterating over paginated results.

#### Parameters

• **conversationId**: `string`

The conversation id to retrieve events from.

• **params?**: [`ListEventParameters`](Vonage%20Conversations.Type.ListEventParameters.md)= `{}`

Optional filter parameters.

#### Returns

`AsyncGenerator`\<[`Event`](Vonage%20Conversations.Type.Event.md), `void` & [`Event`](Vonage%20Conversations.Type.Event.md), `undefined`\>

- An asynchronous generator.

#### Yields

- Yields event items.

#### Example

List events with pagination using an iterator

```ts
for await (const event of eventClient.listAllEvents()) {
  console.log(event.name);
}
```

#### Source

[conversations/lib/conversations.ts:694](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L694)

***

### listAllMembers()

> **listAllMembers**(`conversationId`, `params`?): `AsyncGenerator`\<[`Member`](Vonage%20Conversations.Type.Member.md), `void` & [`Member`](Vonage%20Conversations.Type.Member.md), `undefined`\>

Retrieves all members, iterating over paginated results.

#### Parameters

• **conversationId**: `string`

The conversation id to retrieve members from.

• **params?**: [`ListMemberParameters`](Vonage%20Conversations.Type.ListMemberParameters.md)= `{}`

Optional filter parameters.

#### Returns

`AsyncGenerator`\<[`Member`](Vonage%20Conversations.Type.Member.md), `void` & [`Member`](Vonage%20Conversations.Type.Member.md), `undefined`\>

- An asynchronous generator.

#### Yields

- Yields member items.

#### Example

List members with pagination using an iterator

```ts
for await (const member of memberClient.listAllMembers(CONVERSATION_ID)) {
  console.log(member.name);
}
```

#### Source

[conversations/lib/conversations.ts:490](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L490)

***

### listAllUserConversations()

> **listAllUserConversations**(`userId`, `params`?): `AsyncGenerator`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md), `void` & [`Conversation`](Vonage%20Conversations.Type.Conversation.md), `undefined`\>

Retrieves all conversations, for a user

#### Parameters

• **userId**: `string`

The user id to retrieve conversations from.

• **params?**: [`ListConversationsParameters`](Vonage%20Conversations.Type.ListConversationsParameters.md)= `{}`

Optional filter parameters.

#### Returns

`AsyncGenerator`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md), `void` & [`Conversation`](Vonage%20Conversations.Type.Conversation.md), `undefined`\>

- An asynchronous generator.

#### Yields

- Yields conversation items.

#### Example

List conversations with pagination using an iterator

```ts
for await (const conversation of conversationClient.listAllUserConversations(USER_ID)) {
  console.log(conversation.name);
}
```

#### Source

[conversations/lib/conversations.ts:374](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L374)

***

### listAllUserSessions()

> **listAllUserSessions**(`userId`, `params`?): `AsyncGenerator`\<[`Session`](Vonage%20Conversations.Type.Session.md), `void` & [`Session`](Vonage%20Conversations.Type.Session.md), `undefined`\>

Retrieves all session, for a user

#### Parameters

• **userId**: `string`

The user id to retrieve sessions from.

• **params?**: [`ListSessionParameters`](Vonage%20Conversations.Type.ListSessionParameters.md)= `{}`

Optional filter parameters.

#### Returns

`AsyncGenerator`\<[`Session`](Vonage%20Conversations.Type.Session.md), `void` & [`Session`](Vonage%20Conversations.Type.Session.md), `undefined`\>

- An asynchronous generator.

#### Yields

- Yields session items.

#### Example

List sessions with pagination using an iterator

```ts
for await (const session of conversationClient.listAllUserSessions(USER_ID)) {
  console.log(session.id);
}
```

#### Source

[conversations/lib/conversations.ts:411](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L411)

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

### updateConversation()

> **updateConversation**(`conversation`): `Promise`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md)\>

Updates an existing conversation with the provided details.

#### Parameters

• **conversation**: [`Conversation`](Vonage%20Conversations.Type.Conversation.md)

The conversation details to be updated.

#### Returns

`Promise`\<[`Conversation`](Vonage%20Conversations.Type.Conversation.md)\>

- A promise resolving to the updated conversation.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#updateConversation](https://developer.vonage.com/en/api/conversation#updateConversation)

#### Example

Update an conversation

```ts
const conversation = await conversationClient.updateConversation({
  id: conversation_ID,
  name: 'My Conversation',
});
console.log(conversation.name);
```

#### Source

[conversations/lib/conversations.ts:326](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L326)

***

### updateMember()

> **updateMember**(`conversationId`, `memberId`, `params`): `Promise`\<[`Member`](Vonage%20Conversations.Type.Member.md)\>

Updates an existing member with the provided details.

Setting the state to left will result in the member leaving the conversation.

#### Parameters

• **conversationId**: `string`

The conversation id to update the member in.

• **memberId**: `string`

The member details to be updated.

• **params**: [`UpdateMemberParameters`](Vonage%20Conversations.Type.UpdateMemberParameters.md)

The update parameters.

#### Returns

`Promise`\<[`Member`](Vonage%20Conversations.Type.Member.md)\>

- A promise resolving to the updated member.

#### See

API Specification [https://developer.vonage.com/en/api/conversation#updateMember](https://developer.vonage.com/en/api/conversation#updateMember)

#### Example

```ts
import { MemberState } from '@vonage/conversation';

const member = await memberClient.updateMember(
  CONVERSATION_ID,
  MEMBER_ID,
  {
    state: MemberState.LEFT,
    from: USER_ID,
  },
);

console.log(member.name);
```

#### Source

[conversations/lib/conversations.ts:664](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/conversations.ts#L664)
