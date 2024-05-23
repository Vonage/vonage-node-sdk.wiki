[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / MeetingRoomPageResponse

# Type alias: MeetingRoomPageResponse

> **MeetingRoomPageResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents the response for a page of meeting rooms.

## Type declaration

### \_embedded

> **\_embedded**: [`MeetingRoomResponse`](Vonage%20Meetings.Type.MeetingRoomResponse.md)[]

An array of meeting room responses embedded within the page.

### page\_size

> **page\_size**: `number`

The number of meeting rooms on the page.

### total\_items

> **total\_items**: `number`

The total number of meeting rooms across all pages.

## Source

[meetings/lib/types/response/meetingRoomPageResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/response/meetingRoomPageResponse.ts#L7)
