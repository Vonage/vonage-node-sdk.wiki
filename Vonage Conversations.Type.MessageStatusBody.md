[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageStatusBody

# Type alias: MessageStatusBody

> **MessageStatusBody**: `object`

## Type declaration

### audio?

> `optional` **audio**: `object`

### audio.url

> **url**: `string`

Audio URL

### channelType?

> `optional` **channelType**: `"sms"` \| `"mms"` \| `"whatsapp"` \| `"viber"` \| `"messenger"`

Channel type

### custom?

> `optional` **custom**: `Record`\<`string`, `unknown`\>

### error?

> `optional` **error**: `Record`\<`string`, `unknown`\>

Message error

### file?

> `optional` **file**: `object`

### file.url

> **url**: `string`

File URL

### from?

> `optional` **from**: `string`

Member ID of the sender.

### image?

> `optional` **image**: `object`

### image.url

> **url**: `string`

Image URL

### location?

> `optional` **location**: `object`

### location.address

> **address**: `string`

Location address

### location.latitude

> **latitude**: `number`

Latitude

### location.longitude

> **longitude**: `number`

Longitude

### location.name

> **name**: `string`

Location name

### messageType?

> `optional` **messageType**: [`EventMessageType`](Vonage%20Conversations.Enumeration.EventMessageType.md)

Type of event

### messageUUID?

> `optional` **messageUUID**: `string`

The ID of the message.

### originalEventId?

> `optional` **originalEventId**: `string`

The ID of the message.

### template?

> `optional` **template**: `object`

### template.name

> **name**: `string`

### template.parameters

> **parameters**: `string`[]

Template variables

### text?

> `optional` **text**: `string`

Message text

### to?

> `optional` **to**: `string`

Member ID of the recipient.

### vcard?

> `optional` **vcard**: `object`

### vcard.url

> **url**: `string`

VCard URL

### video?

> `optional` **video**: `object`

### video.url

> **url**: `string`

Video URL

### whatsapp?

> `optional` **whatsapp**: `object`

### whatsapp.locale

> **locale**: `string`

Whats App locale

### whatsapp.policy

> **policy**: `string`

Whats App policy

## Source

[conversations/lib/types/messageStatusBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageStatusBody.ts#L3)
