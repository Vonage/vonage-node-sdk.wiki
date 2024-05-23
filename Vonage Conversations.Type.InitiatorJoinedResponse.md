[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / InitiatorJoinedResponse

# Type alias: InitiatorJoinedResponse

> **InitiatorJoinedResponse**: `object`

Type representing the joined initiator as its returned from the API.

## Type declaration

### joined

> **joined**: `object`

Details about the initiator when the member joined.

### joined.is\_system

> **is\_system**: `boolean`

true if the user was invited by an admin JWT

### joined.member\_id

> **member\_id**: `string`

The member ID of the initiator.

### joined.user\_id

> **user\_id**: `string`

The user ID of the initiator.

## Source

[conversations/lib/types/responses/memberResponse.ts:31](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/responses/memberResponse.ts#L31)
