[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MessageParams

# Type alias: MessageParams

> **MessageParams**: `object`

Represents the parameters for a message.

## Type declaration

### clientRef?

> `optional` **clientRef**: `string`

Client reference of up to 100 characters.
The reference will be present in every message status.

### from

> **from**: `string`

The ID of the message sender.

### to

> **to**: `string`

The ID of the message recipient.

### webhookUrl?

> `optional` **webhookUrl**: `string`

Specifies the URL to which Status Webhook messages will be sent for this
particular message. Over-rides account-level and application-level Status
Webhook url settings on a per-message basis.

### webhookVersion?

> `optional` **webhookVersion**: `"v0.1"` \| `"v1"`

Specifies which version of the Messages API will be used to send Status
Webhook messages for this particular message. For example, if v0.1 is
set, then the JSON body of Status Webhook messages for this message will
be sent in Messages v0.1 format. Over-rides account-level and
application-level API version settings on a per-message basis.

## Source

[messages/lib/types/MessageParams.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/MessageParams.ts#L4)
