[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / MeetingRoom

# Type alias: MeetingRoom

> **MeetingRoom**: `object`

Represents a meeting room with associated properties.

## Type declaration

### availableFeatures

> **availableFeatures**: [`AvailableFeatures`](Vonage%20Meetings.Type.AvailableFeatures.md)

Available features for the meeting room's user interface.

### callbackUrls?

> `optional` **callbackUrls**: [`RoomCallbackURLS`](Vonage%20Meetings.Type.RoomCallbackURLS.md)

Callback URLs for various room-related events.

### createdAt?

> `optional` **createdAt**: `string`

The date and time when the meeting room was created.

### displayName

> **displayName**: `string`

The display name or label for the meeting room.

### expireAfterUse?

> `optional` **expireAfterUse**: `boolean`

Indicates whether the room should expire after use (only relevant for long-term rooms).

### expiresAt?

> `optional` **expiresAt**: `string`

The date and time when the meeting room will expire.

### guestUrl?

> `optional` **guestUrl**: `string`

The URL for joining the meeting room as a guest.

### hostUrl?

> `optional` **hostUrl**: `string`

The URL for joining the meeting room as a host.

### id?

> `optional` **id**: `string`

The unique identifier for the meeting room.

### initialJoinOptions?

> `optional` **initialJoinOptions**: `object`

Options for participants when they initially join the room.

### initialJoinOptions.microphoneState?

> `optional` **microphoneState**: [`MicrophoneSate`](Vonage%20Meetings.Enumeration.MicrophoneSate.md)

The default microphone state for users in the pre-join screen of this room.

### isAvailable?

> `optional` **isAvailable**: `boolean`

Indicates whether the meeting room is available for use.

### joinApprovalLevel?

> `optional` **joinApprovalLevel**: [`JoinType`](Vonage%20Meetings.Enumeration.JoinType.md)

The level of approval needed to join the meeting in the room.

### meetingCode?

> `optional` **meetingCode**: `string`

The meeting PIN number or code.

### metadata?

> `optional` **metadata**: `string`

Additional metadata or information about the meeting room.

### recordingOptions?

> `optional` **recordingOptions**: [`RecordingOptions`](Vonage%20Meetings.Type.RecordingOptions.md)

Options related to recording meetings in the room.

### themeId?

> `optional` **themeId**: `string`

The unique identifier for the theme associated with the meeting room.

### type

> **type**: [`MeetingType`](Vonage%20Meetings.Enumeration.MeetingType.md)

The type of meeting, which can be instant or long term.

### uiSettings?

> `optional` **uiSettings**: `object`

User interface settings for the meeting room.

### uiSettings.language?

> `optional` **language**: [`RoomLanguage`](Vonage%20Meetings.Enumeration.RoomLanguage.md)

The desired language of the UI.

## Source

[meetings/lib/types/meetingRoom.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/meetingRoom.ts#L14)
