[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / GetCallDetailsParameters

# Type alias: GetCallDetailsParameters

> **GetCallDetailsParameters**: `object`

Represents parameters for retrieving call details.

## Type declaration

### conversationUuid?

> `optional` **conversationUuid**: `string`

Optional: The conversation UUID for filtering calls.

### dateEnd?

> `optional` **dateEnd**: `string`

Optional: The end date for filtering calls.

### dateStart?

> `optional` **dateStart**: `string`

Optional: The start date for filtering calls.

### order?

> `optional` **order**: `"asc"` \| `"desc"`

Optional: The order in which calls are retrieved (ascending or descending).

### pageSize?

> `optional` **pageSize**: `number`

Optional: The page size for pagination.

### recordIndex?

> `optional` **recordIndex**: `number`

Optional: The record index for pagination.

### status?

> `optional` **status**: [`CallStatus`](Vonage%20Voice.Enumeration.CallStatus.md)

Optional: The status of the calls to retrieve.

## Source

[voice/lib/types/Parameters/GetCallsDetailsParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Parameters/GetCallsDetailsParameters.ts#L6)
