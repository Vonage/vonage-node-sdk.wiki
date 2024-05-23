[**Vonage Users**](Vonage%20Users/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Users](Vonage%20Users/README.md) / UserType

# Type alias: UserType

> **UserType**: `object`

Represents a user with various properties and communication channels.

## Type declaration

### channels?

> `optional` **channels**: `object`

Communication channels associated with the user.

### channels.messenger?

> `optional` **messenger**: [`MessengerChannel`](Vonage%20Users.Type.MessengerChannel.md)[]

Messenger channels.

### channels.mms?

> `optional` **mms**: [`MmsChannel`](Vonage%20Users.Type.MmsChannel.md)[]

MMS (Multimedia Messaging Service) channels.

### channels.pstn?

> `optional` **pstn**: [`PstnChannel`](Vonage%20Users.Type.PstnChannel.md)[]

PSTN (Public Switched Telephone Network) channels.

### channels.sip?

> `optional` **sip**: [`SipChannel`](Vonage%20Users.Type.SipChannel.md)[]

SIP (Session Initiation Protocol) channels.

### channels.sms?

> `optional` **sms**: [`SmsChannel`](Vonage%20Users.Type.SmsChannel.md)[]

SMS (Short Message Service) channels.

### channels.vbc?

> `optional` **vbc**: [`VbcChannel`](Vonage%20Users.Type.VbcChannel.md)[]

VBC (Voice Business Communication) channels.

### channels.viber?

> `optional` **viber**: [`ViberChannel`](Vonage%20Users.Type.ViberChannel.md)[]

Viber channels.

### channels.websocket?

> `optional` **websocket**: [`WebsocketChannel`](Vonage%20Users.Type.WebsocketChannel.md)[]

WebSocket channels.

### channels.whatsapp?

> `optional` **whatsapp**: [`WhatsappChannel`](Vonage%20Users.Type.WhatsappChannel.md)[]

WhatsApp channels.

### displayName?

> `optional` **displayName**: `string`

The display name of the user.

### id?

> `optional` **id**: `string`

The unique ID associated with the user.

### imageUrl?

> `optional` **imageUrl**: `string`

The URL of the user's image.

### name?

> `optional` **name**: `string`

The name of the user.

### properties?

> `optional` **properties**: `object`

Custom data associated with the user.

### properties.customData

> **customData**: `Record`\<`string`, `string`\>

Custom key-value pairs for user data.

## Source

[users/lib/types/userType.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/users/lib/types/userType.ts#L14)
