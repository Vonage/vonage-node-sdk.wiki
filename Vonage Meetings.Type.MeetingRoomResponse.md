[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / MeetingRoomResponse

# Type alias: MeetingRoomResponse

> **MeetingRoomResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md) & `Omit`\<[`MeetingRoom`](Vonage%20Meetings.Type.MeetingRoom.md), `"displayName"` \| `"recordingOptions"` \| `"meetingCode"` \| `"isAvailable"` \| `"themeId"` \| `"createdAt"` \| `"expiresAt"` \| `"expireAfterUse"` \| `"joinApprovalLevel"` \| `"initialJoinOptions"` \| `"callbackUrls"` \| `"availableFeatures"` \| `"uiSettings"`\>

Represents the response structure for a meeting room.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### \_links?

> `optional` **\_links**: `object`

Links for guest and host URLs to join the meeting room.

### \_links.guest\_url

> **guest\_url**: [`APILink`](Vonage%20Server%20Client.Type.APILink.md)

### \_links.host\_url

> **host\_url**: [`APILink`](Vonage%20Server%20Client.Type.APILink.md)

### available\_features

> **available\_features**: [`AvailableFeaturesResponse`](Vonage%20Meetings.Type.AvailableFeaturesResponse.md)

Available features in the meeting room's user interface.

### callback\_urls

> **callback\_urls**: [`CallbackUrlsResponse`](Vonage%20Meetings.Type.CallbackUrlsResponse.md)

Callback URLs for events related to the room.

### created\_at

> **created\_at**: `string`

The time when the meeting room was created, expressed in ISO 8601 format.

### display\_name

> **display\_name**: `string`

The display name of the meeting room.

### expire\_after\_use

> **expire\_after\_use**: `string`

Indicates whether to expire the room after a session ends.

### expires\_at

> **expires\_at**: `string`

The time for when the room will expire, expressed in ISO 8601 format.

### initial\_join\_options

> **initial\_join\_options**: [`InitialJoinOptionsResponse`](Vonage%20Meetings.Type.InitialJoinOptionsResponse.md)

Default options for participants joining the room.

### is\_available

> **is\_available**: `boolean`

Indicates whether the meeting room is available.

### join\_approval\_level

> **join\_approval\_level**: [`JoinType`](Vonage%20Meetings.Enumeration.JoinType.md)

The level of approval needed to join the meeting in the room.

### meeting\_code

> **meeting\_code**: `string`

The meeting PIN.

### recording\_options

> **recording\_options**: [`RecordingOptionsResponse`](Vonage%20Meetings.Type.RecordingOptionsResponse.md)

Recording options for the meeting room.

### theme\_id

> **theme\_id**: `string`

The theme UUID associated with the meeting room.

### ui\_settings

> **ui\_settings**: [`UiSettingsResponse`](Vonage%20Meetings.Type.UiSettingsResponse.md)

User interface settings for the meeting room.

## Source

[meetings/lib/types/response/meetingRoomResponse.ts:117](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/response/meetingRoomResponse.ts#L117)
