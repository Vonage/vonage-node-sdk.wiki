[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / GetCallDetailsRequest

# Type alias: GetCallDetailsRequest

> **GetCallDetailsRequest**: `object` & `Omit`\<[`GetCallDetailsParameters`](Vonage%20Voice.Type.GetCallDetailsParameters.md), `"dateEnd"` \| `"dateStart"` \| `"pageSize"` \| `"recordIndex"` \| `"conversationUuid"`\>

Represents the request payload for retrieving call details with various filtering options.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### conversation\_uuid?

> `optional` **conversation\_uuid**: `string`

The UUID of the conversation to filter call records by.

### date\_end?

> `optional` **date\_end**: `string`

The end date for filtering call records.

### date\_start?

> `optional` **date\_start**: `string`

The start date for filtering call records.

### page\_size?

> `optional` **page\_size**: `number`

The maximum number of records to return per page.

### record\_index?

> `optional` **record\_index**: `number`

The record index for pagination.

## Source

[voice/lib/types/Requests/GetCallsDetailsRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Requests/GetCallsDetailsRequest.ts#L10)
