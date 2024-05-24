[**Vonage Conversations**](index.md) • **Docs**

***

[Documentation](../packages.md) / Vonage Conversations

# Vonage Conversations

## Enumerations

### ChannelType

Enum representing the type of communication channel.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `APP` | `"app"` | Represents an app channel. |
| `PHONE` | `"phone"` | Represents a phone channel. |
| `SIP` | `"sip"` | Represents a SIP channel. |
| `VBC` | `"vbc"` | Represents a VBC (Voice Business Cloud) channel. |
| `WEBSOCKET` | `"websocket"` | Represents a WebSocket channel. |

***

### ConversationState

Conversation state

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `ACTIVE` | `"ACTIVE"` | Conversation is still active |
| `DELETED` | `"DELETED"` | Conversation is deleted |
| `INACTIVE` | `"INACTIVE"` | Conversation is inactive |

***

### EventMessageType

#### Enumeration Members

| Enumeration Member | Value |
| :------ | :------ |
| `AUDIO` | `"audio"` |
| `CUSTOM` | `"custom"` |
| `FILE` | `"file"` |
| `IMAGE` | `"image"` |
| `LOCATION` | `"location"` |
| `RANDOM` | `"random"` |
| `TEMPLATE` | `"template"` |
| `TEXT` | `"text"` |
| `VCARD` | `"vcard"` |
| `VIDEO` | `"video"` |

***

### EventType

Enum representing various types of events and their descriptions.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `AUDIO_DTMF` | `"audio:dtmf"` | Audio: Play DTMF audio |
| `AUDIO_EAR_MUFF_OFF` | `"audio:earmuff:off"` | Audio: Earmuff audio |
| `AUDIO_EAR_MUFF_ON` | `"audio:earmuff:on"` | Audio: Earmuff audio |
| `AUDIO_MUTE_OFF` | `"audio:mute:off"` | Audio: Unmute audio |
| `AUDIO_MUTE_ON` | `"audio:mute:on"` | Audio: Mute audio |
| `AUDIO_PLAY` | `"audio:play"` | Audio: Play audio |
| `AUDIO_PLAY_STOP` | `"audio:play:stop"` | Audio: Stop currently playing audio |
| `AUDIO_RECORD` | `"audio:record"` | Audio: Record the audio in the conversation |
| `AUDIO_RECORD_STOP` | `"audio:record:stop"` | Audio: Stop current recording of audio |
| `AUDIO_SAY` | `"audio:say"` | Audio: Use TTS to speak the given text |
| `AUDIO_SAY_STOP` | `"audio:say:stop"` | Audio: Stop currently playing TTS |
| `AUDIO_SPEAKING_OFF` | `"audio:speaking:off"` | Audio: Speaking on |
| `AUDIO_SPEAKING_ON` | `"audio:speaking:on"` | Audio: Speaking on |
| `CUSTOM` | `"custom"` | Custom: Custom event |
| `EPHEMERAL` | `"ephemeral"` | Ephemeral: Ephemeral |
| `MESSAGE` | `"message"` | Message: Message (Text, Image, Audio, Video, File, Template, Custom, VCard, Location, Random) |
| `MESSAGE_DELIVERED` | `"message:delivered"` | Message: Message delivered |
| `MESSAGE_REJECTED` | `"message:rejected"` | Message: Message rejected |
| `MESSAGE_SEEN` | `"message:seen"` | Message: Message seen |
| `MESSAGE_SUBMITTED` | `"message:submitted"` | Message: Message submitted |
| `MESSAGE_UNDELIVERABLE` | `"message:undeliverable"` | Message: Message undeliverable |

***

### LegStatus

The status of a leg

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `ANSWERED` | `"answered"` | The leg is answered |
| `RINGING` | `"ringing"` | The leg is ringing |
| `STARTED` | `"started"` | The leg is started |

***

### MemberState

Enum representing the state of a member.

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `INVITED` | `"INVITED"` | The member has been invited to join the conversation. |
| `JOINED` | `"JOINED"` | The member has joined the conversation. |
| `LEFT` | `"LEFT"` | The member has left the conversation. |
| `UNKNOWN` | `"UNKNOWN"` | The state of the member is unknown or undefined. |

***

### ReasonCode

Enum representing various reasons

#### Enumeration Members

| Enumeration Member | Value | Description |
| :------ | :------ | :------ |
| `ADDRESS_INCOMPLETE` | `"address_incomplete"` | Address incomplete. |
| `BAD_EXTENSION` | `"bad_extension"` | Bad extension. |
| `BAD_GATEWAY` | `"bad_gateway"` | Bad gateway. |
| `BANNED_CALL_ENDED` | `"banned_call_ended"` | Call ended due to being banned. |
| `BUSY` | `"busy"` | The recipient is currently busy. |
| `BUSY_HERE` | `"busy_here"` | Recipient is busy here. |
| `CANCELLED` | `"cancelled"` | The request was cancelled. |
| `FAILED` | `"failed"` | General failure. |
| `FLOW_FAILED` | `"flow_failed"` | Flow execution failed. |
| `FORBIDDEN` | `"forbidden"` | Forbidden access. |
| `GONE` | `"gone"` | Resource has gone away. |
| `NOT_FOUND` | `"not_found"` | Resource not found. |
| `NOT_IMPLEMENTED` | `"not_implemented"` | Not implemented. |
| `OK` | `"ok"` | Operation was successful. |
| `PAYMENT_REQUIRED` | `"payment_required"` | Payment is required. |
| `REJECTED` | `"rejected"` | The request was rejected. |
| `REQUEST_TERMINATED` | `"request_terminated"` | Request terminated. |
| `REQUEST_TIMEOUT` | `"request_timeout"` | Request timeout. |
| `SERVER_INTERNAL_ERROR` | `"server_internal_error"` | Internal server error. |
| `SERVER_TIMEOUT` | `"server_timeout"` | Server timeout. |
| `SERVICE_UNAVAILABLE` | `"service_unavailable"` | Service is unavailable. |
| `TEMPORARILY_UNAVAILABLE` | `"temporarily_unavailable"` | Temporarily unavailable. |
| `TIMEOUT` | `"timeout"` | Operation timed out. |
| `VERSION_NOT_SUPPORTED` | `"version_not_supported"` | Version not supported. |

## Classes

### Conversations

A client for talking to the Vonage Conversation API.

#### Examples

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

#### Extends

- [`Client`](../Vonage%20Server%20Client/globals.md#client)

#### Constructors

##### new Conversations()

```ts
new Conversations(credentials, options?): Conversations
```

Creates a new instance of the Client.

###### Parameters

• **credentials**: [`AuthInterface`](../Vonage%20Auth/globals.md#authinterface) \| [`AuthParams`](../Vonage%20Auth/globals.md#authparams)

The authentication credentials or an authentication instance.

• **options?**: [`ConfigParams`](../Vonage%20Server%20Client/globals.md#configparams)

Optional configuration settings for the client.

###### Returns

[`Conversations`](globals.md#conversations)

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
authType: AuthenticationType = AuthenticationType.JWT;
```

The type of authentication used for the client's requests.

###### Overrides

[`Client`](../Vonage%20Server%20Client/globals.md#client).[`authType`](../Vonage%20Server%20Client/globals.md#authtype)

###### Source

[conversations/lib/conversations.ts:171](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L171)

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

##### createConversation()

```ts
createConversation(conversation): Promise<Conversation>
```

Creates a new conversation with the provided details.

###### Parameters

• **conversation**: [`Conversation`](globals.md#conversation)

The conversation details to be created.

###### Returns

`Promise`\<[`Conversation`](globals.md#conversation)\>

- A promise resolving to the created conversation.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#createConversation](https://developer.vonage.com/en/api/conversation#createConversation)

###### Example

Create a new conversation

```ts
const conversation = await conversationClient.createConversation({
  name: 'My Conversation',
});

console.log(conversation.id);
```

###### Source

[conversations/lib/conversations.ts:270](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L270)

##### createEvent()

```ts
createEvent(conversationId, event): Promise<Event>
```

Creates a new event with the provided details.

###### Parameters

• **conversationId**: `string`

The conversation id to create the event in.

• **event**: [`Event`](globals.md#event)

The event details to be created.

###### Returns

`Promise`\<[`Event`](globals.md#event)\>

- A promise resolving to the created event.

###### See

API Specification [https://developer.vonage.com/en/api/event#createEvent](https://developer.vonage.com/en/api/event#createEvent)

###### Example

Create a new event

```ts
const event = await eventClient.createEvent({
  name: 'My Event',
});

console.log(event.id);
```

###### Source

[conversations/lib/conversations.ts:803](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L803)

##### createMember()

```ts
createMember(conversationId, member): Promise<Member>
```

Creates a new member with the provided details.

###### Parameters

• **conversationId**: `string`

The conversation id to create the member in.

• **member**: [`Member`](globals.md#member)

The member details to be created.

###### Returns

`Promise`\<[`Member`](globals.md#member)\>

- A promise resolving to the created member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#createMember](https://developer.vonage.com/en/api/conversation#createMember)

###### Example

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

###### Source

[conversations/lib/conversations.ts:574](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L574)

##### deleteConversation()

```ts
deleteConversation(conversationId): Promise<void>
```

Deletes an conversation by its unique identifier.

###### Parameters

• **conversationId**: `string`

The unique identifier of the conversation to delete.

###### Returns

`Promise`\<`void`\>

- A promise indicating the successful deletion of the conversation.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#deleteConversation](https://developer.vonage.com/en/api/conversation#deleteConversation)

###### Example

Delete an conversation

```ts
await conversationClient.deleteConversation(conversation_ID);
```

###### Source

[conversations/lib/conversations.ts:351](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L351)

##### deleteEvent()

```ts
deleteEvent(conversationId, eventId): Promise<void>
```

Deletes an event by its unique identifier.

###### Parameters

• **conversationId**: `string`

The conversation id to delete the event from.

• **eventId**: `string`

The unique identifier of the conversation to delete.

###### Returns

`Promise`\<`void`\>

- A promise indicating the successful deletion of the event.

###### See

API Specification [https://developer.vonage.com/en/api/event#deleteEvent](https://developer.vonage.com/en/api/event#deleteEvent)

###### Example

Delete an event

```ts
await eventClient.deleteEvent(conversation_ID);
```

###### Source

[conversations/lib/conversations.ts:836](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L836)

##### getConversation()

```ts
getConversation(conversationId): Promise<Conversation>
```

Retrieves an conversation by its unique identifier.

###### Parameters

• **conversationId**: `string`

The unique identifier of the conversation to retrieve.

###### Returns

`Promise`\<[`Conversation`](globals.md#conversation)\>

- A promise resolving to the retrieved conversation.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getConversation](https://developer.vonage.com/en/api/conversation#getConversation)

###### Example

Retrieve an conversation

```ts
const conversation = await conversationClient.getConversation(conversation_ID);
console.log(conversation.name);
```

###### Source

[conversations/lib/conversations.ts:297](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L297)

##### getConversationPage()

```ts
getConversationPage(filter): Promise<ConversationPage>
```

Retrieves a page of conversations based on filter parameters.

###### Parameters

• **filter**: [`ListConversationsParameters`](globals.md#listconversationsparameters)

The filter parameters for pagination.

###### Returns

`Promise`\<[`ConversationPage`](globals.md#conversationpage)\>

- A promise resolving to a page of conversations.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#listConversation](https://developer.vonage.com/en/api/conversation#listConversation)

###### Example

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

###### Source

[conversations/lib/conversations.ts:227](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L227)

##### getEvent()

```ts
getEvent(conversationId, eventId): Promise<Event>
```

Retrieves an event by its unique identifier.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve the event from.

• **eventId**: `string`

The unique identifier of the event to retrieve.

###### Returns

`Promise`\<[`Event`](globals.md#event)\>

- A promise resolving to the retrieved event.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getEvent](https://developer.vonage.com/en/api/conversation#getEvent)

###### Example

Retrieve an event

```ts
const event = await eventClient.getEvent(CONVERSATION_ID, event_ID);
console.log(event.name);
```

###### Source

[conversations/lib/conversations.ts:772](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L772)

##### getEventPage()

```ts
getEventPage(conversationId, filter): Promise<EventPage>
```

Retrieves a page of events based on filter parameters.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve events from.

• **filter**: [`ListEventParameters`](globals.md#listeventparameters)

The filter parameters for pagination.

###### Returns

`Promise`\<[`EventPage`](globals.md#eventpage)\>

- A promise resolving to a page of events.

###### See

API Specification [https://developer.vonage.com/en/api/event#listEvent](https://developer.vonage.com/en/api/event#listEvent)

###### Example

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

###### Source

[conversations/lib/conversations.ts:734](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L734)

##### getMe()

```ts
getMe(conversationId): Promise<Member>
```

This retrieves the member associated with the sub claim on the JWT

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve the member from.

###### Returns

`Promise`\<[`Member`](globals.md#member)\>

- A promise resolving to the retrieved member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getMe](https://developer.vonage.com/en/api/conversation#getMe)

###### Example

Retrieve an member

```ts
const member = await memberClient.getMe(CONVERSATION_ID);
console.log(member.name);
```

###### Source

[conversations/lib/conversations.ts:630](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L630)

##### getMember()

```ts
getMember(conversationId, memberId): Promise<Member>
```

Retrieves an member by its unique identifier.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve the member from.

• **memberId**: `string`

The unique identifier of the member to retrieve.

###### Returns

`Promise`\<[`Member`](globals.md#member)\>

- A promise resolving to the retrieved member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getMember](https://developer.vonage.com/en/api/conversation#getMember)

###### Example

Retrieve an member

```ts
const member = await memberClient.getMember(CONVERSATION_ID, MEMBER_ID);
console.log(member.name);
```

###### Source

[conversations/lib/conversations.ts:603](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L603)

##### getMemberPage()

```ts
getMemberPage(conversationId, filter): Promise<MemberPage>
```

Retrieves a page of members in a conversation based on filter parameters.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve members from.

• **filter**: [`ListMemberParameters`](globals.md#listmemberparameters)= `{}`

The filter parameters for pagination.

###### Returns

`Promise`\<[`MemberPage`](globals.md#memberpage)\>

- A promise resolving to a page of members.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#listMember](https://developer.vonage.com/en/api/conversation#listMember)

###### Example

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

###### Source

[conversations/lib/conversations.ts:533](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L533)

##### getUserSessionsPage()

```ts
getUserSessionsPage(userId, filter): Promise<SessionPage>
```

Retrieves a page of sessions based on filter parameters.

###### Parameters

• **userId**: `string`

The user id to retrieve sessions from.

• **filter**: [`ListSessionParameters`](globals.md#listsessionparameters)

The filter parameters for pagination.

###### Returns

`Promise`\<[`SessionPage`](globals.md#sessionpage)\>

- A promise resolving to a page of sessions.

###### See

API Specification [https://developer.vonage.com/en/api/session#listSession](https://developer.vonage.com/en/api/session#listSession)

###### Example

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

###### Source

[conversations/lib/conversations.ts:454](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L454)

##### listAllConversations()

```ts
listAllConversations(params?): AsyncGenerator<Conversation, void & Conversation, undefined>
```

Retrieves all conversations, iterating over paginated results.

###### Parameters

• **params?**: [`ListConversationsParameters`](globals.md#listconversationsparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Conversation`](globals.md#conversation), `void` & [`Conversation`](globals.md#conversation), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields conversation items.

###### Example

List conversations with pagination using an iterator

```ts
for await (const conversation of conversationClient.listAllConversations()) {
  console.log(conversation.name);
}
```

###### Source

[conversations/lib/conversations.ts:189](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L189)

##### listAllEvents()

```ts
listAllEvents(conversationId, params?): AsyncGenerator<Event, void & Event, undefined>
```

Retrieves all events, iterating over paginated results.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve events from.

• **params?**: [`ListEventParameters`](globals.md#listeventparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Event`](globals.md#event), `void` & [`Event`](globals.md#event), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields event items.

###### Example

List events with pagination using an iterator

```ts
for await (const event of eventClient.listAllEvents()) {
  console.log(event.name);
}
```

###### Source

[conversations/lib/conversations.ts:694](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L694)

##### listAllMembers()

```ts
listAllMembers(conversationId, params?): AsyncGenerator<Member, void & Member, undefined>
```

Retrieves all members, iterating over paginated results.

###### Parameters

• **conversationId**: `string`

The conversation id to retrieve members from.

• **params?**: [`ListMemberParameters`](globals.md#listmemberparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Member`](globals.md#member), `void` & [`Member`](globals.md#member), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields member items.

###### Example

List members with pagination using an iterator

```ts
for await (const member of memberClient.listAllMembers(CONVERSATION_ID)) {
  console.log(member.name);
}
```

###### Source

[conversations/lib/conversations.ts:490](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L490)

##### listAllUserConversations()

```ts
listAllUserConversations(userId, params?): AsyncGenerator<Conversation, void & Conversation, undefined>
```

Retrieves all conversations, for a user

###### Parameters

• **userId**: `string`

The user id to retrieve conversations from.

• **params?**: [`ListConversationsParameters`](globals.md#listconversationsparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Conversation`](globals.md#conversation), `void` & [`Conversation`](globals.md#conversation), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields conversation items.

###### Example

List conversations with pagination using an iterator

```ts
for await (const conversation of conversationClient.listAllUserConversations(USER_ID)) {
  console.log(conversation.name);
}
```

###### Source

[conversations/lib/conversations.ts:374](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L374)

##### listAllUserSessions()

```ts
listAllUserSessions(userId, params?): AsyncGenerator<Session, void & Session, undefined>
```

Retrieves all session, for a user

###### Parameters

• **userId**: `string`

The user id to retrieve sessions from.

• **params?**: [`ListSessionParameters`](globals.md#listsessionparameters)= `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Session`](globals.md#session), `void` & [`Session`](globals.md#session), `undefined`\>

- An asynchronous generator.

###### Yields

- Yields session items.

###### Example

List sessions with pagination using an iterator

```ts
for await (const session of conversationClient.listAllUserSessions(USER_ID)) {
  console.log(session.id);
}
```

###### Source

[conversations/lib/conversations.ts:411](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L411)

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

##### updateConversation()

```ts
updateConversation(conversation): Promise<Conversation>
```

Updates an existing conversation with the provided details.

###### Parameters

• **conversation**: [`Conversation`](globals.md#conversation)

The conversation details to be updated.

###### Returns

`Promise`\<[`Conversation`](globals.md#conversation)\>

- A promise resolving to the updated conversation.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#updateConversation](https://developer.vonage.com/en/api/conversation#updateConversation)

###### Example

Update an conversation

```ts
const conversation = await conversationClient.updateConversation({
  id: conversation_ID,
  name: 'My Conversation',
});
console.log(conversation.name);
```

###### Source

[conversations/lib/conversations.ts:326](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L326)

##### updateMember()

```ts
updateMember(
   conversationId, 
   memberId, 
params): Promise<Member>
```

Updates an existing member with the provided details.

Setting the state to left will result in the member leaving the conversation.

###### Parameters

• **conversationId**: `string`

The conversation id to update the member in.

• **memberId**: `string`

The member details to be updated.

• **params**: [`UpdateMemberParameters`](globals.md#updatememberparameters)

The update parameters.

###### Returns

`Promise`\<[`Member`](globals.md#member)\>

- A promise resolving to the updated member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#updateMember](https://developer.vonage.com/en/api/conversation#updateMember)

###### Example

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

###### Source

[conversations/lib/conversations.ts:664](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/conversations.ts#L664)

## Type Aliases

### ASRResult

```ts
type ASRResult: object;
```

#### Type declaration

##### confidence

```ts
confidence: number;
```

Confidence of the word

##### word

```ts
word: string;
```

Word recognized

#### Source

[conversations/lib/types/messageASRBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageASRBody.ts#L3)

***

### AnyChannel

```ts
type AnyChannel: 
  | PhoneNumberChannel
  | SipChannel
  | AppChannel
  | WebSocketChannel
  | VbcChannel;
```

#### Source

[conversations/lib/types/anyChannel.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/anyChannel.ts#L7)

***

### AnyMessageBody

```ts
type AnyMessageBody: 
  | MessageASRBody
  | MessageChannelBody
  | MessageConversationBody
  | MessageCustomBody
  | MessageEventBody
  | MessageFileBody
  | MessageImageBody
  | MessageLegBody
  | MessageLocationBody
  | MessageMemberBody
  | MessageRTCAnswerBody
  | MessageRTCIdBody
  | MessageRecordBody
  | MessageRecordIdBody
  | MessageSIPDirectionBody
  | MessageSIPHangupBody
  | MessageSIPMachineBody
  | MessageSIPStatusBody
  | MessageSayBody
  | MessageSayIdBody
  | MessageStatusBody
  | MessageTemplateBody
  | MessageTextBody
  | MessageVCardBody
  | MessageVideoBody
  | MessageAudioBody;
```

#### Source

[conversations/lib/types/anyMessageBody.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/anyMessageBody.ts#L29)

***

### AnyMessageBodyResponse

```ts
type AnyMessageBodyResponse: { [P in keyof AnyMessageBody as SnakeToCamelCase<P>]: AnyMessageBody[P] };
```

#### Source

[conversations/lib/types/responses/eventResponse.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/eventResponse.ts#L14)

***

### AppChannel

```ts
type AppChannel: object;
```

Type representing an app channel.

#### Type declaration

##### type

```ts
type: ChannelType.APP;
```

The type of channel (app).

##### user

```ts
user: string;
```

The app user.

#### Source

[conversations/lib/types/appChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/appChannel.ts#L6)

***

### AudioSettings

```ts
type AudioSettings: object;
```

Type representing audio settings.

#### Type declaration

##### earmuffed

```ts
earmuffed: boolean;
```

Indicates whether audio is earmuffed.

##### enabled

```ts
enabled: boolean;
```

Indicates whether audio is enabled.

##### muted

```ts
muted: boolean;
```

Indicates whether audio is muted.

#### Source

[conversations/lib/types/audioSettings.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/audioSettings.ts#L4)

***

### AudioSettingsRequest

```ts
type AudioSettingsRequest: object;
```

#### Type declaration

##### audio

```ts
audio: boolean;
```

Indicates whether audio is active.

##### earmuffed

```ts
earmuffed: boolean;
```

Indicates whether audio is earmuffed.

##### enabled

```ts
enabled: boolean;
```

Indicates whether audio is enabled.

##### muted

```ts
muted: boolean;
```

Indicates whether audio is muted.

#### Source

[conversations/lib/types/requests/createMemberRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/requests/createMemberRequest.ts#L4)

***

### AudioSettingsResponse

```ts
type AudioSettingsResponse: object;
```

#### Type declaration

##### audio

```ts
audio: boolean;
```

Indicates whether audio is active.

##### earmuffed

```ts
earmuffed: boolean;
```

Indicates whether audio is earmuffed.

##### enabled

```ts
enabled: boolean;
```

Indicates whether audio is enabled.

##### muted

```ts
muted: boolean;
```

Indicates whether audio is muted.

#### Source

[conversations/lib/types/responses/memberResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/memberResponse.ts#L6)

***

### Conversation

```ts
type Conversation: object;
```

Represents a conversation

#### Type declaration

##### callback?

```ts
optional callback: ConversationCallback;
```

Callback information (optional).

###### Remarks

This is not set when fetching a converstion from the API.

##### displayName?

```ts
optional displayName: string;
```

The public-facing name of the conversation.

##### id?

```ts
optional readonly id: string;
```

The unique identifier for this conversation.

##### imageUrl?

```ts
optional imageUrl: string;
```

An image URL associated with the conversation.

##### name?

```ts
optional name: string;
```

Your internal conversation name. Must be unique.

##### numbers?

```ts
optional numbers: AnyChannel[];
```

Communication channels (optional).

###### Remarks

This is not set when fetching a converstion from the API.

##### properties?

```ts
optional properties: object;
```

The conversation's properties

##### properties.customData

```ts
customData: Record<string, unknown>;
```

Custom key-value pairs to be included with the conversation.

##### properties.customSortKey

```ts
customSortKey: string;
```

The conversation's custom sort key.

##### properties.ttl?

```ts
optional ttl: number;
```

The conversation's time to leave.

After how many seconds the conversation is deleted.

##### properties.type

```ts
type: string;
```

The conversation's type.

##### sequenceNumber?

```ts
optional readonly sequenceNumber: number;
```

The last Event ID in this conversation.

This ID can be used to retrieve a specific event.

##### state?

```ts
optional state: ConversationState;
```

The conversation's state.

##### status?

```ts
optional readonly status: ConversationState;
```

The conversation's status.

##### timestamp?

```ts
optional readonly timestamp: object;
```

Timestamps for when the conversation was created, updated, and destroyed.

##### timestamp.created?

```ts
optional readonly created: string;
```

The time the conversation was created.

##### timestamp.destroyed?

```ts
optional readonly destroyed: string;
```

The time the conversation was destroyed (if applicable).

##### timestamp.updated?

```ts
optional readonly updated: string;
```

The time the conversation was last updated.

#### Source

[conversations/lib/types/conversation.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/conversation.ts#L8)

***

### ConversationCallback

```ts
type ConversationCallback: object;
```

Type representing a callback object in a conversation request.

#### Type declaration

##### eventMask?

```ts
optional eventMask: string;
```

The event mask for the callback.

##### method?

```ts
optional method: "POST" | "GET";
```

The callback method.

##### params?

```ts
optional params: object;
```

Callback parameters.

##### params.applicationId?

```ts
optional applicationId: string;
```

The application ID for the callback.

##### params.nccoUrl?

```ts
optional nccoUrl: string;
```

The NCCO URL for the callback.

##### url?

```ts
optional url: string;
```

The callback URL.

#### Source

[conversations/lib/types/conversationCallback.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/conversationCallback.ts#L5)

***

### ConversationCallbackRequest

```ts
type ConversationCallbackRequest: object;
```

Type representing a callback object in a conversation request.

#### Type declaration

##### event\_mask?

```ts
optional event_mask: string;
```

The event mask for the callback.

##### method

```ts
method: "POST" | "GET";
```

The callback method.

##### params?

```ts
optional params: object;
```

Callback parameters.

##### params.application\_id

```ts
application_id: string;
```

The application ID for the callback.

##### params.ncco\_url

```ts
ncco_url: string;
```

The NCCO URL for the callback.

##### url?

```ts
optional url: string;
```

The callback URL.

#### Source

[conversations/lib/types/requests/conversationCallbackRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/requests/conversationCallbackRequest.ts#L4)

***

### ConversationPage

```ts
type ConversationPage: object;
```

A page of conversations.

#### Type declaration

##### conversations

```ts
conversations: Conversation[];
```

Conversations for the page.

##### links?

```ts
optional links: Record<string, APILink>;
```

HAL links for the page.

##### pageSize

```ts
pageSize: number;
```

How many items are in the page.

#### Source

[conversations/lib/types/conversationPage.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/conversationPage.ts#L7)

***

### ConversationPageResponse

```ts
type ConversationPageResponse: object & APILinks;
```

Represents the response for listing conversations retrieved from the API.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

Embedded data containing a list of conversations.

##### \_embedded.conversations

```ts
conversations: ConversationResponse[];
```

##### page\_size

```ts
page_size: number;
```

The number of records returned in this response.

#### Source

[conversations/lib/types/responses/conversationPageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/conversationPageResponse.ts#L7)

***

### ConversationResponse

```ts
type ConversationResponse: object & Omit<Conversation, "sequenceNumber" | "displayName" | "imageUrl" | "properties"> & APILinks;
```

Represents a conversation as it is returned from the API.

#### Type declaration

##### display\_name?

```ts
optional display_name: string;
```

The public-facing name of the conversation.

##### image\_url?

```ts
optional image_url: string;
```

An image URL associated with the conversation.

##### properties?

```ts
optional properties: object;
```

The conversation's properties

##### properties.custom\_data

```ts
custom_data: Record<string, unknown>;
```

Custom key-value pairs to be included with the conversation.

##### properties.custom\_sort\_key

```ts
custom_sort_key: string;
```

The conversation's custom sort key.

##### properties.ttl?

```ts
optional ttl: number;
```

The conversation's time to leave.

After how many seconds the conversation is deleted.

##### properties.type

```ts
type: string;
```

The conversation's type.

##### sequence\_number

```ts
sequence_number: number;
```

The last Event ID in this conversation. This ID can be used to retrieve a specific event.

#### Source

[conversations/lib/types/responses/conversationResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/conversationResponse.ts#L7)

***

### CreateConversationRequest

```ts
type CreateConversationRequest: object;
```

Type representing a request to create a conversation.

#### Type declaration

##### callback?

```ts
optional callback: ConversationCallbackRequest;
```

Callback information (optional).

##### display\_name

```ts
display_name: string;
```

The public-facing name of the conversation.

##### image\_url

```ts
image_url: string;
```

An image URL associated with the conversation.

##### name

```ts
name: string;
```

Your internal conversation name.

##### numbers?

```ts
optional numbers: (
  | PhoneNumberChannel
  | SipChannel
  | AppChannel
  | WebSocketChannel
  | VbcChannel)[];
```

Communication channels (optional).

##### properties?

```ts
optional properties: object;
```

Conversation properties (optional).

##### properties.custom\_data?

```ts
optional custom_data: Record<string, unknown>;
```

Custom data as key-value pairs (optional).

##### properties.custom\_sort\_key?

```ts
optional custom_sort_key: string;
```

Custom sort key (optional).

##### properties.ttl?

```ts
optional ttl: number;
```

Time to leave in seconds for an empty conversation (optional).

##### properties.type?

```ts
optional type: string;
```

Custom conversation type (optional).

#### Source

[conversations/lib/types/requests/createConversationRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/requests/createConversationRequest.ts#L11)

***

### CreateEventRequest

```ts
type CreateEventRequest: object & Pick<Event, "type" | "from">;
```

#### Type declaration

##### body

```ts
body: AnyMessageBodyResponse;
```

#### Source

[conversations/lib/types/requests/createEventRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/requests/createEventRequest.ts#L4)

***

### CreateMemberRequest

```ts
type CreateMemberRequest: object;
```

A Member as its sent to the API

#### Type declaration

##### channel

```ts
channel: AnyChannel;
```

The channel associated with the member.

##### from

```ts
from: string;
```

The user who invited the member.

##### knocking\_id

```ts
knocking_id: string;
```

The knocking ID for the member.

##### media

```ts
media: object;
```

Media-related information for the member.

##### media.audio

```ts
audio: boolean;
```

Indicates whether the member has audio.

##### media.audio\_settings

```ts
audio_settings: AudioSettingsRequest;
```

Audio settings for the member.

##### member\_id\_inviting

```ts
member_id_inviting: string;
```

The member who invited the member.

##### state

```ts
state: MemberState;
```

The member's state

##### user

```ts
user: object;
```

The matching user for this member.

##### user.id

```ts
id: string;
```

The user's ID.

##### user.name

```ts
name: string;
```

The user's name.

#### Source

[conversations/lib/types/requests/createMemberRequest.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/requests/createMemberRequest.ts#L29)

***

### Event

```ts
type Event: object;
```

#### Type declaration

##### body

```ts
body: AnyMessageBody;
```

Data of the event.

##### from

```ts
from: string;
```

Member ID of the event.

##### fromMember?

```ts
optional fromMember: object;
```

Sender Memeber

##### fromMember.id

```ts
id: string;
```

Member ID

##### fromUser?

```ts
optional fromUser: EventUser;
```

Sender User

##### id

```ts
id: number;
```

The ID of the message.

##### timestamp?

```ts
optional timestamp: string;
```

Timestamp of the event.

##### type

```ts
type: EventType;
```

Message type

#### Source

[conversations/lib/types/event.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/event.ts#L5)

***

### EventPage

```ts
type EventPage: object;
```

#### Type declaration

##### events

```ts
events: Event[];
```

Embedded events.

##### links?

```ts
optional links: Record<string, APILink>;
```

Links to other resources.

##### pageSize

```ts
pageSize: number;
```

The number of items returned on this page.

#### Source

[conversations/lib/types/eventPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/eventPage.ts#L4)

***

### EventPageResponse

```ts
type EventPageResponse: object & APILinks;
```

#### Type declaration

##### \_embedded

```ts
_embedded: EventResponse[];
```

Embedded events.

##### page\_size

```ts
page_size: number;
```

The number of items returned on this page.

#### Source

[conversations/lib/types/responses/eventPageResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/eventPageResponse.ts#L4)

***

### EventResponse

```ts
type EventResponse: object & Omit<Event, "fromUser" | "body" | "fromMember"> & APILinks;
```

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

##### \_embedded.from\_member

```ts
from_member: object;
```

##### \_embedded.from\_member.id

```ts
id: string;
```

##### \_embedded.from\_user

```ts
from_user: EventUserResponse;
```

##### body

```ts
body: AnyMessageBodyResponse;
```

#### Source

[conversations/lib/types/responses/eventResponse.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/eventResponse.ts#L18)

***

### EventUser

```ts
type EventUser: object;
```

#### Type declaration

##### customData?

```ts
optional customData: Record<string, unknown>;
```

The user's custom data.

##### displayName

```ts
displayName: string;
```

The user's display name.

##### id

```ts
id: string;
```

The user's ID.

##### imageUrl?

```ts
optional imageUrl: string;
```

The user's avatar URL.

##### name

```ts
name: string;
```

The user's name.

#### Source

[conversations/lib/types/eventUser.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/eventUser.ts#L1)

***

### EventUserResponse

```ts
type EventUserResponse: object & Omit<EventUser, "displayName">;
```

#### Type declaration

##### display\_name

```ts
display_name: string;
```

#### Source

[conversations/lib/types/responses/eventResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/eventResponse.ts#L10)

***

### InitiatorInvited

```ts
type InitiatorInvited: object;
```

#### Type declaration

##### invited

```ts
invited: object;
```

Details about the initiator when the member invited.

##### invited.isSystem

```ts
isSystem: boolean;
```

true if the user was invited by an admin JWT

#### Source

[conversations/lib/types/member.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/member.ts#L31)

***

### InitiatorInvitedResponse

```ts
type InitiatorInvitedResponse: object;
```

Type representing the invited initiator as its returned from the API.

#### Type declaration

##### invited

```ts
invited: object;
```

Details about the initiator when the member invited.

##### invited.is\_system

```ts
is_system: boolean;
```

true if the user was invited by an admin JWT

#### Source

[conversations/lib/types/responses/memberResponse.ts:56](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/memberResponse.ts#L56)

***

### InitiatorJoined

```ts
type InitiatorJoined: object;
```

Type representing the joined initiator.

#### Type declaration

##### joined

```ts
joined: object;
```

Details about the initiator when the member joined.

##### joined.isSystem

```ts
isSystem: boolean;
```

true if the user was invited by an admin JWT

##### joined.memberId

```ts
memberId: string;
```

The member ID of the initiator.

##### joined.userId

```ts
userId: string;
```

The user ID of the initiator.

#### Source

[conversations/lib/types/member.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/member.ts#L9)

***

### InitiatorJoinedResponse

```ts
type InitiatorJoinedResponse: object;
```

Type representing the joined initiator as its returned from the API.

#### Type declaration

##### joined

```ts
joined: object;
```

Details about the initiator when the member joined.

##### joined.is\_system

```ts
is_system: boolean;
```

true if the user was invited by an admin JWT

##### joined.member\_id

```ts
member_id: string;
```

The member ID of the initiator.

##### joined.user\_id

```ts
user_id: string;
```

The user ID of the initiator.

#### Source

[conversations/lib/types/responses/memberResponse.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/memberResponse.ts#L31)

***

### LegState

```ts
type LegState: object;
```

#### Type declaration

##### reason?

```ts
optional reason: ReasonCode;
```

Reason code of the message leg

##### status

```ts
status: LegStatus;
```

Status of the message leg

##### succssful?

```ts
optional succssful: boolean;
```

If the leg is successful

#### Source

[conversations/lib/types/messageLegBody.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageLegBody.ts#L5)

***

### ListConversationsParameters

```ts
type ListConversationsParameters: object;
```

Represents the query parameters for listing conversations.

#### Type declaration

##### byUser?

```ts
optional byUser: string;
```

Return the records that were created by this user.

##### cursor?

```ts
optional cursor: string;
```

The cursor to start returning results from.
You are not expected to provide this manually but to follow the URL
provided in _links.next.href or _links.prev.href in the response which contains a cursor value.

###### Remarks

When using the generator from the client, this is handled for you.

##### dateEnd?

```ts
optional dateEnd: string;
```

Return the records that occurred before this point in time.

##### dateStart?

```ts
optional dateStart: string;
```

Return the records that occurred after this point in time.

##### includeCustomData?

```ts
optional includeCustomData: boolean;
```

Include custom data for the conversation

##### order?

```ts
optional order: "asc" | "desc";
```

Return the records in ascending or descending order.
Must be one of: 'asc', 'desc'.

##### pageSize?

```ts
optional pageSize: number;
```

Return this amount of records in the response.

#### Source

[conversations/lib/types/parameters/listConversationsParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/parameters/listConversationsParameters.ts#L4)

***

### ListEventParameters

```ts
type ListEventParameters: object;
```

List Event Parameters

#### Type declaration

##### cursor?

```ts
optional cursor: string;
```

The cursor to start returning results from.
You are not expected to provide this manually, but to follow the URL provided
in _links.next.href or _links.prev.href in the response which contains a cursor value.

##### endId?

```ts
optional endId: string;
```

The ID to end returning events at.

##### eventType?

```ts
optional eventType: string;
```

The type of event to search for. Does not currently support custom events.

##### excludeDeletedEvents?

```ts
optional excludeDeletedEvents: boolean;
```

Exclude deleted events.

##### order?

```ts
optional order: "asc" | "desc";
```

Return the records in ascending or descending order.
Must be one of: 'asc', 'desc'.

##### pageSize?

```ts
optional pageSize: number;
```

Return this amount of records in the response.

##### startId?

```ts
optional startId: string;
```

The ID to start returning events at.

#### Source

[conversations/lib/types/parameters/listEventParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/parameters/listEventParameters.ts#L4)

***

### ListMemberParameters

```ts
type ListMemberParameters: object;
```

#### Type declaration

##### cursor?

```ts
optional cursor: string;
```

Return the records starting from this cursor

You are not expected to provide this manually, but to follow the url
provided in _links.next.href or _links.prev.href in the response which
contains a cursor value.

##### order?

```ts
optional order: "asc" | "desc";
```

Return the records in ascending or descending order

##### pageSize?

```ts
optional pageSize: number;
```

Return this number of members

#### Source

[conversations/lib/types/parameters/listMemberParameters.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/parameters/listMemberParameters.ts#L1)

***

### ListMemberResponse

```ts
type ListMemberResponse: object & APILinks;
```

A Mmbmer as its returned from the API in the listMembers

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

##### \_embedded.user

```ts
user: MemberUserResponse;
```

The matching user for this member.

##### id

```ts
id: string;
```

The member's id

##### state

```ts
state: MemberState;
```

The member's state

#### Source

[conversations/lib/types/responses/listMemberResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/listMemberResponse.ts#L9)

***

### ListSessionParameters

```ts
type ListSessionParameters: object;
```

#### Type declaration

##### cursor?

```ts
optional cursor: string;
```

The cursor to start returning results from.

You are not expected to provide this manually but to follow the URL
provided in _links.next.href or _links.prev.href in the response which contains a cursor value.

###### Remarks

When using the generator from the client, this is handled for you.

##### order?

```ts
optional order: "asc" | "desc";
```

Return the records in ascending or descending order.

##### pageSize?

```ts
optional pageSize: number;
```

Return the records per page

#### Source

[conversations/lib/types/parameters/listSessionParameters.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/parameters/listSessionParameters.ts#L1)

***

### Member

```ts
type Member: object;
```

Type representing a member in a conversation.

#### Type declaration

##### channel?

```ts
optional channel: AnyChannel;
```

The channel associated with the member.

##### conversationId?

```ts
optional conversationId: string;
```

##### id?

```ts
optional id: string;
```

The unique ID of the member.

##### initiator?

```ts
optional initiator: InitiatorJoined | InitiatorInvited;
```

The initiator of the member's joining.

##### invitedBy

```ts
invitedBy: string;
```

The user who invited the member.

##### knockingId

```ts
knockingId: string;
```

The knocking ID for the member.

##### media?

```ts
optional media: object;
```

Media-related information for the member.

##### media.audio

```ts
audio: boolean;
```

Indicates whether audio is active.

##### media.audioSettings

```ts
audioSettings: AudioSettings;
```

Audio settings for the member.

##### state?

```ts
optional state: MemberState;
```

The state of the member (INVITED, JOINED, LEFT, UNKNOWN).

##### timestamp?

```ts
optional timestamp: object;
```

Timestamps for various states of the member.

##### timestamp.invited

```ts
invited: string;
```

Timestamp when the member was invited.

##### timestamp.joined

```ts
joined: string;
```

Timestamp when the member joined.

##### timestamp.left

```ts
left: string;
```

Timestamp when the member left.

##### user

```ts
user: UserType;
```

The user associated with the member.

###### Remarks

Either the user id or name is required.

#### Source

[conversations/lib/types/member.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/member.ts#L46)

***

### MemberPage

```ts
type MemberPage: object;
```

#### Type declaration

##### links?

```ts
optional links: Record<string, APILink>;
```

HAL links for the page.

##### members

```ts
members: Member[];
```

The list of members.

##### pageSize

```ts
pageSize: number;
```

The list of members.

#### Source

[conversations/lib/types/memberPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/memberPage.ts#L4)

***

### MemberPageResponse

```ts
type MemberPageResponse: object & APILinks;
```

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

HAL Page response

##### \_embedded.members

```ts
members: ListMemberResponse[];
```

The members in the page.

##### page\_size

```ts
page_size: number;
```

Number of members in the page.

#### Source

[conversations/lib/types/responses/memberPageResponse.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/memberPageResponse.ts#L5)

***

### MemberResponse

```ts
type MemberResponse: object & APILinks;
```

A Mmbmer as its returned from the API

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

##### \_embedded.user

```ts
user: MemberUserResponse;
```

The matching user for this member.

##### channel

```ts
channel: AnyChannel;
```

The channel associated with the member.

##### id

```ts
id: string;
```

The member's id

##### initiator

```ts
initiator: InitiatorJoinedResponse | InitiatorInvitedResponse;
```

The initiator of the member's joining.

##### invited\_by

```ts
invited_by: string;
```

The user who invited the member.

##### knocking\_id

```ts
knocking_id: string;
```

The knocking ID for the member.

##### media

```ts
media: object;
```

Media-related information for the member.

##### media.audio

```ts
audio: boolean;
```

Indicates whether audio is active.

##### media.audio\_settings

```ts
audio_settings: AudioSettingsResponse;
```

Audio settings for the member.

##### state

```ts
state: MemberState;
```

The member's state

##### timestamp

```ts
timestamp: object;
```

Timestamps for various states of the member.

##### timestamp.invited

```ts
invited: string;
```

Timestamp when the member was invited.

##### timestamp.joined

```ts
joined: string;
```

Timestamp when the member joined.

##### timestamp.left

```ts
left: string;
```

Timestamp when the member left.

#### Source

[conversations/lib/types/responses/memberResponse.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/memberResponse.ts#L71)

***

### MemberUserResponse

```ts
type MemberUserResponse: object & APILinks;
```

The user as its returned from the API

#### Type declaration

##### display\_name

```ts
display_name: string;
```

A string to be displayed for the user. This does not have to be unique.

##### id

```ts
id: string;
```

The user's id

##### name

```ts
name: string;
```

The Unique name for the user

#### Source

[conversations/lib/types/responses/memberUserResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/memberUserResponse.ts#L6)

***

### MessageASRBody

```ts
type MessageASRBody: object;
```

#### Type declaration

##### asr

```ts
asr: object;
```

ASR Result

##### asr.asrId

```ts
asrId: string;
```

ASR Id

##### asr.callId

```ts
callId: string;
```

ASR Call Id

##### asr.endTime?

```ts
optional endTime: string;
```

ASR End Time

###### Remarks

Present only when recording is done

##### asr.error

```ts
error: string;
```

ASR Error

##### asr.format?

```ts
optional format: string;
```

ASR Audio Format

###### Remarks

Present only when recording is done

##### asr.mediaServiceUUID?

```ts
optional mediaServiceUUID: string;
```

ASR Media Service UUID

###### Remarks

Present only when recording is done

##### asr.result?

```ts
optional result: ASRResult[];
```

ASR Results

###### Remarks

Present only when recording is happening

##### asr.size?

```ts
optional size: number;
```

ASR File size

###### Remarks

Present only when recording is done

##### asr.startTime?

```ts
optional startTime: string;
```

ASR Start Time

###### Remarks

Present only when recording is done

##### asr.timeoutReason?

```ts
optional timeoutReason: string;
```

ASR Timeout Reason

###### Remarks

Present only when recording is happening

##### channel

```ts
channel: MessageChannelBody;
```

Channel Information

#### Source

[conversations/lib/types/messageASRBody.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageASRBody.ts#L15)

***

### MessageAudioBody

```ts
type MessageAudioBody: object;
```

#### Type declaration

##### audio

```ts
audio: object;
```

Message audio

##### audio.url

```ts
url: string;
```

Audio URL

##### messageType

```ts
messageType: EventMessageType.AUDIO;
```

Message type

#### Source

[conversations/lib/types/messageAudioBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageAudioBody.ts#L3)

***

### MessageChannelBody

```ts
type MessageChannelBody: object;
```

#### Type declaration

##### channel

```ts
channel: object;
```

Channel Details

##### channel.from

```ts
from: AnyChannel;
```

Channel is coming from user/type

##### channel.to

```ts
to: AnyChannel;
```

Channel is going to user/type

##### headers

```ts
headers: Record<string, string>;
```

Message headers

##### id

```ts
id: string;
```

Message ID

##### type

```ts
type: ChannelType;
```

Message Type

#### Source

[conversations/lib/types/messageChannelBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageChannelBody.ts#L4)

***

### MessageConversationBody

```ts
type MessageConversationBody: object;
```

#### Type declaration

##### displayName?

```ts
optional displayName: string;
```

The conversation display name.

##### id

```ts
id: string;
```

The conversation id.

##### imageUrl?

```ts
optional imageUrl: string;
```

The image for the conversation.

##### name

```ts
name: string;
```

The conversation name.

##### state

```ts
state: ConversationState;
```

The conversation state.

##### timestamp?

```ts
optional readonly timestamp: object;
```

Timestamps for when the conversation was created, updated, and destroyed.

##### timestamp.created?

```ts
optional readonly created: string;
```

The time the conversation was created.

##### timestamp.destroyed?

```ts
optional readonly destroyed: string;
```

The time the conversation was destroyed (if applicable).

##### timestamp.updated?

```ts
optional readonly updated: string;
```

The time the conversation was last updated.

#### Source

[conversations/lib/types/messageConversationBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageConversationBody.ts#L3)

***

### MessageCustomBody

```ts
type MessageCustomBody: object;
```

#### Type declaration

##### custom

```ts
custom: Record<string, number | string | boolean>;
```

Custom data for message

##### messageType

```ts
messageType: EventMessageType.CUSTOM;
```

Message type

#### Source

[conversations/lib/types/messageCustomBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageCustomBody.ts#L4)

***

### MessageEventBody

```ts
type MessageEventBody: object;
```

#### Type declaration

##### eventId

```ts
eventId: string;
```

The event id.

#### Source

[conversations/lib/types/messageEventBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageEventBody.ts#L1)

***

### MessageFileBody

```ts
type MessageFileBody: object;
```

#### Type declaration

##### file

```ts
file: object;
```

##### file.url

```ts
url: string;
```

File URL

##### messageType

```ts
messageType: EventMessageType.FILE;
```

Message type

#### Source

[conversations/lib/types/messageFileBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageFileBody.ts#L3)

***

### MessageImageBody

```ts
type MessageImageBody: object;
```

#### Type declaration

##### image

```ts
image: object;
```

Message image

##### image.url

```ts
url: string;
```

Image URL

##### messageType

```ts
messageType: EventMessageType.IMAGE;
```

Message type

#### Source

[conversations/lib/types/messageImageBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageImageBody.ts#L3)

***

### MessageLegBody

```ts
type MessageLegBody: object;
```

#### Type declaration

##### direction

```ts
direction: CallDirection;
```

Call direction of the message leg

##### legId

```ts
legId: string;
```

Id of the message leg

##### state

```ts
state: LegState;
```

State of the message leg

##### status

```ts
status: CallStatus;
```

Call status of the message leg

##### statusHistory

```ts
statusHistory: object;
```

Last status of the leg

##### statusHistory.conversationId?

```ts
optional conversationId: string;
```

Conversation Id

##### statusHistory.knockerId?

```ts
optional knockerId: string;
```

Id of the knocker

##### statusHistory.memberId?

```ts
optional memberId: string;
```

Member Id

##### statusHistory.state

```ts
state: LegState;
```

Last state of the leg

##### statusHistory.status

```ts
status: CallStatus;
```

Call status of the leg

##### type

```ts
type: Channels;
```

Channel type of the message leg

#### Source

[conversations/lib/types/messageLegBody.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageLegBody.ts#L23)

***

### MessageLocationBody

```ts
type MessageLocationBody: object;
```

#### Type declaration

##### location

```ts
location: object;
```

##### location.address

```ts
address: string;
```

Address

##### location.latitude

```ts
latitude: string;
```

Latitude

##### location.longitude

```ts
longitude: string;
```

Longitude

##### location.name

```ts
name: string;
```

Name

##### messageType

```ts
messageType: EventMessageType.LOCATION;
```

Message Type

#### Source

[conversations/lib/types/messageLocationBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageLocationBody.ts#L3)

***

### MessageMemberBody

```ts
type MessageMemberBody: object & Omit<Member, "status" | "id" | "conversationId"> & Omit<UpdateMemberParameters, "state" | "from">;
```

#### Type declaration

##### audio?

```ts
optional audio: boolean;
```

Audio Message

##### memberId

```ts
memberId: string;
```

Member ID

#### Source

[conversations/lib/types/messageMemberBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageMemberBody.ts#L4)

***

### MessagePlayDTMFBody

```ts
type MessagePlayDTMFBody: object;
```

#### Type declaration

##### channel

```ts
channel: object;
```

Channel information.

##### channel.from

```ts
from: object;
```

Channel message was sent from.

##### channel.from.from

```ts
from: object;
```

From Channel information.

##### channel.from.from.type

```ts
type: Channels;
```

Channel type.

##### channel.from.to

```ts
to: object;
```

To Channel information.

##### channel.from.to.type

```ts
type: string;
```

Channel type.

##### channel.from.to.user

```ts
user: string;
```

User ID.

##### channel.from.type

```ts
type: Channels;
```

Channel type.

##### channel.headers

```ts
headers: Record<string, string>;
```

Message headers

##### channel.id

```ts
id: string;
```

Mmessage Id

##### channel.to

```ts
to: object;
```

Channel message was sent to.

##### channel.to.from

```ts
from: object;
```

From Channel information.

##### channel.to.from.type

```ts
type: Channels;
```

Channel type.

##### channel.to.to

```ts
to: object;
```

To Channel information.

##### channel.to.to.type

```ts
type: string;
```

Channel type.

##### channel.to.to.user

```ts
user: string;
```

User ID.

##### channel.to.type

```ts
type: Channels;
```

Channel type.

##### channel.type

```ts
type: 
  | "app"
  | "phone"
  | "sip"
  | "websocket"
  | "vcp"
  | "websocket";
```

Message type

##### digits

```ts
digits: string;
```

The digits to play.

##### dtmfSeq?

```ts
optional dtmfSeq: number;
```

The sequence number of the DTMF event.

##### duration

```ts
duration: number;
```

The duration of the DTMF event.

##### method

```ts
method: "in";
```

The method used to send the DTMF event.

#### Source

[conversations/lib/types/messagePlayDTMFBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messagePlayDTMFBody.ts#L3)

***

### MessageRTCAnswerBody

```ts
type MessageRTCAnswerBody: object & MessageRTCIdBody;
```

#### Type declaration

##### answer

```ts
answer: string;
```

##### isFromMb

```ts
isFromMb: boolean;
```

##### sessionDestination

```ts
sessionDestination: string;
```

#### Source

[conversations/lib/types/messageRTCAnswerBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageRTCAnswerBody.ts#L3)

***

### MessageRTCIdBody

```ts
type MessageRTCIdBody: object;
```

#### Type declaration

##### rtcId

```ts
rtcId: string;
```

RTC ID

#### Source

[conversations/lib/types/messageRTCIdBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageRTCIdBody.ts#L1)

***

### MessageRandomBody

```ts
type MessageRandomBody: object;
```

#### Type declaration

##### messageType

```ts
messageType: EventMessageType.RANDOM;
```

#### Source

[conversations/lib/types/messageRandomBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageRandomBody.ts#L3)

***

### MessageRecordBody

```ts
type MessageRecordBody: object;
```

#### Type declaration

##### beepEnd

```ts
beepEnd: boolean;
```

Play beep at the end of the recording

##### beepStart

```ts
beepStart: boolean;
```

Play beep at the beginning of the recording

##### channels

```ts
channels: number;
```

Number of channels

##### detectSpeach

```ts
detectSpeach: boolean;
```

Detect speech

##### format

```ts
format: string;
```

Audio format

##### multiTrack

```ts
multiTrack: boolean;
```

Recording has multiple tracks

##### recordId

```ts
recordId: string;
```

Recording ID

##### split

```ts
split: boolean;
```

Split the audio

##### streamed

```ts
streamed: boolean;
```

Audio is streamed

##### transcription

```ts
transcription: object;
```

Transcription settings

##### transcription.language

```ts
language: string;
```

Transcription language

##### transcription.sentimentAnalysis

```ts
sentimentAnalysis: boolean;
```

Include sentiment analysis

##### validity

```ts
validity: number;
```

Recording URL

#### Source

[conversations/lib/types/messageRecordBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageRecordBody.ts#L1)

***

### MessageRecordIdBody

```ts
type MessageRecordIdBody: object;
```

#### Type declaration

##### recordId

```ts
recordId: string;
```

Recording ID

#### Source

[conversations/lib/types/messageRecordIdBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageRecordIdBody.ts#L1)

***

### MessageSIPBody

```ts
type MessageSIPBody: object;
```

Standard SIP and RTC message body

#### Remarks

This is the same body for RTC and SIP

#### Type declaration

##### channel

```ts
channel: AnyChannel;
```

Call channel

#### Source

[conversations/lib/types/messageSIPBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageSIPBody.ts#L8)

***

### MessageSIPDirectionBody

```ts
type MessageSIPDirectionBody: object & MessageSIPBody;
```

Standard SIP and RTC message body with direction

#### Remarks

This is the same body for RTC and SIP

#### Type declaration

##### direction

```ts
direction: CallDirection;
```

Direction of the call

#### Source

[conversations/lib/types/messageSIPDirectionBody.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageSIPDirectionBody.ts#L9)

***

### MessageSIPHangupBody

```ts
type MessageSIPHangupBody: object & MessageSIPDirectionBody;
```

Standard SIP and RTC

#### Remarks

This is the same body for RTC and SIP

#### Type declaration

##### bandwidth

```ts
bandwidth: object;
```

Bandwidth of the call

##### bandwidth.byteIn

```ts
byteIn: number;
```

Total number of bytes received

##### bandwidth.byteOut

```ts
byteOut: number;
```

Total number of bytes sent

##### quality

```ts
quality: object;
```

Quality of the call

##### quality.flawTotal

```ts
flawTotal: number;
```

Total number of packets that had flaws

##### quality.jitterBurstRate

```ts
jitterBurstRate: number;
```

Average amount of jitter burst

##### quality.jitterLossRate

```ts
jitterLossRate: number;
```

Average amount of jitter loss

##### quality.jitterMaxVar

```ts
jitterMaxVar: number;
```

Most amount ofjitter

##### quality.jitterMinVar

```ts
jitterMinVar: number;
```

Least amount of jitter

##### quality.mosScore

```ts
mosScore: number;
```

The MOS score of the call

##### quality.packetCnt

```ts
packetCnt: number;
```

Total number of packets

##### quality.packetLossPerc

```ts
packetLossPerc: number;
```

Total number of packets lost

##### quality.qualityPercentage

```ts
qualityPercentage: number;
```

The percentage of the call that was not silence

##### reason

```ts
reason: object;
```

The reason of the call hangup

##### reason.code

```ts
code: string;
```

The SIP reason Code of the call

##### reason.sipCode

```ts
sipCode: string;
```

The SIP code of the call

##### reason.text

```ts
text: string;
```

The reason of the call

#### Source

[conversations/lib/types/messageSIPHangupBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageSIPHangupBody.ts#L8)

***

### MessageSIPMachineBody

```ts
type MessageSIPMachineBody: object & MessageSIPBody;
```

#### Type declaration

##### confidence

```ts
confidence: number;
```

Confidence of the machine detection

##### type

```ts
type: string;
```

Type of SIP call

#### Source

[conversations/lib/types/messageSIPMachineBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageSIPMachineBody.ts#L3)

***

### MessageSIPStatusBody

```ts
type MessageSIPStatusBody: object & MessageSIPBody;
```

SIP and RTC message body with status

#### Remarks

This is the same body for RTC and SIP

#### Type declaration

##### direction

```ts
direction: CallDirection;
```

Direction of the call

##### duration

```ts
duration: string;
```

Call duration

##### endTime

```ts
endTime: string;
```

Time of the end of the call

##### from

```ts
from: string;
```

Phone number of the caller

##### networkCode

```ts
networkCode: string;
```

Network code of the caller

##### price

```ts
price: string;
```

Price for the call

##### rate

```ts
rate: string;
```

Rate per minute

##### requestTime

```ts
requestTime: string;
```

Time of the request

##### startTime

```ts
startTime: string;
```

Time of the start of the call

##### state

```ts
state: object;
```

State of the call

##### state.status

```ts
status: CallStatus;
```

Status of the call

##### status

```ts
status: CallStatus;
```

Status of the call

##### to

```ts
to: string;
```

Phone number

#### Source

[conversations/lib/types/messageSIPStatusBody.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageSIPStatusBody.ts#L9)

***

### MessageSayBody

```ts
type MessageSayBody: object;
```

#### Type declaration

##### language

```ts
language: string;
```

The language of the voice

##### level

```ts
level: number;
```

Volume level

##### loop

```ts
loop: number;
```

Number of times to repeat the audio

##### premium

```ts
premium: boolean;
```

Whether to use the premium voice

##### queue

```ts
queue: boolean;
```

Queue the audio

##### ssml

```ts
ssml: boolean;
```

Whether to use SSML

##### style

```ts
style: number;
```

The style of the voice

##### text

```ts
text: string;
```

The text to say

##### voiceName

```ts
voiceName: string;
```

The name of the voice to use

#### Source

[conversations/lib/types/messageSayBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageSayBody.ts#L1)

***

### MessageSayIdBody

```ts
type MessageSayIdBody: object;
```

#### Type declaration

##### sayId

```ts
sayId: string;
```

The ID of the message.

#### Source

[conversations/lib/types/messageSayIdBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageSayIdBody.ts#L1)

***

### MessageStatusBody

```ts
type MessageStatusBody: object;
```

#### Type declaration

##### audio?

```ts
optional audio: object;
```

##### audio.url

```ts
url: string;
```

Audio URL

##### channelType?

```ts
optional channelType: 
  | "sms"
  | "mms"
  | "whatsapp"
  | "viber"
  | "messenger";
```

Channel type

##### custom?

```ts
optional custom: Record<string, unknown>;
```

##### error?

```ts
optional error: Record<string, unknown>;
```

Message error

##### file?

```ts
optional file: object;
```

##### file.url

```ts
url: string;
```

File URL

##### from?

```ts
optional from: string;
```

Member ID of the sender.

##### image?

```ts
optional image: object;
```

##### image.url

```ts
url: string;
```

Image URL

##### location?

```ts
optional location: object;
```

##### location.address

```ts
address: string;
```

Location address

##### location.latitude

```ts
latitude: number;
```

Latitude

##### location.longitude

```ts
longitude: number;
```

Longitude

##### location.name

```ts
name: string;
```

Location name

##### messageType?

```ts
optional messageType: EventMessageType;
```

Type of event

##### messageUUID?

```ts
optional messageUUID: string;
```

The ID of the message.

##### originalEventId?

```ts
optional originalEventId: string;
```

The ID of the message.

##### template?

```ts
optional template: object;
```

##### template.name

```ts
name: string;
```

##### template.parameters

```ts
parameters: string[];
```

Template variables

##### text?

```ts
optional text: string;
```

Message text

##### to?

```ts
optional to: string;
```

Member ID of the recipient.

##### vcard?

```ts
optional vcard: object;
```

##### vcard.url

```ts
url: string;
```

VCard URL

##### video?

```ts
optional video: object;
```

##### video.url

```ts
url: string;
```

Video URL

##### whatsapp?

```ts
optional whatsapp: object;
```

##### whatsapp.locale

```ts
locale: string;
```

Whats App locale

##### whatsapp.policy

```ts
policy: string;
```

Whats App policy

#### Source

[conversations/lib/types/messageStatusBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageStatusBody.ts#L3)

***

### MessageTemplateBody

```ts
type MessageTemplateBody: object;
```

#### Type declaration

##### messageType

```ts
messageType: EventMessageType.TEMPLATE;
```

Message type

##### template

```ts
template: object;
```

Message template

##### template.name

```ts
name: string;
```

Template name

##### template.parameters

```ts
parameters: unknown[];
```

Template parameters

##### template.whatsapp

```ts
whatsapp: object;
```

Whatsapp settings

##### template.whatsapp.locale

```ts
locale: string;
```

Template locale

##### template.whatsapp.policy

```ts
policy: string;
```

Template policy

#### Source

[conversations/lib/types/messageTemplateBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageTemplateBody.ts#L3)

***

### MessageTextBody

```ts
type MessageTextBody: object;
```

#### Type declaration

##### messageType

```ts
messageType: EventMessageType.TEXT;
```

Message type

##### text

```ts
text: string;
```

Message text

#### Source

[conversations/lib/types/messageTextBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageTextBody.ts#L3)

***

### MessageVCardBody

```ts
type MessageVCardBody: object;
```

#### Type declaration

##### image

```ts
image: object;
```

##### image.url

```ts
url: string;
```

Image URL

##### messageType

```ts
messageType: EventMessageType.VCARD;
```

Message type

##### vcard

```ts
vcard: object;
```

Message vcard

##### vcard.url

```ts
url: string;
```

Vcard url

#### Source

[conversations/lib/types/messageVCardBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageVCardBody.ts#L3)

***

### MessageVideoBody

```ts
type MessageVideoBody: object;
```

#### Type declaration

##### messageType

```ts
messageType: EventMessageType.VIDEO;
```

Message type

##### video

```ts
video: object;
```

Message video

##### video.url

```ts
url: string;
```

Video URL

#### Source

[conversations/lib/types/messageVideoBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/messageVideoBody.ts#L3)

***

### PhoneNumberChannel

```ts
type PhoneNumberChannel: object;
```

Type representing a phone number channel.

#### Type declaration

##### number

```ts
number: string;
```

The phone number.

##### type

```ts
type: ChannelType.PHONE;
```

The type of channel (phone).

#### Source

[conversations/lib/types/phoneNumberChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/phoneNumberChannel.ts#L6)

***

### Session

```ts
type Session: object;
```

#### Type declaration

##### apiKey

```ts
apiKey: string;
```

The API Key for the session.

##### id

```ts
id: string;
```

The ID of the session.

##### properties

```ts
properties: object;
```

Session properties

##### properties.ttl

```ts
ttl: number;
```

Time to live in seconds.

##### user

```ts
user: SessionUser;
```

User for the session

#### Source

[conversations/lib/types/session.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/session.ts#L13)

***

### SessionPage

```ts
type SessionPage: object;
```

#### Type declaration

##### links?

```ts
optional links: Record<string, APILink>;
```

HAL links for the page.

##### pageSize

```ts
pageSize: number;
```

The number of items in the page.

##### sessions

```ts
sessions: Session[];
```

Sessions in the page.

#### Source

[conversations/lib/types/sessionPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/sessionPage.ts#L4)

***

### SessionPageResponse

```ts
type SessionPageResponse: object & APILinks;
```

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

HAL Page response

##### \_embedded.sessions

```ts
sessions: SessionResponse[];
```

The sessions in the page.

##### page\_size

```ts
page_size: number;
```

Number of members in the page.

#### Source

[conversations/lib/types/responses/sessionPageResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/sessionPageResponse.ts#L4)

***

### SessionResponse

```ts
type SessionResponse: object & Omit<Session, "user">;
```

A session as its returned from the API

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

##### \_embedded.api\_key

```ts
api_key: string;
```

API Key for the session.

##### \_embedded.user

```ts
user: SessionUser;
```

The matching user for this member.

#### Source

[conversations/lib/types/responses/sessionResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/responses/sessionResponse.ts#L6)

***

### SessionUser

```ts
type SessionUser: object;
```

#### Type declaration

##### id

```ts
id: string;
```

The ID of the user.

##### name

```ts
name: string;
```

The name of the user.

#### Source

[conversations/lib/types/session.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/session.ts#L1)

***

### SipChannel

```ts
type SipChannel: object;
```

Type representing a SIP channel.

#### Type declaration

##### password

```ts
password: string;
```

The SIP password.

##### type

```ts
type: ChannelType.SIP;
```

The type of channel (SIP).

##### uri

```ts
uri: string;
```

The SIP URI.

##### username

```ts
username: string;
```

The SIP username.

#### Source

[conversations/lib/types/sipChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/sipChannel.ts#L6)

***

### UpdateMemberParameters

```ts
type UpdateMemberParameters: object;
```

Parameters for updating a member.

#### Type declaration

##### from

```ts
from: string;
```

Member ID of who is making the update.

##### reason?

```ts
optional reason: object;
```

The reason for the update.

##### reason.code

```ts
code: string;
```

The reason code.

##### reason.text

```ts
text: string;
```

The reason text.

##### state

```ts
state: MemberState.LEFT | MemberState.JOINED;
```

The new state to public set

Setting to `MemberState.LEFT` will remove the member from the `reason` is
required when setting to `MemberState.JOINED`

#### Source

[conversations/lib/types/parameters/updateMemberParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/parameters/updateMemberParameters.ts#L6)

***

### VbcChannel

```ts
type VbcChannel: object;
```

Type representing a VBC (Voice Business Cloud) channel.

#### Type declaration

##### extension

```ts
extension: string;
```

The VBC extension.

##### type

```ts
type: ChannelType.VBC;
```

The type of channel (VBC).

#### Source

[conversations/lib/types/vbcChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/vbcChannel.ts#L6)

***

### WebSocketChannel

```ts
type WebSocketChannel: object;
```

Type representing a WebSocket channel.

#### Type declaration

##### contentType

```ts
contentType: string;
```

The content type for WebSocket.

##### type

```ts
type: ChannelType;
```

The type of channel (WebSocket).

##### uri

```ts
uri: string;
```

The WebSocket URI.

#### Source

[conversations/lib/types/websocketChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/463b98a441d729388599fb5e8a3daf828fb9cc30/packages/conversations/lib/types/websocketChannel.ts#L6)
