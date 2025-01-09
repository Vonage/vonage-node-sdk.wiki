[**Vonage Conversations**](index.md)

***

[Documentation](./HOME) / Vonage Conversations

# Vonage Conversations

## Enumerations

### ChannelType

Defined in: [conversations/lib/enums/channelType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/channelType.ts#L4)

Enum representing the type of communication channel.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="app"></a> `APP` | `"app"` | Represents an app channel. | [conversations/lib/enums/channelType.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/channelType.ts#L18) |
| <a id="phone"></a> `PHONE` | `"phone"` | Represents a phone channel. | [conversations/lib/enums/channelType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/channelType.ts#L8) |
| <a id="sip"></a> `SIP` | `"sip"` | Represents a SIP channel. | [conversations/lib/enums/channelType.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/channelType.ts#L13) |
| <a id="vbc"></a> `VBC` | `"vbc"` | Represents a VBC (Voice Business Cloud) channel. | [conversations/lib/enums/channelType.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/channelType.ts#L28) |
| <a id="websocket"></a> `WEBSOCKET` | `"websocket"` | Represents a WebSocket channel. | [conversations/lib/enums/channelType.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/channelType.ts#L23) |

***

### ConversationState

Defined in: [conversations/lib/enums/conversationState.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/conversationState.ts#L4)

Conversation state

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="active"></a> `ACTIVE` | `"ACTIVE"` | Conversation is still active | [conversations/lib/enums/conversationState.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/conversationState.ts#L8) |
| <a id="deleted"></a> `DELETED` | `"DELETED"` | Conversation is deleted | [conversations/lib/enums/conversationState.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/conversationState.ts#L18) |
| <a id="inactive"></a> `INACTIVE` | `"INACTIVE"` | Conversation is inactive | [conversations/lib/enums/conversationState.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/conversationState.ts#L13) |

***

### EventMessageType

Defined in: [conversations/lib/enums/eventMessageType.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L1)

#### Enumeration Members

| Enumeration Member | Value | Defined in |
| ------ | ------ | ------ |
| <a id="audio"></a> `AUDIO` | `"audio"` | [conversations/lib/enums/eventMessageType.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L4) |
| <a id="custom"></a> `CUSTOM` | `"custom"` | [conversations/lib/enums/eventMessageType.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L8) |
| <a id="file"></a> `FILE` | `"file"` | [conversations/lib/enums/eventMessageType.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L6) |
| <a id="image"></a> `IMAGE` | `"image"` | [conversations/lib/enums/eventMessageType.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L3) |
| <a id="location"></a> `LOCATION` | `"location"` | [conversations/lib/enums/eventMessageType.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L10) |
| <a id="random"></a> `RANDOM` | `"random"` | [conversations/lib/enums/eventMessageType.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L11) |
| <a id="template"></a> `TEMPLATE` | `"template"` | [conversations/lib/enums/eventMessageType.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L7) |
| <a id="text"></a> `TEXT` | `"text"` | [conversations/lib/enums/eventMessageType.ts:2](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L2) |
| <a id="vcard"></a> `VCARD` | `"vcard"` | [conversations/lib/enums/eventMessageType.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L9) |
| <a id="video"></a> `VIDEO` | `"video"` | [conversations/lib/enums/eventMessageType.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventMessageType.ts#L5) |

***

### EventType

Defined in: [conversations/lib/enums/eventsTypes.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L4)

Enum representing various types of events and their descriptions.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="audio_dtmf"></a> `AUDIO_DTMF` | `"audio:dtmf"` | Audio: Play DTMF audio | [conversations/lib/enums/eventsTypes.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L28) |
| <a id="audio_ear_muff_off"></a> `AUDIO_EAR_MUFF_OFF` | `"audio:earmuff:off"` | Audio: Earmuff audio | [conversations/lib/enums/eventsTypes.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L58) |
| <a id="audio_ear_muff_on"></a> `AUDIO_EAR_MUFF_ON` | `"audio:earmuff:on"` | Audio: Earmuff audio | [conversations/lib/enums/eventsTypes.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L53) |
| <a id="audio_mute_off"></a> `AUDIO_MUTE_OFF` | `"audio:mute:off"` | Audio: Unmute audio | [conversations/lib/enums/eventsTypes.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L48) |
| <a id="audio_mute_on"></a> `AUDIO_MUTE_ON` | `"audio:mute:on"` | Audio: Mute audio | [conversations/lib/enums/eventsTypes.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L43) |
| <a id="audio_play"></a> `AUDIO_PLAY` | `"audio:play"` | Audio: Play audio | [conversations/lib/enums/eventsTypes.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L8) |
| <a id="audio_play_stop"></a> `AUDIO_PLAY_STOP` | `"audio:play:stop"` | Audio: Stop currently playing audio | [conversations/lib/enums/eventsTypes.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L13) |
| <a id="audio_record"></a> `AUDIO_RECORD` | `"audio:record"` | Audio: Record the audio in the conversation | [conversations/lib/enums/eventsTypes.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L33) |
| <a id="audio_record_stop"></a> `AUDIO_RECORD_STOP` | `"audio:record:stop"` | Audio: Stop current recording of audio | [conversations/lib/enums/eventsTypes.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L38) |
| <a id="audio_say"></a> `AUDIO_SAY` | `"audio:say"` | Audio: Use TTS to speak the given text | [conversations/lib/enums/eventsTypes.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L18) |
| <a id="audio_say_stop"></a> `AUDIO_SAY_STOP` | `"audio:say:stop"` | Audio: Stop currently playing TTS | [conversations/lib/enums/eventsTypes.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L23) |
| <a id="audio_speaking_off"></a> `AUDIO_SPEAKING_OFF` | `"audio:speaking:off"` | Audio: Speaking on | [conversations/lib/enums/eventsTypes.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L68) |
| <a id="audio_speaking_on"></a> `AUDIO_SPEAKING_ON` | `"audio:speaking:on"` | Audio: Speaking on | [conversations/lib/enums/eventsTypes.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L63) |
| <a id="custom-1"></a> `CUSTOM` | `"custom"` | Custom: Custom event | [conversations/lib/enums/eventsTypes.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L73) |
| <a id="ephemeral"></a> `EPHEMERAL` | `"ephemeral"` | Ephemeral: Ephemeral | [conversations/lib/enums/eventsTypes.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L78) |
| <a id="message"></a> `MESSAGE` | `"message"` | Message: Message (Text, Image, Audio, Video, File, Template, Custom, VCard, Location, Random) | [conversations/lib/enums/eventsTypes.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L83) |
| <a id="message_delivered"></a> `MESSAGE_DELIVERED` | `"message:delivered"` | Message: Message delivered | [conversations/lib/enums/eventsTypes.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L108) |
| <a id="message_rejected"></a> `MESSAGE_REJECTED` | `"message:rejected"` | Message: Message rejected | [conversations/lib/enums/eventsTypes.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L93) |
| <a id="message_seen"></a> `MESSAGE_SEEN` | `"message:seen"` | Message: Message seen | [conversations/lib/enums/eventsTypes.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L103) |
| <a id="message_submitted"></a> `MESSAGE_SUBMITTED` | `"message:submitted"` | Message: Message submitted | [conversations/lib/enums/eventsTypes.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L88) |
| <a id="message_undeliverable"></a> `MESSAGE_UNDELIVERABLE` | `"message:undeliverable"` | Message: Message undeliverable | [conversations/lib/enums/eventsTypes.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/eventsTypes.ts#L98) |

***

### LegStatus

Defined in: [conversations/lib/enums/legStatus.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/legStatus.ts#L4)

The status of a leg

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="answered"></a> `ANSWERED` | `"answered"` | The leg is answered | [conversations/lib/enums/legStatus.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/legStatus.ts#L18) |
| <a id="ringing"></a> `RINGING` | `"ringing"` | The leg is ringing | [conversations/lib/enums/legStatus.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/legStatus.ts#L13) |
| <a id="started"></a> `STARTED` | `"started"` | The leg is started | [conversations/lib/enums/legStatus.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/legStatus.ts#L8) |

***

### MemberState

Defined in: [conversations/lib/enums/memberState.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/memberState.ts#L4)

Enum representing the state of a member.

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="invited"></a> `INVITED` | `"INVITED"` | The member has been invited to join the conversation. | [conversations/lib/enums/memberState.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/memberState.ts#L8) |
| <a id="joined"></a> `JOINED` | `"JOINED"` | The member has joined the conversation. | [conversations/lib/enums/memberState.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/memberState.ts#L13) |
| <a id="left"></a> `LEFT` | `"LEFT"` | The member has left the conversation. | [conversations/lib/enums/memberState.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/memberState.ts#L18) |
| <a id="unknown"></a> `UNKNOWN` | `"UNKNOWN"` | The state of the member is unknown or undefined. | [conversations/lib/enums/memberState.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/memberState.ts#L23) |

***

### ReasonCode

Defined in: [conversations/lib/enums/reasonMessages.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L4)

Enum representing various reasons

#### Enumeration Members

| Enumeration Member | Value | Description | Defined in |
| ------ | ------ | ------ | ------ |
| <a id="address_incomplete"></a> `ADDRESS_INCOMPLETE` | `"address_incomplete"` | Address incomplete. | [conversations/lib/enums/reasonMessages.ts:83](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L83) |
| <a id="bad_extension"></a> `BAD_EXTENSION` | `"bad_extension"` | Bad extension. | [conversations/lib/enums/reasonMessages.ts:48](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L48) |
| <a id="bad_gateway"></a> `BAD_GATEWAY` | `"bad_gateway"` | Bad gateway. | [conversations/lib/enums/reasonMessages.ts:78](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L78) |
| <a id="banned_call_ended"></a> `BANNED_CALL_ENDED` | `"banned_call_ended"` | Call ended due to being banned. | [conversations/lib/enums/reasonMessages.ts:118](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L118) |
| <a id="busy"></a> `BUSY` | `"busy"` | The recipient is currently busy. | [conversations/lib/enums/reasonMessages.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L13) |
| <a id="busy_here"></a> `BUSY_HERE` | `"busy_here"` | Recipient is busy here. | [conversations/lib/enums/reasonMessages.ts:53](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L53) |
| <a id="cancelled"></a> `CANCELLED` | `"cancelled"` | The request was cancelled. | [conversations/lib/enums/reasonMessages.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L23) |
| <a id="failed"></a> `FAILED` | `"failed"` | General failure. | [conversations/lib/enums/reasonMessages.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L8) |
| <a id="flow_failed"></a> `FLOW_FAILED` | `"flow_failed"` | Flow execution failed. | [conversations/lib/enums/reasonMessages.ts:123](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L123) |
| <a id="forbidden"></a> `FORBIDDEN` | `"forbidden"` | Forbidden access. | [conversations/lib/enums/reasonMessages.ts:68](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L68) |
| <a id="gone"></a> `GONE` | `"gone"` | Resource has gone away. | [conversations/lib/enums/reasonMessages.ts:73](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L73) |
| <a id="not_found"></a> `NOT_FOUND` | `"not_found"` | Resource not found. | [conversations/lib/enums/reasonMessages.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L38) |
| <a id="not_implemented"></a> `NOT_IMPLEMENTED` | `"not_implemented"` | Not implemented. | [conversations/lib/enums/reasonMessages.ts:93](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L93) |
| <a id="ok"></a> `OK` | `"ok"` | Operation was successful. | [conversations/lib/enums/reasonMessages.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L33) |
| <a id="payment_required"></a> `PAYMENT_REQUIRED` | `"payment_required"` | Payment is required. | [conversations/lib/enums/reasonMessages.ts:113](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L113) |
| <a id="rejected"></a> `REJECTED` | `"rejected"` | The request was rejected. | [conversations/lib/enums/reasonMessages.ts:28](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L28) |
| <a id="request_terminated"></a> `REQUEST_TERMINATED` | `"request_terminated"` | Request terminated. | [conversations/lib/enums/reasonMessages.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L43) |
| <a id="request_timeout"></a> `REQUEST_TIMEOUT` | `"request_timeout"` | Request timeout. | [conversations/lib/enums/reasonMessages.ts:58](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L58) |
| <a id="server_internal_error"></a> `SERVER_INTERNAL_ERROR` | `"server_internal_error"` | Internal server error. | [conversations/lib/enums/reasonMessages.ts:88](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L88) |
| <a id="server_timeout"></a> `SERVER_TIMEOUT` | `"server_timeout"` | Server timeout. | [conversations/lib/enums/reasonMessages.ts:98](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L98) |
| <a id="service_unavailable"></a> `SERVICE_UNAVAILABLE` | `"service_unavailable"` | Service is unavailable. | [conversations/lib/enums/reasonMessages.ts:108](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L108) |
| <a id="temporarily_unavailable"></a> `TEMPORARILY_UNAVAILABLE` | `"temporarily_unavailable"` | Temporarily unavailable. | [conversations/lib/enums/reasonMessages.ts:63](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L63) |
| <a id="timeout"></a> `TIMEOUT` | `"timeout"` | Operation timed out. | [conversations/lib/enums/reasonMessages.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L18) |
| <a id="version_not_supported"></a> `VERSION_NOT_SUPPORTED` | `"version_not_supported"` | Version not supported. | [conversations/lib/enums/reasonMessages.ts:103](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/enums/reasonMessages.ts#L103) |

## Classes

### Conversations

Defined in: [conversations/lib/conversations.ts:173](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L173)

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

- [`Client`](./Vonage%20Server%20Client#client)

#### Constructors

##### new Conversations()

```ts
new Conversations(credentials, options?): Conversations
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

[`Conversations`](./Vonage-Conversations.md)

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
authType: AuthenticationType = AuthenticationType.JWT;
```

Defined in: [conversations/lib/conversations.ts:174](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L174)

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

##### createConversation()

```ts
createConversation(conversation): Promise<Conversation>
```

Defined in: [conversations/lib/conversations.ts:273](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L273)

Creates a new conversation with the provided details.

###### Parameters

###### conversation

[`Conversation`](./Vonage-Conversations.md)

The conversation details to be created.

###### Returns

`Promise`\<[`Conversation`](./Vonage-Conversations.md)\>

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

##### createEvent()

```ts
createEvent(conversationId, event): Promise<Event>
```

Defined in: [conversations/lib/conversations.ts:806](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L806)

Creates a new event with the provided details.

###### Parameters

###### conversationId

`string`

The conversation id to create the event in.

###### event

[`Event`](./Vonage-Conversations.md)

The event details to be created.

###### Returns

`Promise`\<[`Event`](./Vonage-Conversations.md)\>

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

##### createMember()

```ts
createMember(conversationId, member): Promise<Member>
```

Defined in: [conversations/lib/conversations.ts:577](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L577)

Creates a new member with the provided details.

###### Parameters

###### conversationId

`string`

The conversation id to create the member in.

###### member

[`Member`](./Vonage-Conversations.md)

The member details to be created.

###### Returns

`Promise`\<[`Member`](./Vonage-Conversations.md)\>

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

##### deleteConversation()

```ts
deleteConversation(conversationId): Promise<void>
```

Defined in: [conversations/lib/conversations.ts:354](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L354)

Deletes an conversation by its unique identifier.

###### Parameters

###### conversationId

`string`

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

##### deleteEvent()

```ts
deleteEvent(conversationId, eventId): Promise<void>
```

Defined in: [conversations/lib/conversations.ts:839](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L839)

Deletes an event by its unique identifier.

###### Parameters

###### conversationId

`string`

The conversation id to delete the event from.

###### eventId

`string`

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

##### getConfig()

```ts
getConfig(): ConfigParams
```

Defined in: server-client/dist/lib/client.d.ts:36

###### Returns

[`ConfigParams`](./Vonage%20Server%20Client#configparams)

###### Inherited from

[`Client`](./Vonage%20Server%20Client/globals.md#client).[`getConfig`](../Vonage%20Server%20Client#getconfig)

##### getConversation()

```ts
getConversation(conversationId): Promise<Conversation>
```

Defined in: [conversations/lib/conversations.ts:300](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L300)

Retrieves an conversation by its unique identifier.

###### Parameters

###### conversationId

`string`

The unique identifier of the conversation to retrieve.

###### Returns

`Promise`\<[`Conversation`](./Vonage-Conversations.md)\>

- A promise resolving to the retrieved conversation.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getConversation](https://developer.vonage.com/en/api/conversation#getConversation)

###### Example

Retrieve an conversation

```ts
const conversation = await conversationClient.getConversation(conversation_ID);
console.log(conversation.name);
```

##### getConversationPage()

```ts
getConversationPage(filter): Promise<ConversationPage>
```

Defined in: [conversations/lib/conversations.ts:230](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L230)

Retrieves a page of conversations based on filter parameters.

###### Parameters

###### filter

[`ListConversationsParameters`](./Vonage-Conversations.md)

The filter parameters for pagination.

###### Returns

`Promise`\<[`ConversationPage`](./Vonage-Conversations.md)\>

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

##### getEvent()

```ts
getEvent(conversationId, eventId): Promise<Event>
```

Defined in: [conversations/lib/conversations.ts:775](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L775)

Retrieves an event by its unique identifier.

###### Parameters

###### conversationId

`string`

The conversation id to retrieve the event from.

###### eventId

`string`

The unique identifier of the event to retrieve.

###### Returns

`Promise`\<[`Event`](./Vonage-Conversations.md)\>

- A promise resolving to the retrieved event.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getEvent](https://developer.vonage.com/en/api/conversation#getEvent)

###### Example

Retrieve an event

```ts
const event = await eventClient.getEvent(CONVERSATION_ID, event_ID);
console.log(event.name);
```

##### getEventPage()

```ts
getEventPage(conversationId, filter): Promise<EventPage>
```

Defined in: [conversations/lib/conversations.ts:737](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L737)

Retrieves a page of events based on filter parameters.

###### Parameters

###### conversationId

`string`

The conversation id to retrieve events from.

###### filter

[`ListEventParameters`](./Vonage-Conversations.md)

The filter parameters for pagination.

###### Returns

`Promise`\<[`EventPage`](./Vonage-Conversations.md)\>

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

##### getMe()

```ts
getMe(conversationId): Promise<Member>
```

Defined in: [conversations/lib/conversations.ts:633](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L633)

This retrieves the member associated with the sub claim on the JWT

###### Parameters

###### conversationId

`string`

The conversation id to retrieve the member from.

###### Returns

`Promise`\<[`Member`](./Vonage-Conversations.md)\>

- A promise resolving to the retrieved member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getMe](https://developer.vonage.com/en/api/conversation#getMe)

###### Example

Retrieve an member

```ts
const member = await memberClient.getMe(CONVERSATION_ID);
console.log(member.name);
```

##### getMember()

```ts
getMember(conversationId, memberId): Promise<Member>
```

Defined in: [conversations/lib/conversations.ts:606](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L606)

Retrieves an member by its unique identifier.

###### Parameters

###### conversationId

`string`

The conversation id to retrieve the member from.

###### memberId

`string`

The unique identifier of the member to retrieve.

###### Returns

`Promise`\<[`Member`](./Vonage-Conversations.md)\>

- A promise resolving to the retrieved member.

###### See

API Specification [https://developer.vonage.com/en/api/conversation#getMember](https://developer.vonage.com/en/api/conversation#getMember)

###### Example

Retrieve an member

```ts
const member = await memberClient.getMember(CONVERSATION_ID, MEMBER_ID);
console.log(member.name);
```

##### getMemberPage()

```ts
getMemberPage(conversationId, filter): Promise<MemberPage>
```

Defined in: [conversations/lib/conversations.ts:536](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L536)

Retrieves a page of members in a conversation based on filter parameters.

###### Parameters

###### conversationId

`string`

The conversation id to retrieve members from.

###### filter

[`ListMemberParameters`](./Vonage-Conversations.md) = `{}`

The filter parameters for pagination.

###### Returns

`Promise`\<[`MemberPage`](./Vonage-Conversations.md)\>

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

##### getUserSessionsPage()

```ts
getUserSessionsPage(userId, filter): Promise<SessionPage>
```

Defined in: [conversations/lib/conversations.ts:457](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L457)

Retrieves a page of sessions based on filter parameters.

###### Parameters

###### userId

`string`

The user id to retrieve sessions from.

###### filter

[`ListSessionParameters`](./Vonage-Conversations.md)

The filter parameters for pagination.

###### Returns

`Promise`\<[`SessionPage`](./Vonage-Conversations.md)\>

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

##### listAllConversations()

```ts
listAllConversations(params?): AsyncGenerator<Conversation, void & Conversation, undefined>
```

Defined in: [conversations/lib/conversations.ts:192](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L192)

Retrieves all conversations, iterating over paginated results.

###### Parameters

###### params?

[`ListConversationsParameters`](./Vonage-Conversations.md) = `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Conversation`](./Vonage-Conversations.md), `undefined`\>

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

##### listAllEvents()

```ts
listAllEvents(conversationId, params?): AsyncGenerator<Event, void & Event, undefined>
```

Defined in: [conversations/lib/conversations.ts:697](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L697)

Retrieves all events, iterating over paginated results.

###### Parameters

###### conversationId

`string`

The conversation id to retrieve events from.

###### params?

[`ListEventParameters`](./Vonage-Conversations.md) = `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Event`](./Vonage-Conversations.md), `undefined`\>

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

##### listAllMembers()

```ts
listAllMembers(conversationId, params?): AsyncGenerator<Member, void & Member, undefined>
```

Defined in: [conversations/lib/conversations.ts:493](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L493)

Retrieves all members, iterating over paginated results.

###### Parameters

###### conversationId

`string`

The conversation id to retrieve members from.

###### params?

[`ListMemberParameters`](./Vonage-Conversations.md) = `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Member`](./Vonage-Conversations.md), `undefined`\>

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

##### listAllUserConversations()

```ts
listAllUserConversations(userId, params?): AsyncGenerator<Conversation, void & Conversation, undefined>
```

Defined in: [conversations/lib/conversations.ts:377](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L377)

Retrieves all conversations, for a user

###### Parameters

###### userId

`string`

The user id to retrieve conversations from.

###### params?

[`ListConversationsParameters`](./Vonage-Conversations.md) = `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Conversation`](./Vonage-Conversations.md), `undefined`\>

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

##### listAllUserSessions()

```ts
listAllUserSessions(userId, params?): AsyncGenerator<Session, void & Session, undefined>
```

Defined in: [conversations/lib/conversations.ts:414](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L414)

Retrieves all session, for a user

###### Parameters

###### userId

`string`

The user id to retrieve sessions from.

###### params?

[`ListSessionParameters`](./Vonage-Conversations.md) = `{}`

Optional filter parameters.

###### Returns

`AsyncGenerator`\<[`Session`](./Vonage-Conversations.md), `undefined`\>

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

##### updateConversation()

```ts
updateConversation(conversation): Promise<Conversation>
```

Defined in: [conversations/lib/conversations.ts:329](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L329)

Updates an existing conversation with the provided details.

###### Parameters

###### conversation

[`Conversation`](./Vonage-Conversations.md)

The conversation details to be updated.

###### Returns

`Promise`\<[`Conversation`](./Vonage-Conversations.md)\>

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

##### updateMember()

```ts
updateMember(
   conversationId, 
   memberId, 
params): Promise<Member>
```

Defined in: [conversations/lib/conversations.ts:667](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/conversations.ts#L667)

Updates an existing member with the provided details.

Setting the state to left will result in the member leaving the conversation.

###### Parameters

###### conversationId

`string`

The conversation id to update the member in.

###### memberId

`string`

The member details to be updated.

###### params

[`UpdateMemberParameters`](./Vonage-Conversations.md)

The update parameters.

###### Returns

`Promise`\<[`Member`](./Vonage-Conversations.md)\>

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

## Type Aliases

### AnyChannel

```ts
type AnyChannel = 
  | PhoneNumberChannel
  | SipChannel
  | AppChannel
  | WebSocketChannel
  | VbcChannel;
```

Defined in: [conversations/lib/types/anyChannel.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/anyChannel.ts#L7)

***

### AnyMessageBody

```ts
type AnyMessageBody = 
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

Defined in: [conversations/lib/types/anyMessageBody.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/anyMessageBody.ts#L29)

***

### AnyMessageBodyResponse

```ts
type AnyMessageBodyResponse = { [P in keyof AnyMessageBody as SnakeToCamelCase<P>]: AnyMessageBody[P] };
```

Defined in: [conversations/lib/types/responses/eventResponse.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/eventResponse.ts#L14)

***

### AppChannel

```ts
type AppChannel = object;
```

Defined in: [conversations/lib/types/appChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/appChannel.ts#L6)

Type representing an app channel.

#### Type declaration

##### type

```ts
type: APP;
```

The type of channel (app).

##### user

```ts
user: string;
```

The app user.

***

### ASRResult

```ts
type ASRResult = object;
```

Defined in: [conversations/lib/types/messageASRBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageASRBody.ts#L3)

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

***

### AudioSettings

```ts
type AudioSettings = object;
```

Defined in: [conversations/lib/types/audioSettings.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/audioSettings.ts#L4)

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

***

### AudioSettingsRequest

```ts
type AudioSettingsRequest = object;
```

Defined in: [conversations/lib/types/requests/createMemberRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/requests/createMemberRequest.ts#L4)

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

***

### AudioSettingsResponse

```ts
type AudioSettingsResponse = object;
```

Defined in: [conversations/lib/types/responses/memberResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/memberResponse.ts#L6)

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

***

### Conversation

```ts
type Conversation = object;
```

Defined in: [conversations/lib/types/conversation.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/conversation.ts#L8)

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
readonly optional id: string;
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

###### properties.customData

```ts
properties.customData: Record<string, unknown>;
```

Custom key-value pairs to be included with the conversation.

###### properties.customSortKey

```ts
properties.customSortKey: string;
```

The conversation's custom sort key.

###### properties.ttl?

```ts
optional properties.ttl: number;
```

The conversation's time to leave.

After how many seconds the conversation is deleted.

###### properties.type

```ts
properties.type: string;
```

The conversation's type.

##### sequenceNumber?

```ts
readonly optional sequenceNumber: number;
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
readonly optional status: ConversationState;
```

The conversation's status.

##### timestamp?

```ts
readonly optional timestamp: object;
```

Timestamps for when the conversation was created, updated, and destroyed.

###### timestamp.created?

```ts
readonly optional timestamp.created: string;
```

The time the conversation was created.

###### timestamp.destroyed?

```ts
readonly optional timestamp.destroyed: string;
```

The time the conversation was destroyed (if applicable).

###### timestamp.updated?

```ts
readonly optional timestamp.updated: string;
```

The time the conversation was last updated.

***

### ConversationCallback

```ts
type ConversationCallback = object;
```

Defined in: [conversations/lib/types/conversationCallback.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/conversationCallback.ts#L5)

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

###### params.applicationId?

```ts
optional params.applicationId: string;
```

The application ID for the callback.

###### params.nccoUrl?

```ts
optional params.nccoUrl: string;
```

The NCCO URL for the callback.

##### url?

```ts
optional url: string;
```

The callback URL.

***

### ConversationCallbackRequest

```ts
type ConversationCallbackRequest = object;
```

Defined in: [conversations/lib/types/requests/conversationCallbackRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/requests/conversationCallbackRequest.ts#L4)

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

###### params.applicationId?

```ts
optional params.applicationId: string;
```

The application ID for the callback.

###### params.ncco\_url?

```ts
optional params.ncco_url: string;
```

The NCCO URL for the callback.

##### url?

```ts
optional url: string;
```

The callback URL.

***

### ConversationPage

```ts
type ConversationPage = object;
```

Defined in: [conversations/lib/types/conversationPage.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/conversationPage.ts#L7)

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

***

### ConversationPageResponse

```ts
type ConversationPageResponse = object & APILinks;
```

Defined in: [conversations/lib/types/responses/conversationPageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/conversationPageResponse.ts#L7)

Represents the response for listing conversations retrieved from the API.

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

Embedded data containing a list of conversations.

###### \_embedded.conversations

```ts
_embedded.conversations: ConversationResponse[];
```

##### page\_size

```ts
page_size: number;
```

The number of records returned in this response.

***

### ConversationResponse

```ts
type ConversationResponse = object & Omit<Conversation, "sequenceNumber" | "displayName" | "imageUrl" | "properties"> & APILinks;
```

Defined in: [conversations/lib/types/responses/conversationResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/conversationResponse.ts#L7)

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

###### properties.custom\_data

```ts
properties.custom_data: Record<string, unknown>;
```

Custom key-value pairs to be included with the conversation.

###### properties.custom\_sort\_key

```ts
properties.custom_sort_key: string;
```

The conversation's custom sort key.

###### properties.ttl?

```ts
optional properties.ttl: number;
```

The conversation's time to leave.

After how many seconds the conversation is deleted.

###### properties.type

```ts
properties.type: string;
```

The conversation's type.

##### sequence\_number

```ts
sequence_number: number;
```

The last Event ID in this conversation. This ID can be used to retrieve a specific event.

***

### CreateConversationRequest

```ts
type CreateConversationRequest = object;
```

Defined in: [conversations/lib/types/requests/createConversationRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/requests/createConversationRequest.ts#L11)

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

###### properties.custom\_data?

```ts
optional properties.custom_data: Record<string, unknown>;
```

Custom data as key-value pairs (optional).

###### properties.custom\_sort\_key?

```ts
optional properties.custom_sort_key: string;
```

Custom sort key (optional).

###### properties.ttl?

```ts
optional properties.ttl: number;
```

Time to leave in seconds for an empty conversation (optional).

###### properties.type?

```ts
optional properties.type: string;
```

Custom conversation type (optional).

***

### CreateEventRequest

```ts
type CreateEventRequest = object & Pick<Event, "type" | "from">;
```

Defined in: [conversations/lib/types/requests/createEventRequest.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/requests/createEventRequest.ts#L4)

#### Type declaration

##### body

```ts
body: AnyMessageBodyResponse;
```

***

### CreateMemberRequest

```ts
type CreateMemberRequest = object;
```

Defined in: [conversations/lib/types/requests/createMemberRequest.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/requests/createMemberRequest.ts#L29)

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

###### media.audio

```ts
media.audio: boolean;
```

Indicates whether the member has audio.

###### media.audio\_settings

```ts
media.audio_settings: AudioSettingsRequest;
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

###### user.id

```ts
user.id: string;
```

The user's ID.

###### user.name

```ts
user.name: string;
```

The user's name.

***

### Event

```ts
type Event = object;
```

Defined in: [conversations/lib/types/event.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/event.ts#L5)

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

###### fromMember.id

```ts
fromMember.id: string;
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

***

### EventPage

```ts
type EventPage = object;
```

Defined in: [conversations/lib/types/eventPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/eventPage.ts#L4)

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

***

### EventPageResponse

```ts
type EventPageResponse = object & APILinks;
```

Defined in: [conversations/lib/types/responses/eventPageResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/eventPageResponse.ts#L4)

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

***

### EventResponse

```ts
type EventResponse = object & Omit<Event, "fromUser" | "body" | "fromMember"> & APILinks;
```

Defined in: [conversations/lib/types/responses/eventResponse.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/eventResponse.ts#L18)

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

###### \_embedded.from\_member

```ts
_embedded.from_member: object;
```

###### \_embedded.from\_member.id

```ts
_embedded.from_member.id: string;
```

###### \_embedded.from\_user

```ts
_embedded.from_user: EventUserResponse;
```

##### body

```ts
body: AnyMessageBodyResponse;
```

***

### EventUser

```ts
type EventUser = object;
```

Defined in: [conversations/lib/types/eventUser.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/eventUser.ts#L1)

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

***

### EventUserResponse

```ts
type EventUserResponse = object & Omit<EventUser, "displayName">;
```

Defined in: [conversations/lib/types/responses/eventResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/eventResponse.ts#L10)

#### Type declaration

##### display\_name

```ts
display_name: string;
```

***

### InitiatorInvited

```ts
type InitiatorInvited = object;
```

Defined in: [conversations/lib/types/member.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/member.ts#L31)

#### Type declaration

##### invited

```ts
invited: object;
```

Details about the initiator when the member invited.

###### invited.isSystem

```ts
invited.isSystem: boolean;
```

true if the user was invited by an admin JWT

***

### InitiatorInvitedResponse

```ts
type InitiatorInvitedResponse = object;
```

Defined in: [conversations/lib/types/responses/memberResponse.ts:56](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/memberResponse.ts#L56)

Type representing the invited initiator as its returned from the API.

#### Type declaration

##### invited

```ts
invited: object;
```

Details about the initiator when the member invited.

###### invited.is\_system

```ts
invited.is_system: boolean;
```

true if the user was invited by an admin JWT

***

### InitiatorJoined

```ts
type InitiatorJoined = object;
```

Defined in: [conversations/lib/types/member.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/member.ts#L9)

Type representing the joined initiator.

#### Type declaration

##### joined

```ts
joined: object;
```

Details about the initiator when the member joined.

###### joined.isSystem

```ts
joined.isSystem: boolean;
```

true if the user was invited by an admin JWT

###### joined.memberId

```ts
joined.memberId: string;
```

The member ID of the initiator.

###### joined.userId

```ts
joined.userId: string;
```

The user ID of the initiator.

***

### InitiatorJoinedResponse

```ts
type InitiatorJoinedResponse = object;
```

Defined in: [conversations/lib/types/responses/memberResponse.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/memberResponse.ts#L31)

Type representing the joined initiator as its returned from the API.

#### Type declaration

##### joined

```ts
joined: object;
```

Details about the initiator when the member joined.

###### joined.is\_system

```ts
joined.is_system: boolean;
```

true if the user was invited by an admin JWT

###### joined.member\_id

```ts
joined.member_id: string;
```

The member ID of the initiator.

###### joined.user\_id

```ts
joined.user_id: string;
```

The user ID of the initiator.

***

### LegState

```ts
type LegState = object;
```

Defined in: [conversations/lib/types/messageLegBody.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageLegBody.ts#L5)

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

***

### ListConversationsParameters

```ts
type ListConversationsParameters = object;
```

Defined in: [conversations/lib/types/parameters/listConversationsParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/parameters/listConversationsParameters.ts#L4)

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

***

### ListEventParameters

```ts
type ListEventParameters = object;
```

Defined in: [conversations/lib/types/parameters/listEventParameters.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/parameters/listEventParameters.ts#L4)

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

***

### ListMemberParameters

```ts
type ListMemberParameters = object;
```

Defined in: [conversations/lib/types/parameters/listMemberParameters.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/parameters/listMemberParameters.ts#L1)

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

***

### ListMemberResponse

```ts
type ListMemberResponse = object & APILinks;
```

Defined in: [conversations/lib/types/responses/listMemberResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/listMemberResponse.ts#L9)

A Mmbmer as its returned from the API in the listMembers

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

###### \_embedded.user

```ts
_embedded.user: MemberUserResponse;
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

***

### ListSessionParameters

```ts
type ListSessionParameters = object;
```

Defined in: [conversations/lib/types/parameters/listSessionParameters.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/parameters/listSessionParameters.ts#L1)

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

***

### Member

```ts
type Member = object;
```

Defined in: [conversations/lib/types/member.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/member.ts#L46)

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
optional initiator: 
  | InitiatorJoined
  | InitiatorInvited;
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

###### media.audio

```ts
media.audio: boolean;
```

Indicates whether audio is active.

###### media.audioSettings

```ts
media.audioSettings: AudioSettings;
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

###### timestamp.invited

```ts
timestamp.invited: string;
```

Timestamp when the member was invited.

###### timestamp.joined

```ts
timestamp.joined: string;
```

Timestamp when the member joined.

###### timestamp.left

```ts
timestamp.left: string;
```

Timestamp when the member left.

##### user

```ts
user: UserType;
```

The user associated with the member.

###### Remarks

Either the user id or name is required.

***

### MemberPage

```ts
type MemberPage = object;
```

Defined in: [conversations/lib/types/memberPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/memberPage.ts#L4)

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

***

### MemberPageResponse

```ts
type MemberPageResponse = object & APILinks;
```

Defined in: [conversations/lib/types/responses/memberPageResponse.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/memberPageResponse.ts#L5)

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

HAL Page response

###### \_embedded.members

```ts
_embedded.members: ListMemberResponse[];
```

The members in the page.

##### page\_size

```ts
page_size: number;
```

Number of members in the page.

***

### MemberResponse

```ts
type MemberResponse = object & APILinks;
```

Defined in: [conversations/lib/types/responses/memberResponse.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/memberResponse.ts#L71)

A Mmbmer as its returned from the API

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

###### \_embedded.user

```ts
_embedded.user: MemberUserResponse;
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
initiator: 
  | InitiatorJoinedResponse
  | InitiatorInvitedResponse;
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

###### media.audio

```ts
media.audio: boolean;
```

Indicates whether audio is active.

###### media.audio\_settings

```ts
media.audio_settings: AudioSettingsResponse;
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

###### timestamp.invited

```ts
timestamp.invited: string;
```

Timestamp when the member was invited.

###### timestamp.joined

```ts
timestamp.joined: string;
```

Timestamp when the member joined.

###### timestamp.left

```ts
timestamp.left: string;
```

Timestamp when the member left.

***

### MemberUserResponse

```ts
type MemberUserResponse = object & APILinks;
```

Defined in: [conversations/lib/types/responses/memberUserResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/memberUserResponse.ts#L6)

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

***

### MessageASRBody

```ts
type MessageASRBody = object;
```

Defined in: [conversations/lib/types/messageASRBody.ts:15](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageASRBody.ts#L15)

#### Type declaration

##### asr

```ts
asr: object;
```

ASR Result

###### asr.asrId

```ts
asr.asrId: string;
```

ASR Id

###### asr.callId

```ts
asr.callId: string;
```

ASR Call Id

###### asr.endTime?

```ts
optional asr.endTime: string;
```

ASR End Time

###### Remarks

Present only when recording is done

###### asr.error

```ts
asr.error: string;
```

ASR Error

###### asr.format?

```ts
optional asr.format: string;
```

ASR Audio Format

###### Remarks

Present only when recording is done

###### asr.mediaServiceUUID?

```ts
optional asr.mediaServiceUUID: string;
```

ASR Media Service UUID

###### Remarks

Present only when recording is done

###### asr.result?

```ts
optional asr.result: ASRResult[];
```

ASR Results

###### Remarks

Present only when recording is happening

###### asr.size?

```ts
optional asr.size: number;
```

ASR File size

###### Remarks

Present only when recording is done

###### asr.startTime?

```ts
optional asr.startTime: string;
```

ASR Start Time

###### Remarks

Present only when recording is done

###### asr.timeoutReason?

```ts
optional asr.timeoutReason: string;
```

ASR Timeout Reason

###### Remarks

Present only when recording is happening

##### channel

```ts
channel: MessageChannelBody;
```

Channel Information

***

### MessageAudioBody

```ts
type MessageAudioBody = object;
```

Defined in: [conversations/lib/types/messageAudioBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageAudioBody.ts#L3)

#### Type declaration

##### audio

```ts
audio: object;
```

Message audio

###### audio.url

```ts
audio.url: string;
```

Audio URL

##### messageType

```ts
messageType: AUDIO;
```

Message type

***

### MessageChannelBody

```ts
type MessageChannelBody = object;
```

Defined in: [conversations/lib/types/messageChannelBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageChannelBody.ts#L4)

#### Type declaration

##### channel

```ts
channel: object;
```

Channel Details

###### channel.from

```ts
channel.from: AnyChannel;
```

Channel is coming from user/type

###### channel.to

```ts
channel.to: AnyChannel;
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

***

### MessageConversationBody

```ts
type MessageConversationBody = object;
```

Defined in: [conversations/lib/types/messageConversationBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageConversationBody.ts#L3)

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
readonly optional timestamp: object;
```

Timestamps for when the conversation was created, updated, and destroyed.

###### timestamp.created?

```ts
readonly optional timestamp.created: string;
```

The time the conversation was created.

###### timestamp.destroyed?

```ts
readonly optional timestamp.destroyed: string;
```

The time the conversation was destroyed (if applicable).

###### timestamp.updated?

```ts
readonly optional timestamp.updated: string;
```

The time the conversation was last updated.

***

### MessageCustomBody

```ts
type MessageCustomBody = object;
```

Defined in: [conversations/lib/types/messageCustomBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageCustomBody.ts#L4)

#### Type declaration

##### custom

```ts
custom: Record<string, number | string | boolean>;
```

Custom data for message

##### messageType

```ts
messageType: CUSTOM;
```

Message type

***

### MessageEventBody

```ts
type MessageEventBody = object;
```

Defined in: [conversations/lib/types/messageEventBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageEventBody.ts#L1)

#### Type declaration

##### eventId

```ts
eventId: string;
```

The event id.

***

### MessageFileBody

```ts
type MessageFileBody = object;
```

Defined in: [conversations/lib/types/messageFileBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageFileBody.ts#L3)

#### Type declaration

##### file

```ts
file: object;
```

###### file.url

```ts
file.url: string;
```

File URL

##### messageType

```ts
messageType: FILE;
```

Message type

***

### MessageImageBody

```ts
type MessageImageBody = object;
```

Defined in: [conversations/lib/types/messageImageBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageImageBody.ts#L3)

#### Type declaration

##### image

```ts
image: object;
```

Message image

###### image.url

```ts
image.url: string;
```

Image URL

##### messageType

```ts
messageType: IMAGE;
```

Message type

***

### MessageLegBody

```ts
type MessageLegBody = object;
```

Defined in: [conversations/lib/types/messageLegBody.ts:23](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageLegBody.ts#L23)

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

###### statusHistory.conversationId?

```ts
optional statusHistory.conversationId: string;
```

Conversation Id

###### statusHistory.knockerId?

```ts
optional statusHistory.knockerId: string;
```

Id of the knocker

###### statusHistory.memberId?

```ts
optional statusHistory.memberId: string;
```

Member Id

###### statusHistory.state

```ts
statusHistory.state: LegState;
```

Last state of the leg

###### statusHistory.status

```ts
statusHistory.status: CallStatus;
```

Call status of the leg

##### type

```ts
type: Channels;
```

Channel type of the message leg

***

### MessageLocationBody

```ts
type MessageLocationBody = object;
```

Defined in: [conversations/lib/types/messageLocationBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageLocationBody.ts#L3)

#### Type declaration

##### location

```ts
location: object;
```

###### location.address

```ts
location.address: string;
```

Address

###### location.latitude

```ts
location.latitude: string;
```

Latitude

###### location.longitude

```ts
location.longitude: string;
```

Longitude

###### location.name

```ts
location.name: string;
```

Name

##### messageType

```ts
messageType: LOCATION;
```

Message Type

***

### MessageMemberBody

```ts
type MessageMemberBody = object & Omit<Member, "status" | "id" | "conversationId"> & Omit<UpdateMemberParameters, "state" | "from">;
```

Defined in: [conversations/lib/types/messageMemberBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageMemberBody.ts#L4)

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

***

### MessagePlayDTMFBody

```ts
type MessagePlayDTMFBody = object;
```

Defined in: [conversations/lib/types/messagePlayDTMFBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messagePlayDTMFBody.ts#L3)

#### Type declaration

##### channel

```ts
channel: object;
```

Channel information.

###### channel.from

```ts
channel.from: object;
```

Channel message was sent from.

###### channel.from.from

```ts
channel.from.from: object;
```

From Channel information.

###### channel.from.from.type

```ts
channel.from.from.type: Channels;
```

Channel type.

###### channel.from.to

```ts
channel.from.to: object;
```

To Channel information.

###### channel.from.to.type

```ts
channel.from.to.type: string;
```

Channel type.

###### channel.from.to.user

```ts
channel.from.to.user: string;
```

User ID.

###### channel.from.type

```ts
channel.from.type: Channels;
```

Channel type.

###### channel.headers

```ts
channel.headers: Record<string, string>;
```

Message headers

###### channel.id

```ts
channel.id: string;
```

Mmessage Id

###### channel.to

```ts
channel.to: object;
```

Channel message was sent to.

###### channel.to.from

```ts
channel.to.from: object;
```

From Channel information.

###### channel.to.from.type

```ts
channel.to.from.type: Channels;
```

Channel type.

###### channel.to.to

```ts
channel.to.to: object;
```

To Channel information.

###### channel.to.to.type

```ts
channel.to.to.type: string;
```

Channel type.

###### channel.to.to.user

```ts
channel.to.to.user: string;
```

User ID.

###### channel.to.type

```ts
channel.to.type: Channels;
```

Channel type.

###### channel.type

```ts
channel.type: "app" | "phone" | "sip" | "websocket" | "vcp";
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

***

### MessageRandomBody

```ts
type MessageRandomBody = object;
```

Defined in: [conversations/lib/types/messageRandomBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageRandomBody.ts#L3)

#### Type declaration

##### messageType

```ts
messageType: RANDOM;
```

***

### MessageRecordBody

```ts
type MessageRecordBody = object;
```

Defined in: [conversations/lib/types/messageRecordBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageRecordBody.ts#L1)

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

###### transcription.language

```ts
transcription.language: string;
```

Transcription language

###### transcription.sentimentAnalysis

```ts
transcription.sentimentAnalysis: boolean;
```

Include sentiment analysis

##### validity

```ts
validity: number;
```

Recording URL

***

### MessageRecordIdBody

```ts
type MessageRecordIdBody = object;
```

Defined in: [conversations/lib/types/messageRecordIdBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageRecordIdBody.ts#L1)

#### Type declaration

##### recordId

```ts
recordId: string;
```

Recording ID

***

### MessageRTCAnswerBody

```ts
type MessageRTCAnswerBody = object & MessageRTCIdBody;
```

Defined in: [conversations/lib/types/messageRTCAnswerBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageRTCAnswerBody.ts#L3)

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

***

### MessageRTCIdBody

```ts
type MessageRTCIdBody = object;
```

Defined in: [conversations/lib/types/messageRTCIdBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageRTCIdBody.ts#L1)

#### Type declaration

##### rtcId

```ts
rtcId: string;
```

RTC ID

***

### MessageSayBody

```ts
type MessageSayBody = object;
```

Defined in: [conversations/lib/types/messageSayBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageSayBody.ts#L1)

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

***

### MessageSayIdBody

```ts
type MessageSayIdBody = object;
```

Defined in: [conversations/lib/types/messageSayIdBody.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageSayIdBody.ts#L1)

#### Type declaration

##### sayId

```ts
sayId: string;
```

The ID of the message.

***

### MessageSIPBody

```ts
type MessageSIPBody = object;
```

Defined in: [conversations/lib/types/messageSIPBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageSIPBody.ts#L8)

Standard SIP and RTC message body

#### Type declaration

##### channel

```ts
channel: AnyChannel;
```

Call channel

#### Remarks

This is the same body for RTC and SIP

***

### MessageSIPDirectionBody

```ts
type MessageSIPDirectionBody = object & MessageSIPBody;
```

Defined in: [conversations/lib/types/messageSIPDirectionBody.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageSIPDirectionBody.ts#L9)

Standard SIP and RTC message body with direction

#### Type declaration

##### direction

```ts
direction: CallDirection;
```

Direction of the call

#### Remarks

This is the same body for RTC and SIP

***

### MessageSIPHangupBody

```ts
type MessageSIPHangupBody = object & MessageSIPDirectionBody;
```

Defined in: [conversations/lib/types/messageSIPHangupBody.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageSIPHangupBody.ts#L8)

Standard SIP and RTC

#### Type declaration

##### bandwidth

```ts
bandwidth: object;
```

Bandwidth of the call

###### bandwidth.byteIn

```ts
bandwidth.byteIn: number;
```

Total number of bytes received

###### bandwidth.byteOut

```ts
bandwidth.byteOut: number;
```

Total number of bytes sent

##### quality

```ts
quality: object;
```

Quality of the call

###### quality.flawTotal

```ts
quality.flawTotal: number;
```

Total number of packets that had flaws

###### quality.jitterBurstRate

```ts
quality.jitterBurstRate: number;
```

Average amount of jitter burst

###### quality.jitterLossRate

```ts
quality.jitterLossRate: number;
```

Average amount of jitter loss

###### quality.jitterMaxVar

```ts
quality.jitterMaxVar: number;
```

Most amount ofjitter

###### quality.jitterMinVar

```ts
quality.jitterMinVar: number;
```

Least amount of jitter

###### quality.mosScore

```ts
quality.mosScore: number;
```

The MOS score of the call

###### quality.packetCnt

```ts
quality.packetCnt: number;
```

Total number of packets

###### quality.packetLossPerc

```ts
quality.packetLossPerc: number;
```

Total number of packets lost

###### quality.qualityPercentage

```ts
quality.qualityPercentage: number;
```

The percentage of the call that was not silence

##### reason

```ts
reason: object;
```

The reason of the call hangup

###### reason.code

```ts
reason.code: string;
```

The SIP reason Code of the call

###### reason.sipCode

```ts
reason.sipCode: string;
```

The SIP code of the call

###### reason.text

```ts
reason.text: string;
```

The reason of the call

#### Remarks

This is the same body for RTC and SIP

***

### MessageSIPMachineBody

```ts
type MessageSIPMachineBody = object & MessageSIPBody;
```

Defined in: [conversations/lib/types/messageSIPMachineBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageSIPMachineBody.ts#L3)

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

***

### MessageSIPStatusBody

```ts
type MessageSIPStatusBody = object & MessageSIPBody;
```

Defined in: [conversations/lib/types/messageSIPStatusBody.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageSIPStatusBody.ts#L9)

SIP and RTC message body with status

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

###### state.status

```ts
state.status: CallStatus;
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

#### Remarks

This is the same body for RTC and SIP

***

### MessageStatusBody

```ts
type MessageStatusBody = object;
```

Defined in: [conversations/lib/types/messageStatusBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageStatusBody.ts#L3)

#### Type declaration

##### audio?

```ts
optional audio: object;
```

###### audio.url

```ts
audio.url: string;
```

Audio URL

##### channelType?

```ts
optional channelType: "sms" | "mms" | "whatsapp" | "viber" | "messenger";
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

###### file.url

```ts
file.url: string;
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

###### image.url

```ts
image.url: string;
```

Image URL

##### location?

```ts
optional location: object;
```

###### location.address

```ts
location.address: string;
```

Location address

###### location.latitude

```ts
location.latitude: number;
```

Latitude

###### location.longitude

```ts
location.longitude: number;
```

Longitude

###### location.name

```ts
location.name: string;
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

###### template.name

```ts
template.name: string;
```

###### template.parameters

```ts
template.parameters: string[];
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

###### vcard.url

```ts
vcard.url: string;
```

VCard URL

##### video?

```ts
optional video: object;
```

###### video.url

```ts
video.url: string;
```

Video URL

##### whatsapp?

```ts
optional whatsapp: object;
```

###### whatsapp.locale

```ts
whatsapp.locale: string;
```

Whats App locale

###### whatsapp.policy

```ts
whatsapp.policy: string;
```

Whats App policy

***

### MessageTemplateBody

```ts
type MessageTemplateBody = object;
```

Defined in: [conversations/lib/types/messageTemplateBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageTemplateBody.ts#L3)

#### Type declaration

##### messageType

```ts
messageType: TEMPLATE;
```

Message type

##### template

```ts
template: object;
```

Message template

###### template.name

```ts
template.name: string;
```

Template name

###### template.parameters

```ts
template.parameters: unknown[];
```

Template parameters

###### template.whatsapp

```ts
template.whatsapp: object;
```

Whatsapp settings

###### template.whatsapp.locale

```ts
template.whatsapp.locale: string;
```

Template locale

###### template.whatsapp.policy

```ts
template.whatsapp.policy: string;
```

Template policy

***

### MessageTextBody

```ts
type MessageTextBody = object;
```

Defined in: [conversations/lib/types/messageTextBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageTextBody.ts#L3)

#### Type declaration

##### messageType

```ts
messageType: TEXT;
```

Message type

##### text

```ts
text: string;
```

Message text

***

### MessageVCardBody

```ts
type MessageVCardBody = object;
```

Defined in: [conversations/lib/types/messageVCardBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageVCardBody.ts#L3)

#### Type declaration

##### image

```ts
image: object;
```

###### image.url

```ts
image.url: string;
```

Image URL

##### messageType

```ts
messageType: VCARD;
```

Message type

##### vcard

```ts
vcard: object;
```

Message vcard

###### vcard.url

```ts
vcard.url: string;
```

Vcard url

***

### MessageVideoBody

```ts
type MessageVideoBody = object;
```

Defined in: [conversations/lib/types/messageVideoBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/messageVideoBody.ts#L3)

#### Type declaration

##### messageType

```ts
messageType: VIDEO;
```

Message type

##### video

```ts
video: object;
```

Message video

###### video.url

```ts
video.url: string;
```

Video URL

***

### PhoneNumberChannel

```ts
type PhoneNumberChannel = object;
```

Defined in: [conversations/lib/types/phoneNumberChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/phoneNumberChannel.ts#L6)

Type representing a phone number channel.

#### Type declaration

##### number

```ts
number: string;
```

The phone number.

##### type

```ts
type: PHONE;
```

The type of channel (phone).

***

### Session

```ts
type Session = object;
```

Defined in: [conversations/lib/types/session.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/session.ts#L13)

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

###### properties.ttl

```ts
properties.ttl: number;
```

Time to live in seconds.

##### user

```ts
user: SessionUser;
```

User for the session

***

### SessionPage

```ts
type SessionPage = object;
```

Defined in: [conversations/lib/types/sessionPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/sessionPage.ts#L4)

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

***

### SessionPageResponse

```ts
type SessionPageResponse = object & APILinks;
```

Defined in: [conversations/lib/types/responses/sessionPageResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/sessionPageResponse.ts#L4)

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

HAL Page response

###### \_embedded.sessions

```ts
_embedded.sessions: SessionResponse[];
```

The sessions in the page.

##### page\_size

```ts
page_size: number;
```

Number of members in the page.

***

### SessionResponse

```ts
type SessionResponse = object & Omit<Session, "user">;
```

Defined in: [conversations/lib/types/responses/sessionResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/responses/sessionResponse.ts#L6)

A session as its returned from the API

#### Type declaration

##### \_embedded

```ts
_embedded: object;
```

###### \_embedded.api\_key

```ts
_embedded.api_key: string;
```

API Key for the session.

###### \_embedded.user

```ts
_embedded.user: SessionUser;
```

The matching user for this member.

***

### SessionUser

```ts
type SessionUser = object;
```

Defined in: [conversations/lib/types/session.ts:1](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/session.ts#L1)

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

***

### SipChannel

```ts
type SipChannel = object;
```

Defined in: [conversations/lib/types/sipChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/sipChannel.ts#L6)

Type representing a SIP channel.

#### Type declaration

##### password

```ts
password: string;
```

The SIP password.

##### type

```ts
type: SIP;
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

***

### UpdateMemberParameters

```ts
type UpdateMemberParameters = object;
```

Defined in: [conversations/lib/types/parameters/updateMemberParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/parameters/updateMemberParameters.ts#L6)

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

###### reason.code

```ts
reason.code: string;
```

The reason code.

###### reason.text

```ts
reason.text: string;
```

The reason text.

##### state

```ts
state: LEFT | JOINED;
```

The new state to public set

Setting to `MemberState.LEFT` will remove the member from the `reason` is
required when setting to `MemberState.JOINED`

***

### VbcChannel

```ts
type VbcChannel = object;
```

Defined in: [conversations/lib/types/vbcChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/vbcChannel.ts#L6)

Type representing a VBC (Voice Business Cloud) channel.

#### Type declaration

##### extension

```ts
extension: string;
```

The VBC extension.

##### type

```ts
type: VBC;
```

The type of channel (VBC).

***

### WebSocketChannel

```ts
type WebSocketChannel = object;
```

Defined in: [conversations/lib/types/websocketChannel.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/ed7002a226951c0994dc9e55fc876a03888a337f/packages/conversations/lib/types/websocketChannel.ts#L6)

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
